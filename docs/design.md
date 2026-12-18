
# Idea
Main doc that describes the idea from a technical perspective.

# Model

Configuration is a tree where the intermediate nodes represent the keys and the leaves are the
values. A node may hold a value and a submap at the same time when the value is written explicitly:
its own value is then stored inside the submap under the empty key `""`, which is the only way to
define it — the root follows the same rule, so the root's own value is `map[""]`. A possible
configuration looks like this as a tree:

```
(root)
├── server
│   ├── host = "localhost"
│   ├── port = 8080
│   └── tls
│       ├── enabled = true
│       └── cert = "/etc/app/cert.pem"
├── database
│   ├── driver = "postgres"
│   └── pool
│       └── max = 20
└── log
    └── level = "info"
```

and like this as the nested map that `Gonfig` stores:

```go
map[string]any{
    "server": map[string]any{
        "host": "localhost",
        "port": 8080,
        "tls": map[string]any{
            "enabled": true,
            "cert":    "/etc/app/cert.pem",
        },
    },
    "database": map[string]any{
        "driver": "postgres",
        "pool": map[string]any{
            "max": 20,
        },
    },
    "log": map[string]any{
        "level": "info",
    },
}
```

Every path from the root to a leaf is the key of one key-value pair, so the tree above holds six
leaves and therefore six key-value pairs, for example `["server", "tls", "enabled"]` with the value
`true`. An intermediate node is a key whose value is a map rather than a scalar; it may additionally
carry an own value under the empty key, which the nodes above do not need.

The same configuration written as flat `key=value` pairs, in the style of Spring properties, where
the dot separates the key parts of a single pair:

```properties
server.host=localhost
server.port=8080
server.tls.enabled=true
server.tls.cert=/etc/app/cert.pem
database.driver=postgres
database.pool.max=20
log.level=info
```

Here each line is already one key-value pair in the model's sense: the left side is the key path
split on the dot (`server.tls.enabled` → `["server", "tls", "enabled"]`), and the right side is the
value. Flattening the tree yields exactly the six pairs above, and expanding those pairs rebuilds
the tree — both directions describe the same configuration, so a provider can supply either shape
as long as the flat form is split into parts before it reaches `Gonfig`.

A node may hold a value and a submap at the same time when the own value is written explicitly
through the empty key. A source never writes the empty key, though: when it supplies a scalar for a
key that already has a submap — or children for a key that is a scalar — the later write overrides
the earlier one, and the overridden side is lost.

```yaml
ddd: somevalue        # top-level key #1
ddd.val1: somevalue1  # top-level key #2
```

With the dot read as a separator, the second entry overrides the first: the child `val1` replaces
the scalar, so `Get(["ddd"])` returns `map[string]any{"val1": "somevalue1"}` and `"somevalue"` is
gone. Written in the other order, the scalar overrides the submap and `val1` is gone. The two
entries can never occupy the same position together; a node holds both only when the empty key is
written explicitly.

The same rule answers which dataclass corresponds to a source where a key is a value and a submap
at once:

```yaml
spring:
  application:
    name: my-service
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb

spring.application: "some data"
```

The last entry overrides the submap: `Get(["spring", "application"])` returns `"some data"`, and
`name: my-service` is lost. `Get("spring")` returns:

```go
map[string]any{
    "spring": map[string]any{
        "application": "some data",
        "datasource": map[string]any{
            "url": "jdbc:postgresql://localhost:5432/mydb",
        },
    },
}
```

The dataclass that corresponds to this source is a struct whose `Application` field is the scalar;
the struct for the submap shape applies only when the scalar is absent:

```go
type Spring struct {
    Application any `yaml:"application"` // "some data" after the override
}
```

To keep both, the empty key is the way: `Set(["spring", "application", ""], "some data")` stores
the own value next to `name`, and only then is the node a dual node with the own value readable via
`Get(["spring", "application", ""])`.

The root is the same kind of node, so a global default value is set and read through the empty key:
`map[""] = global_default_single_value`, and there is no other way to define it. Because the empty
key is written explicitly, the own value survives whatever the source overrides.


  


# Model  terms
- **key-value pair(s)** — refers to a configuration key together with its value.
- **own value** — the value a node holds for itself; stored inside the node's submap under the empty
  key `""`, which is the only way to define it. The root's own value is `map[""]`.
- **Gonfig** — the configuration container type; its methods are listed under Collection methods and Access methods by key, and its constructors are `New` and `NewWithXXX`.
- **Provider** — an abstraction of a collection of key-value pairs for Gonfig.
- **copy-contract** — the rule for every value that crosses the `Gonfig` boundary: every accepted or returned
  item is a deep copy, so no caller can modify the container's internal state through a reference.
- **deep copy** — if a value is a map or another reference type, a new copy is created for it.




## Diagram

```mermaid
---
title: Gonfig library design
---
classDiagram
    direction LR

    namespace gonfig_pkg ["Gonfig package"] {
        class Gonfig["Gonfig"] {
            -kvMap map[string]any
            +New()$ *Gonfig
            +NewWithXXX()$ (*Gonfig, error)
            +MergeXXX(other Gonfig) Gonfig
            +Set(parts []string, value any) Gonfig
            +Delete(parts ...string) Gonfig
            +Get(parts ...string) (any, bool)
            +Exists(parts ...string) bool
            +Raw() map[string]any
        }

        class IProvider["Provider"] {
            <<interface>>
            +Read() map[string]any
        }
    }

    namespace Provider ["Provider package"] {
        class ConcreteProvider
    }

    Gonfig --> IProvider
    IProvider <|-- ConcreteProvider


```

# Gonfig module
Gonfig provides isolation through its **copy-contract**. Every method that accepts or returns a collection of
key-value pairs creates a deep copy to protect against changes through the passed or returned reference.
`Raw()` and `Get` return deep copies for the same reason, so a returned map can be modified without affecting
the container.


## Collection methods
- `New()` — creates an empty `Gonfig`; the zero value is already ready to use, so it is optional and
  exists for symmetry with the `NewWithXXX` family.
- `NewWithXXX` — inbound constructor functions that create the `Gonfig` struct and fill it with the initial or provided
  **key-value pair(s)**.
- `MergeXXX` — inbound instance functions (functions with a receiver) that accept the value for the current `Gonfig` struct.

`NewWithProvider` returns the `ErrNilProvider` sentinel when its provider argument is nil, so a wiring mistake
cannot be mistaken for an empty configuration.

The `XXX` suffix emulates method overloading: Go has no overloading, so each variant is a distinct function.

The main difference between `NewWithXXX` and `MergeXXX` is that `NewWithXXX` creates and initializes the `Gonfig` struct,
whereas `MergeXXX` applies the provided key-value pairs to the existing `Gonfig` struct.

- `Raw()` — returns a deep copy of the internal map, as the copy-contract requires.


## Access methods by key

Calling a method with no key parts targets the root: `Get()` returns the whole map with `true`, `Set`
replaces the root when the value is a map, `Delete` clears it, and `Exists()` reports whether the root
map is present. `Set` and `Delete` return the `*Gonfig` receiver, never nil; `Get` reports a missing key
as `nil, false`.

The empty key part `""` addresses a node's own value: `Get("")` returns the root's own value,
`Set("", v)` writes it, `Delete("")` removes it while the children stay in place, and `Exists("")`
reports whether it is present. The same empty part works at any depth, so
`Get("spring", "application", "")` reads the own value of the `application` node.

`Get` returns a deep copy of the value at the key, together with whether the key was found; a returned map
can be modified without affecting the container.

- `Get` — deep copy of the value by the provided key, together with whether the key was found; a returned
  map may be modified freely
- `Exists` — whether a value is stored at the provided key path; returns a `bool` and needs no copy,
  because no reference crosses the boundary
- `Set` — writes the value and returns the `*Gonfig` receiver
- `Delete` — removes the leaf at the key path (no-op on missing/non-map segments) and returns the
  `*Gonfig` receiver


## Gonfig internal storage
The internal storage of `Gonfig` is a nested `map[string]any`, guarded by a `sync.RWMutex`.


# Provider

The main source of key-value pairs is the `Provider` abstraction, with a single function:
```go
type Provider interface {
Read() map[string]any
}
```
Each provider module is a separate package.

# Questions to answer later
- Should the provider interface return an error, or will an empty map be enough?
- Should a flat provider split dotted names into key parts, as Spring does, or keep the dot as a
  literal character in the key name? The literal reading keeps both entries as siblings; the
  separator reading makes the later entry override the earlier one.
- Is the empty key reserved, so a user key literally named `""` cannot be distinguished from a
  node's own value?

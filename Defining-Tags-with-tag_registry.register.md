# Defining Tags with `tag_registry.register`

The `tag_registry` is a global `TagRegistry` instance that collects all EtherNet/IP tag definitions for the emulated device. Tags are declared in plain Python functions and registered via the `@tag_registry.register` decorator. No manual list management or import ordering required.

## How It Works

When you decorate a function with `@tag_registry.register`, the registry **calls the function immediately** at import time, collects the list of tag tuples it returns, normalises each entry, and appends them to its internal store. The function itself is returned unchanged, so it can still be called manually if needed.

Tags are not resolved or validated until the registry is first **built** (e.g. when the server starts). This means you can spread registrations across multiple modules. Simply importing those modules before the server starts is enough.

## Tag Tuple Format

Each function must return a list of **2-tuples**:

```python
(tag_name, type_spec)
```

| Field       | Type       | Description                                                                                    |
| ----------- | ---------- | ---------------------------------------------------------------------------------------------- |
| `tag_name`  | `str`      | The name the tag will be exposed as on the EtherNet/IP network.                                |
| `type_spec` | `TypeSpec` | A typed value object from `actions.type.*`, carrying both the data type and its default value. |


## Basic Usage

```python
from ethernetip_emulator.server.tag_specs import tag_registry
from ethernetip_emulator.server.device import actions


@tag_registry.register
def _inputTags():
    return [
        ("I_LotNumber",     actions.type.STRING(("LOT001"))),
        ("I_CatalogNumber", actions.type.STRING(("CAT001"))),
        ("I_SerialNumber",  actions.type.UINT((0))),
        ("I_ProcessUnit",   actions.type.BOOL((False))),
        ("I_ClearLine",     actions.type.BOOL((False))),
    ]


@tag_registry.register
def _outputTags():
    return [
        ("O_Container", actions.type.MFGCONTAINER(("0", "", ""))), # custom datatype.
        ("O_Step",      actions.type.BOOLARRAY((False, False, False))),
        ("O_Passed",    actions.type.UINTARRAY((0,) * 10)),
        ("O_Failed",    actions.type.UINTARRAY((0,) * 10)),
    ]
```

There is no limit on the number of decorated functions. Splitting input, output, configuration and other tags into separate functions keeps each group readable and maintainable.

## Namespaced Tags (Prefix Variant)

Pass a string prefix to `@tag_registry.register(...)` to automatically prepend a namespace to every tag name in the group:

```python
@tag_registry.register("Station1")
def _station1Tags():
    return [
        ("I_LotNumber",    actions.type.STRING("LOT001")),
        ("O_Passed",       actions.type.UINTARRAY([0,] * 10)),
    ]
# Results in tags: "Station1.I_LotNumber", "Station1.O_Passed"
```

## Rules &amp; Constraints

- **Tag names must be unique** across all registered functions. The registry raises a `ValueError` at build time if the same name is registered twice.
- **Each entry must be a 2-tuple.** Entries with a different number of elements raise a `ValueError` immediately at registration time.
- **The second element must be a `TypeSpec`** (an object with a `.type_name` attribute). Passing a raw Python value raises a `TypeError`.
- **Compound types** (e.g. `STRING`) are automatically expanded into their primitive subtags by registered expander functions. Your tag registration code does not need to handle this manually. See Datatypes for more information on Compound types and expanders.

## Organising Across Files

Because registration happens at import time, you can spread tag definitions across multiple modules. Just ensure every module is imported before the server builds the registry:

```
project/
├── __main__.py
└── tags/
    ├── __init__.py   ← imports input_tags and output_tags
    ├── input_tags.py
    └── output_tags.py
```

```python
# __main__.py
import tags  # triggers all @tag_registry.register calls

if __name__ == "__main__":
```



# LIB.SNMP manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

LIB.SNMP (crate `apkaudio-snmp`) holds the one shared rule for SNMP object identifiers (OID). It reads and writes OID text, compares OIDs, and converts them to and from BER bytes. It also holds an OID tree for Python, which no program uses now.

It is not an SNMP program. It opens no socket and sends no message. `PLUGIN.SNMP` and `PLUGIN.TRENDNET` use the OID type.

## Before you start

- You must have a Rust tool chain that supports edition 2024.
- For the Python class, you must have the `python` feature and a Python interpreter.

## Use the OID type

1. Add the crate with the Git tag `snmp-v2.5.0`.
2. Call `Oid::parse(text)`. The text can start and end with a dot.
3. Use `starts_with` to test if a node is below a prefix.
4. Use the normal sort of a list to get the SNMP order.

## Use the Python tree

1. Build with `--features python`.
2. Call `update_oid(oid, value)` to add a value.
3. Call `get_next(oid)` to get the next value in order.
4. Call `clear()` to empty the tree.

## Example

The library has no screen. This picture shows the example that the test runner executes.

![The Oid example in the module comment of oid.rs](../%F0%9F%93%B8Shots/oid-doctest.png)

*Output of `sed` on the example block in `SRC/src/oid.rs`.*

## Run the tests

1. Open a terminal in `SRC/`.
2. Run `cargo test`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `arc "x" is not a decimal number`. | The text has a name, a sign, or a space. | Write numbers only. |
| `arc ... is above 4294967295`. | The number is larger than 32 bits. | Correct the number. |
| `BER OID: truncated inside an arc`. | The last byte has the continuation bit. | Send the full value. |
| `1.3.6.1.2.1.10` is not below `1.3.6.1.2.1.1`. | The test uses arcs, not text. | This is correct. |

## Limits

- The library has no MIB and no names.
- The tree is in memory only.
- The bus shows the module as off (`enabled = false`).

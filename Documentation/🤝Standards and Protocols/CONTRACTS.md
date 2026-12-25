# LIB.SNMP contracts

## Rust API

| Item | Kept at |
|---|---|
| `Oid` and `OidError::{NotDecimal, TooLarge, BadBer}` | `SRC/src/oid.rs:34`, `:58` |
| `parse` (and `FromStr`), `from_arcs`, `arcs`, `into_arcs`, `dotted`, `dotted_leading`, `Display` (no leading dot) | `oid.rs:62-108`, `:224` |
| `starts_with`, `strip_prefix`, `is_child_of`, `parent`, `child`, `longest_prefix`, `Ord` | `oid.rs:111-150` |
| `to_ber`, `from_ber` | `oid.rs:156`, `:174` |
| `agent::parse_oid -> Result<Vec<u32>, String>`, `agent::format_oid` | `SRC/src/agent.rs` |
| `self_test::{MODULE = "lib_snmp", self_test, self_test_json}` | `SRC/src/self_test.rs` |

## Python (feature `python`)

Module `oasnmpagent_rs`, class `SnmpAgent`: `update_oid(oid, value)`, `get_oid(oid)`, `get_next(oid) -> {oid, value} | None`, `clear()`. A bad OID raises `ValueError` (`SRC/src/agent.rs`).

## OID text grammar

Every arc is a decimal number from 0 to 4294967295. One leading and one trailing dot are optional. `""` and `"."` are the root. Any other text refuses the whole OID.

## Config, `[lib_snmp]`

`enabled = false`; `topic = APK.audio/System/Protocols/lib_snmp`. The orchestrator publishes `/config`, `/status` (`disabled`), `/host` there, retained. The name is `lib_snmp` because `PLUGIN.SNMP` is the live `snmp` module.

## Consumers

`PLUGIN.SNMP` (`SRC/src/schema.rs`) and `PLUGIN.TRENDNET` (`snmp.rs`) take the Git tag `snmp-v2.5.0`.

## Standards

ITU-T X.690 section 8.19 (OID contents octets); SNMP lexicographic OID order (GETNEXT).

## Self test

Checks: `landing_spots_build`, `config_section_still_names_this_module`, `an_oid_with_a_bad_arc_is_refused_not_merged`.

## More of the API

| Item | Kept at |
|---|---|
| `Oid::len`, `is_empty`; `From<Vec<u32>>`, `From<&[u32]>`, `AsRef<[u32]>` | `SRC/src/oid.rs:92-98`, `:236-252` |
| `OidError` message texts | `oid.rs:43-51` |
| `longest_prefix` (ties keep the first candidate) | `oid.rs:139-150` |
| `SnmpAgent` class and methods | `SRC/src/agent.rs:25-75`; module `:90-95` |
| `agent::parse_oid`, `agent::format_oid` (always with a leading dot) | `agent.rs:81-88` |

## BER rules

`to_ber` puts the first two arcs in one sub-identifier (`40·a + b`). It does not check that the first arc is 0 to 2, or that the second arc is below 40 under arcs 0 and 1; such an OID does not come back the same (`oid.rs:156-169`). `from_ber` refuses an empty body, a truncated arc and an arc above 32 bits (`:174-208`).

Key lines: section `[lib_snmp]` `SRC/config.ini:4`, `enabled` `:15`, `topic` `:20`.

Crate `apkaudio-snmp` 2.0.0, edition 2024; `pyo3` 0.21.2 behind feature `python` (`SRC/Cargo.toml`).

## Audit coverage

Read completely: `SRC/Cargo.toml`, `SRC/config.ini`, `SRC/src/lib.rs`, `agent.rs`, `oid.rs`, `self_test.rs`, `.gitignore`.
Not read: `README.md` and the other pages in `Documentation/`. The "Consumers" section names other repositories; this audit did not check it.

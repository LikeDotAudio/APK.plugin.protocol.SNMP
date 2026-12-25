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

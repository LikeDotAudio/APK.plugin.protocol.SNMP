# LIB.SNMP character

## What it cares about

That two different OIDs never become one. Most of its comments are about text that looks right and is wrong.

## Its voice

- "so `1.3.x.6` and `1.3.6` became one key and a write to either was a write to the other" (`SRC/src/agent.rs:6-9`).
- "the text sorts the other way" (`SRC/src/oid.rs`, module comment).
- "THE one OID vocabulary for the tree" (`SRC/src/oid.rs`).
- "a `#[pymodule]` that registered nothing" (`SRC/src/lib.rs`, on the removed `mib_cache`).
- "which is why the key is not a String" (`SRC/src/agent.rs`, test).

## Odd choices and their scars

| Choice | Scar |
|---|---|
| The parser refuses, it does not skip. | `filter_map` dropped bad arcs without a word (`agent.rs`). |
| Keys are `Vec<u32>`. | Text sorts `.10` before `.9`. |
| No port and no community in the config. | `127.0.0.1:161`, `v2c`, `public` were written and nothing read them (`config.ini`). |
| A one-arc OID still encodes. | "rather than nothing" (`oid.rs`, `to_ber`). |

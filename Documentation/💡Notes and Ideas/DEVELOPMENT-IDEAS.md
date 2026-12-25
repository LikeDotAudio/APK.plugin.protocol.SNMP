# LIB.SNMP development ideas

Directions that the code and comments show. Work items are only in the monorepo `roadmap.htm`.

- **One vocabulary, many users.** The OID type replaced string tests in PLUGIN.SNMP and private encoders in PLUGIN.TRENDNET.
- **A tree without a filler.** The Python agent is ready for a host that has not been written (`SRC/config.ini`).
- **Grammar as a self test.** The self test asks the one question that mattered in the past: is a bad arc refused (`SRC/src/self_test.rs`).

# openkal-posix

An implementation of [openkal](https://github.com/openkal-org/openkal) written above a POSIX C
library, for systems whose C library is their stable interface (OpenBSD, Haiku, GNU/Hurd,
illumos). It carries a program written to openkal, and the image runner `okrun`, to any system
with a POSIX C library and no implementation of its own.

```toml
[dependencies]
openkal       = "^0.27.0"
openkal-posix = "^0.3.0"
```

| | |
|---|---|
| Release | 0.3.0, for openkal 0.27 |
| Interfaces | `abort`, `stream`, `memory`, `env`, `time`, `random`, `fs`, `process`, `task`, `exec`, `terminal`, `timeout`, `map`, `region`, `space` |
| Absent | `net` and `datagram` (not yet written over sockets), `prof` and `debug` (no portable source): absent, not stubbed (clause 6.1) |
| Examined on | Linux (glibc) and macOS (libSystem), against the other implementations |

## Where it may be placed

```toml
provides = ["mcpp:kernel-abi=openkal"]
requires = ["mcpp:c-abi"]
```

Above a C library: the system's own, or beneath `okrun`. Never beneath a C library written above
openkal (openkal-musl): the two would call each other. The requirement states the arrangement,
and an engine that checks the layers for a circle refuses that graph before anything compiles.

## Documentation

- [Design notes](docs/design.md): what it is for, where it may be placed, what it provides and how
  (with the properties it does not claim), and how it is examined.
- [Changes](docs/changes.md): what each release changed.

## License

Apache-2.0.

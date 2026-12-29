# libdata

Pure-FOL structured data codecs (JSON, JSON5/JSONC, TOML, YAML, INI, CSV/TSV) with span-preserving parsing, query, merge, and canonical formatting + companion CLI. Zero external dependencies beyond FOL's bundled `std`.

## Usage

In `build.fol`:

```fol
build.add_dep({
    alias = "libdata",
    source = "git",
    target = "git+https://github.com/fol-libs/libdata.git",
    version = "tag:v0.1.0",
});
```

## Commands

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make fmt       # format all FOL files
oslo make check     # typecheck and verify proofs
oslo make test      # run test suite
oslo make verify    # fmt-check + check + test
oslo make build     # build static library + CLI into .fol/install/
```

## License

MIT. See [LICENSE](LICENSE).

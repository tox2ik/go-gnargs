# go-gnargs

A small command line option parser for Go in the style of GNU `getopt_long`. Standard library
only.

- **Bundles:** `-nv` is `-n -v`. `-j5` and `-j 5` both give `-j` the value 5.
- **Long options:** `--name=value` and `--name value`.
- **Negation:** every on/off option `--name` also accepts `--no-name`.
- **Prefixes:** `--ref` finds `--refresh` when nothing else starts that way; an ambiguous
  prefix is an error that lists the candidates. Case is ignored.
- **Order:** options may come before, between or after the arguments. `--` ends them.
  `StopAtFirstArg` ends them at the first argument.

## Use

```go
import "github.com/tox2ik/go-gnargs"

spec := gnargs.Spec{
	Shorts:    map[byte]gnargs.Arity{'n': gnargs.NoArg, 'o': gnargs.RequiredArg},
	ShortLong: map[byte]string{'n': "dry-run", 'o': "output"},
	Longs:     map[string]gnargs.Arity{"dry-run": gnargs.NoArg, "output": gnargs.RequiredArg},
}
res, err := spec.Parse(os.Args[1:])
if err != nil {
	return err // names the option: "-x: unknown option"
}
dry := res.Bool("dry-run")
out, given := res.Value("output")
files := res.Args
```

`ResolveCommand` does the same prefix matching for subcommand names.

The parser prints nothing and has no help text; `res.Help()` tells whether an option named
`help` was given.

## Origin

Taken from `internal/args` in [away-team](https://github.com/nvimos/away-team), 2026-12-22.

    go test -timeout 60s ./...

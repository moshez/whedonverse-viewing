# whedonverse-viewing

Viewing order for overlapping seasons between Buffy and Angel

The guides are published at
[whedonverse-viewing.readthedocs.io](https://whedonverse-viewing.readthedocs.io/en/latest/).

## Seasons

- [Buffy S4 × Angel S1](doc/buffy-s4-angel-s1.md)
- [Buffy S5 × Angel S2](doc/buffy-s5-angel-s2.md)
- [Buffy S6 × Angel S3](doc/buffy-s6-angel-s3.md)
- [Buffy S7 × Angel S4](doc/buffy-s7-angel-s4.md)

## Documentation

The guides live in `doc/` and build into a website with Sphinx
(via [MyST](https://myst-parser.readthedocs.io/), so they stay plain
Markdown). The site is configured for
[Read the Docs](https://readthedocs.org/) through `.readthedocs.yaml` and
published at
[whedonverse-viewing.readthedocs.io](https://whedonverse-viewing.readthedocs.io/en/latest/).

### Building locally

Use [nox](https://nox.thea.codes/) to build the documentation locally:

```console
$ nox -s docs
```

If nox is not installed, install it first (`pip install nox` — add the
`[pbs]` extra if the pinned Python interpreter is not available on the
system). The build prints the output directory; open `index.html` from
there in a browser.

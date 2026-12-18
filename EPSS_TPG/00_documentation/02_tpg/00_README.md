# TPG Reading Guide

The library and its examples are under [01_tpg](../../01_tpg). Before running the
examples, install the library in editable mode from the repository root:

```bash
python -m pip install --no-deps -e EPSS_TPG/01_tpg
```

1. [General TPG guide](02_TPG_COMPLETE_GUIDE.md): representation and construction.
2. [Security reference](03_SECURITY_TPG_REFERENCE.md): domain-specific extraction and relations.
3. [Four graph examples](04_GRAPH_EXAMPLES.md): compare ordinary prose, vulnerability text, summaries and dedicated security edges.
4. [Domain examples](08_DOMAIN_EXAMPLES_README.md): other text domains.

| Folder | Contents |
|---|---|
| `01_core/tpg/` | Schema, frontends, passes, exporters and pipeline |
| `02_examples/01_scripts/` | Runnable examples |
| `02_examples/02_graphson/` | Four reference JSON graphs |
| `02_examples/03_generated/` | Generated outputs and comparisons |
| `02_examples/04_inputs/` | Text and PDF inputs |
| `08_tests/` | Layout tests |
| `10_extensions/` | Graph cache, embedding, validation and dataset adapters used by the experiments |

The graphs used in the experiments are built by the final builder in
[`experiments/07_tpg_v4/v5_builder.py`](../../../experiments/07_tpg_v4/v5_builder.py), on top of this library.

# Protein Folding via Annealing (QUBO)

> Solve simplified protein folding using QUBO formulation on a coarse-grained lattice model. Maps amino acid sequences to lattice positions, minimizes energy via annealing. Research-grade problem — even toy proteins (5-8 amino acids) require 50+ QUBO variables. Menten AI (D-Wave) demonstrated this approach for peptide design. Requires validated QUBO formulation for lattice protein models.

## At a glance

| | |
|---|---|
| Slug | `protein-folding` |
| Qubits | 50 |
| Industries | pharma |
| Techniques | annealing |
| Difficulty | advanced |
| Computation model | annealing |
| Access | `open` |
| License | Apache-2.0 |

## Circuit

_Coming soon — runnable implementation pending._

## How to run

### Python SDK

```python
from openqc import OpenQC

qc = OpenQC(api_key="oqc_...")           # see openqc.io → Settings → API Keys
result = qc.algorithm.run("protein-folding", input_data={})
print(result)
```

`input_data` is required (use `{}` if the algorithm takes no parameters).
`run()` polls until the job completes; pass `wait=False` to return the job id immediately.

### HTTP API

```bash
curl -X POST https://openqc.io/v1/jobs/algorithms/protein-folding/run \
  -H "Authorization: Bearer $OPENQC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input_data": {}, "backend": "auto"}'
```

Returns a job id; poll `GET /v1/jobs/{job_id}` until `status=completed`.

### CLI

A dedicated `openqc algorithm run ...` command is on the roadmap (Phase 9). Until then, use the SDK or HTTP examples above.

## References

- https://doi.org/10.1038/srep00571

---
Maintained by the OpenQC team. See [CONTRIBUTING.md](https://github.com/openqc-io/algorithms-index/blob/main/CONTRIBUTING.md) for how to propose changes.

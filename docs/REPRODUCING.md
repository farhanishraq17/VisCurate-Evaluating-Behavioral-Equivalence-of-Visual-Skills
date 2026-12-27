# Reproducing the experiments

For the `[ml]` extra, install a matched `torch`/`torchvision` pair first (on CPU:
`pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu`). The exact
environment used for the experiments is pinned in `requirements.txt`. LLM judges and curators read
`OPENAI_API_KEY` or `ANTHROPIC_API_KEY` from the environment or a local, git-ignored `.env` file.

```bash
# Full 177-probe battery (downloads 40 license-filtered COCO photos) and its frozen oracle
P=data/probe_images_full
viscurate build-probes -c configs/probes.yaml -o $P
viscurate freeze-oracle --probes-dir $P -o data/oracle/oracle.json

# Equivalence benchmark on G0 with calibration on the cluster-disjoint split
viscurate run-benchmark --probes-dir $P --device cuda --clip --calibrate --date <YYYY-MM-DD> \
    -o results/benchmark

# The 300 corrupted libraries with their relation graphs and ideal-action keys
viscurate corrupt -c configs/corruption.yaml --probes-dir $P -o data/corruption

# Verifier-gated curation, e.g. with a vLLM-served model behind an OpenAI-compatible API
viscurate curate --instance data/corruption/<instance> --probes-dir $P \
    -c results/benchmark/calibrated_thresholds.yaml \
    --openai-model Qwen/Qwen3.5-4B --openai-base-url http://localhost:8001/v1 \
    -o results/curation/<model>/<instance>
```

The analyses behind each result are in [`scripts/wacv_r2/`](../scripts/wacv_r2/); every script lists its
options with `--help`.

| Result | Scripts |
|---|---|
| RQ1 · baseline ladder | `run_a2_ladder.py` |
| RQ2 · verifier self-validation | `run_grho_replay.py`, `merge_grho_replay.py` |
| RQ3 · hard negatives | `score_hardnegatives.py`, `merge_hardneg_shards.py` |
| RQ4 · real libraries | `scrape_corpus_a.py`, `run_corpus_a.py`, `gen_fork_pair_alignment.py`, `build_oracle.py` |
| RQ5 · curation agents | `aggregate_curation.py` |
| RQ5 · cost and scalability | `a4_candidate_sweep.py`, `a4_full.py`, `analyze_telemetry.py` |
| Extensions · neural, OOD, ablation | `run_a3_neural.py`, `run_ood.py`, `run_probe_ablation.py` |

The benchmark and the 300-instance curation sweeps were run on a GPU cluster with vLLM. The shell
drivers for those runs (model serving, sweeps and queues) are in [`scripts/cluster/`](../scripts/cluster/);
each can be launched from any directory and resolves the repository root itself.

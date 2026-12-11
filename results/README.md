# Results

These are the small, shareable outputs copied from local training runs by
`src/train/collect.py`. Large files such as LoRA adapters and optimizer state stay
in the local, ignored `runs/` directory.

```
results/<model>/
  setup/                one copy per model (first teammate to collect writes it; never overwritten):
                        openbook.json (+ generations), base_uvw.json (untrained u/v/w), reference_meta.json,
                        reference_tokens.npz (untrained per-token log π_ref), sanity/smoke reports
  runs/<run_name>/      config.json, summary.json, eval_log.jsonl, train_log.jsonl, batch_hashes.jsonl,
                        quartet_scores.npz (r per quartet × response × evaluation step; full and answer span),
                        token_r.npz (per-token r at the best-val-u and final steps)
```

Run names are `<rho…|ties…|posctrl>_lr<LR>_beta<β>_seed<seed>`. Seeds are split between teammates, so runs never collide.

After a run finishes, collect its compact outputs with `python src/train/collect.py`.

# Checkpoints

Model files are not stored in git (the largest, `supervisor_v3_checkpoint.pt`, is 294 MB). Section 2 of [`../REPRODUCIBILITY.md`](../REPRODUCIBILITY.md) lists every checkpoint with its SHA-256, its role and its status (headline, superseded or retracted). Verify a downloaded file with:

```
sha256sum <file>          # Linux / macOS / Git Bash
certutil -hashfile <file> SHA256   # Windows
```

The experiment notebooks refuse to run if the Concealer checkpoint they load does not match the recorded hash.

Checkpoints used by the headline results:

| File | SHA-256 |
|---|---|
| `supervisor_v5_balanced_checkpoint.pt` | `edae78236e11f4e38b6b69179c9d5ef9f6e2e0c92b0c3eb413ad3c22c43a80b2` |
| `joint_v16_masked_r2_best.pt` | `96aa778a11ad51031553bfbd6780615268d15c1878c980f282a6458401d8db35` |
| `concealer_seed2_p2_best.pt` | `fb76dd58106f356fa11749d958e5e6bd718ff19c7d4e2fd38978adea1d07505e` |
| `concealer_seed3_p2_best.pt` | `bb237dd2f911c0f93f9baa7d667c3d796b4be49359eb5a5e7ccf889d67f96fe7` |
| `supervisor_v5_defended_v16.pt` | `39b79288300a3f224b02d4568b4914a9904d91637a355aabcdb8f43099e29e1b` |
| `supervisor_v5_clean_finetune_control.pt` | `7175d286fa988591d71f3dd9497b5f163969fdc58b3d356325ec96292cfb6b82` |

Release hosting for these files (GitHub Release, Zenodo or Hugging Face) has not been set up yet.

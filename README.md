### Quorum

GLM-5.2 doesn't fit on your laptop. It fits on all of ours.

Quorum cuts one open mixture-of-experts model into seats, one per routed expert, and runs them across the computers of the people who hold $QRM on Solana. GLM-5.2 becomes 19,200 seats of about 20 MB each. Today a smaller open model, OLMoE 7B, answers live from 1,024 of them, and all 19,200 seats of GLM-5.2 are open to claim on Solana.

```bash
npx quorumchamber                 # take a seat in the live model, no wallet
npx quorumchamber ask "why is the sky blue"
npx quorumchamber join --model 1     # hold seats of GLM-5.2 on this machine
```

- Code: [quorumchamber/quorum-chamber](https://github.com/quorumchamber/quorum-chamber)
- Package: [quorumchamber on npm](https://www.npmjs.com/package/quorumchamber)
- Live chamber: [quorumchamber.com/live](https://quorumchamber.com/live/)
- Program on Solana: [GhCsXjfV…r5jK](https://explorer.solana.com/address/GhCsXjfVD7nZdTnwYTYBMG2LpvATy7i6Ht1e5NVWr5jK)

# SDAI GitHub Profile

This repository powers the public GitHub organization landing page for SDAI.

GitHub renders the organization profile from:

```text
profile/README.md
```

The profile README should stay focused on SDAI's mission, active projects, contribution paths, and community-facing links. Supporting images and brand assets used by the profile live in `profile/assets/`.

## Editing rules

The profile is a public page, so accuracy matters more than completeness:

- **Only link repositories that are public.** Private repositories return 404 for
  anonymous visitors. List them under "In Development" without a hyperlink instead.
- **Verify every link before committing.** Repository names use inconsistent
  separators and casing (`green_hydrogen`, `Biosteam_plus`, `LCA-copilot`), so
  guessed URLs usually 404.
- **Do not feature forks** as SDAI's own work. `tiangong-lca-mcp`,
  `supply-chain-sustainability`, and `Generative-AI-Indepth-Basic-to-Advance` are
  forks of external projects.
- **Keep the website link pointing at `https://sdai-labs.com`.** The `sdai.org`
  domain is not ours; it is a parked domain listed for sale.
- **Match the copy rules on the website:** plain engineering language (process
  model, TEA, LCA, inventory, assumptions, scenarios), no unsupported maturity or
  performance claims.

Product names and statuses should stay consistent with the website's product
status list.

# Suisave.nix

## Self-imposed requirements

1. Keep up with upstream; the `main` branch will follow `gh:leogabac/suisave`, and I'll work on the `flake` branch.
1. Make no modifications to the existing source code.
1. Keep new code minimal, easy to maintain, and as future-proof as possible.

## To-do list for this fork

- Short term
  - [ ] Package suisave for nixOS through `./package.nix`; make it available to any user through `../flake.nix`.
  - [ ] Document in `../README.md` how to install this flake on any nixOS system.
  - [ ] If needed, write a module with any system options.

- Medium term
  - [ ] Write a home-manager module to configure suisave.
  - [ ] Modify the documentation (`../docs`) to include comments regarding this flake, when needed.
  - [ ] Upstream this fork.

- Perhaps
  - [ ] Submit suisave to nixpkgs.

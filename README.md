# aws-2026-12-15-exercise

Design sketch for the 1215 AWS lab exercise — **no CloudFormation template in this repo** (it was
removed; earlier revisions live in git history: `git log -- template.yaml`).

Per `flowchart.md` (the spec):

- Region **eu-north-1**, VPC **10.20.0.0/16**, **2 AZs** (a, b)
- One **EC2** in each private subnet (AZ-a, AZ-b)
- One **RDS** (Aurora Serverless) instance per AZ: writer AZ-a, reader AZ-b — reader promotes on failover
- **Internet gateway → ALB** in the public subnet; EC2 and RDS live in the private subnets
- CIDRs per the numbering convention: public 10.20.0.0/24 (AZ-a), 10.20.8.0/24 (AZ-b);
  private 10.20.32.0/24 (AZ-a), 10.20.40.0/24 (AZ-b); reserved for growth: 10.20.64.0/24
- Private subnets are offline by design: no NAT, no routes — Aurora is reached only from the
  EC2 security group on the DB port (5432)

## files

- `flowchart.md` — the spec (written by hand)
- `architecture.svg` — the diagram, with the entire `explainer.md` embedded as a text panel
- `explainer.md` — the reasoning (Swedish)
- `architecture.png` — rendered locally from the SVG (`rsvg-convert -w 1800 -o architecture.png architecture.svg`,
  needs `librsvg2-bin`); gitignored, not committed

## rules

- Publishing goes to **GitHub only**; nothing in this repo is pushed/deployed to AWS
  (the sandbox account's SCP limits it to us-east-1 — this artifact targets eu-north-1).
- The SVG panel regenerates from `explainer.md`: `textwrap`-expand the markdown into
  `<text>` rows, recompute the `viewBox` height, then re-render the PNG.

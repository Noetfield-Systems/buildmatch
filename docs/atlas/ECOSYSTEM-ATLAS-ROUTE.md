# Ecosystem Atlas Route — BuildWorkflow FieldChange

- System ID: sys.buildworkflow
- Product identity: BuildWorkflow construction workflow and field-change product operated under Noetfield Systems Inc.
- Production code: branch `product/buildworkflow-fieldchange-mvp`, path `apps/fieldchange`.
- Do not deploy the production FieldChange product from the default `main` branch or legacy `gh-pages`.
- Deploying the construction application and editing the marketing front door are separate workstreams.

## Source boundaries
- This repository owns the FieldChange application code and its native construction workflow/customer data.
- The sibling `jobframe` repository owns BuildWorkflow's public marketing and lead-intake front door.
- RenovateMatch is an independent construction/renovation marketplace and must not inherit BuildWorkflow data or customers.
- No cross-product data migration or customer merger without explicit source-owner authorization.

Cross-system map: https://github.com/Noetfield-Systems/ECOSYSTEM-ATLAS

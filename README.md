![Level 9 Enterprise Cloud ML](./Level%209.png?raw=true)

# Level 9 Enterprise Cloud Machine Learning Deployment

## System Architecture

```mermaid
flowchart TD
  N1["`**Package the trained classifier**
Azure ML registers version 2 of the Level 8 MLflow model.`"]
  N2["`**Deploy behind the managed endpoint**
The production-v2 deployment initially receives zero routed traffic.`"]
  N3["`**Confirm direct scoring parity**
Azure ML returns the same class as the local model for the validation record.`"]
  N4["`**Verify routed scoring at 100 percent**
The normal endpoint URL sends all traffic to production-v2 and returns the expected class.`"]
  N5["`**Decommission the serving resources**
The endpoint and managed compute are removed. The registered model and evidence are retained.`"]
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
```

Direct scoring established prediction parity before traffic was routed. The routed request then confirmed that the endpoint served the same prediction. Decommissioning removed the endpoint, deployment, and managed compute. The registered model and certification evidence were retained. Automatic input and output collection did not initialize, and Application Insights was disabled.

## Project summary

This project extended a governed Level 8 MLflow classification package into an Azure Machine Learning managed online endpoint. Registered model `Level_8_Production_Classifier:2` was deployed as `production-v2`, validated through direct scoring at zero endpoint traffic, and then activated as the endpoint's sole 100 percent route.

The local model, direct Azure deployment invocation, and normal routed endpoint invocation returned the same class prediction for the certified validation record. Azure logged `POST /score 200`.

**Lifecycle status:** `CERTIFIED, THEN DECOMMISSIONED`

**Serving certification:** `PASS WITH MONITORING LIMITATION`

Real-time inference and routing passed. Automatic model-input and model-output collection did not initialize, and Application Insights was disabled. This repository therefore does not claim complete production observability.

After certification, explicit authorization was provided to delete the endpoint. On 17 September 2026, Azure CLI returned exit code `0`; both endpoint `show` failure and endpoint-list absence confirmed deletion. The contained deployment and managed compute were removed. The registered model, Azure ML workspace, resource group, and local evidence were preserved.

## Certified cloud configuration

| Component | Certified value |
|---|---|
| Region | West US 2 |
| Resource group | `rg-final-enterprise-cloud-ml` |
| Azure ML workspace | `mlw-final-enterprise-cloud-ml` |
| Endpoint | `level8-bank-endpoint-r3` |
| Deployment | `production-v2` |
| Registered model | `Level_8_Production_Classifier:2` |
| Compute | `Standard_D2as_v4 x 1` |
| Certified traffic | `production-v2 = 100%` |
| Current endpoint state | `Deleted and absence verified` |
| Current managed compute | `Removed with endpoint` |
| Local prediction | `0` |
| Azure prediction | `[0]` |

## Repository map

- `docs/ARCHITECTURE.md` - verified request and serving architecture
- `docs/DEPLOYMENT_GUIDE.md` - controlled deployment sequence
- `docs/OPERATIONS_RUNBOOK.md` - health, routing, rollback, and deletion checks
- `docs/MODEL_CARD.md` - model purpose, contract, evidence, and limits
- `docs/REQUEST_SCHEMA.md` - exact 16-field input contract
- `docs/SECURITY.md` - credential and access boundaries
- `docs/MONITORING_LIMITATIONS.md` - unresolved telemetry state
- `docs/COST_GOVERNANCE.md` - running-cost estimate and decommission decision
- `PUBLICATION_BOUNDARY.md` - supported and unsupported public claims
- `evidence/DEPLOYMENT_CERTIFICATION_SUMMARY.json` - structured verified facts
- `evidence/ENDPOINT_DECOMMISSION_SUMMARY.json` - structured R5 deletion evidence
- `SHA256SUMS.txt` - integrity hashes

## Technology

Azure Machine Learning, managed online endpoints, Azure CLI ML extension, MLflow 3.15.1, Azure ML inference server 1.5.1, scikit-learn 1.6.1, skops 0.14.0, pandas 2.2.3, NumPy 2.1.3, Python, YAML, JSON, SHA256, Git, and GitHub.

## Publication status

Published under the `Get-AZ` account at `https://github.com/Get-AZ/Level-9-Enterprise-Cloud-ML`. The public repository contains the governed documentation and evidence boundary described above; it excludes credentials, raw data, model binaries, and private audit logs.

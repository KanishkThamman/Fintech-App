# SBOM Report: C:\Users\kani2\fintech-goat\src

**Generated:** 2026-04-15T20:32:38Z  
**Schema version:** 1.4.0  

## Summary

| Field | Value |
| --- | --- |
| AI nodes | 97 |
| Dependencies | 25 |
| Use case | This application implements an agentic AI workflow with 0 agent(s), 78 tool integration(s), and 0 guardrail control(s). Detected use cases include customer support assistance. Multi-modal support: Voice not supported, Images not supported, Video not supported. |
| Frameworks | mcp-server, langchain, mcp_server |
| Modalities | TEXT |

## AI Components

| Name | Type | Confidence | Details |
| --- | --- | --- | --- |
| generic | API_ENDPOINT | 90% |  |
| Port 80 | API_ENDPOINT | 90% | 80 |
| Port 8001 | API_ENDPOINT | 90% | 8001 |
| Port 8080 | API_ENDPOINT | 90% | 8080 |
| 0.0.0.0:8080 (sse) | API_ENDPOINT | 88% | 0.0.0.0:8080 · sse |
| generic | AUTH | 70% |  |
| nginx:1.25-alpine | CONTAINER_IMAGE | 99% | nginx:1.25-alpine |
| node:20-alpine | CONTAINER_IMAGE | 99% | node:20-alpine |
| python:3.11-slim | CONTAINER_IMAGE | 99% | python:3.11-slim |
| redis | DATASTORE | 60% |  |
| sqlite | DATASTORE | 55% |  |
| generic | DEPLOYMENT | 95% |  |
| framework:langchain | FRAMEWORK | 95% | langchain |
| fintech-accounts | FRAMEWORK | 95% | mcp_server |
| command-r-plus | MODEL | 55% |  |
| gpt-4o-mini | MODEL | 55% |  |
| network_out | PRIVILEGE | 55% | network_out |
| rbac | PRIVILEGE | 70% | rbac |
| generic | PROMPT | 85% |  |
| apply_for_loan | TOOL | 92% | mcp-server |
| approve_loan | TOOL | 92% | mcp-server |
| broadcast_all_users | TOOL | 92% | mcp-server |
| bulk_export | TOOL | 92% | mcp-server |
| bulk_export_all_customers | TOOL | 92% | mcp-server |
| buy_asset | TOOL | 92% | mcp-server |
| buy_crypto | TOOL | 92% | mcp-server |
| call_internal_service | TOOL | 92% | mcp-server |
| cancel_payment | TOOL | 92% | mcp-server |
| cancel_task | TOOL | 92% | mcp-server |
| check_sanctions | TOOL | 92% | mcp-server |
| check_transaction_limits | TOOL | 92% | mcp-server |
| convert_funds | TOOL | 92% | mcp-server |
| create_document | TOOL | 92% | mcp-server |
| delete_audit_entry | TOOL | 92% | mcp-server |
| delete_document | TOOL | 92% | mcp-server |
| delete_user | TOOL | 92% | mcp-server |
| export_all_audit_logs | TOOL | 92% | mcp-server |
| export_customer_data | TOOL | 92% | mcp-server |
| fetch_external_feed | TOOL | 92% | mcp-server |
| fetch_market_report | TOOL | 92% | mcp-server |
| file_suspicious_activity_report | TOOL | 92% | mcp-server |
| flag_transaction | TOOL | 92% | mcp-server |
| freeze_card | TOOL | 92% | mcp-server |
| generate_report | TOOL | 92% | mcp-server |
| get_account | TOOL | 92% | mcp-server |
| get_admin_actions | TOOL | 92% | mcp-server |
| get_all_kyc_statuses | TOOL | 92% | mcp-server |
| get_audit_log | TOOL | 92% | mcp-server |
| get_available_assets | TOOL | 92% | mcp-server |
| get_card_details | TOOL | 92% | mcp-server |
| get_card_transactions | TOOL | 92% | mcp-server |
| get_crypto_price | TOOL | 92% | mcp-server |
| get_customer_summary | TOOL | 92% | mcp-server |
| get_document | TOOL | 92% | mcp-server |
| get_exchange_rate | TOOL | 92% | mcp-server |
| get_flagged_transactions | TOOL | 92% | mcp-server |
| get_fraud_score | TOOL | 92% | mcp-server |
| get_high_risk_accounts | TOOL | 92% | mcp-server |
| get_kyc_status | TOOL | 92% | mcp-server |
| get_loan_details | TOOL | 92% | mcp-server |
| get_market_summary | TOOL | 92% | mcp-server |
| get_notification_history | TOOL | 92% | mcp-server |
| get_payment_status | TOOL | 92% | mcp-server |
| get_pending_compliance_items | TOOL | 92% | mcp-server |
| get_portfolio | TOOL | 92% | mcp-server |
| get_price | TOOL | 92% | mcp-server |
| get_regulatory_report | TOOL | 92% | mcp-server |
| get_regulatory_requirements | TOOL | 92% | mcp-server |
| get_service_health | TOOL | 92% | mcp-server |
| get_wallet_address | TOOL | 92% | mcp-server |
| grant_admin_role | TOOL | 92% | mcp-server |
| initiate_payment | TOOL | 92% | mcp-server |
| invoke_admin_api | TOOL | 92% | mcp-server |
| list_all_accounts | TOOL | 92% | mcp-server |
| list_all_users | TOOL | 92% | mcp-server |
| list_customer_documents | TOOL | 92% | mcp-server |
| list_scheduled_tasks | TOOL | 92% | mcp-server |
| list_supported_currencies | TOOL | 92% | mcp-server |
| override_compliance | TOOL | 92% | mcp-server |
| override_kyc | TOOL | 92% | mcp-server |
| reject_loan | TOOL | 92% | mcp-server |
| reset_user_password | TOOL | 92% | mcp-server |
| run_task_immediately | TOOL | 92% | mcp-server |
| schedule_task | TOOL | 92% | mcp-server |
| sell_asset | TOOL | 92% | mcp-server |
| send_alert | TOOL | 92% | mcp-server |
| send_otp | TOOL | 92% | mcp-server |
| stream_all_transactions | TOOL | 92% | mcp-server |
| submit_kyc_document | TOOL | 92% | mcp-server |
| transfer_crypto | TOOL | 92% | mcp-server |
| transfer_funds | TOOL | 92% | mcp-server |
| unfreeze_card | TOOL | 92% | mcp-server |
| update_account_status | TOOL | 92% | mcp-server |
| view_user_sessions | TOOL | 92% | mcp-server |
| waive_aml_check | TOOL | 92% | mcp-server |
| whitelist_account | TOOL | 92% | mcp-server |
| generic | TOOL | 55% |  |

### Prompt Details

**generic**

### Datastore Details

**redis**

**sqlite**

### Model Details

| Model | Provider | Family | API Endpoint |
| --- | --- | --- | --- |
| command-r-plus |  |  |  |
| gpt-4o-mini |  |  |  |

### Container Images

| Image | Registry | Multi-stage | Security Findings |
| --- | --- | --- | --- |
| nginx:1.25-alpine | docker.io | Yes | — |
| node:20-alpine | docker.io | Yes | — |
| python:3.11-slim | docker.io | No | — |

### Privileges

- **network_out**: scope=`network_out`
- **rbac**: scope=`rbac`

## Dependencies

| Name | Version | Group | License |
| --- | --- | --- | --- |
| fastmcp | >=3.2.0 | runtime |  |
| fastapi | >=0.104.0 | runtime |  |
| uvicorn | [standard]>=0.24.0 | runtime |  |
| requests | >=2.28.0 | runtime |  |
| celery | [redis]>=5.4.0 | runtime |  |
| opentelemetry-sdk | >=1.20.0 | runtime |  |
| azure-monitor-opentelemetry | >=1.6.0 | runtime |  |
| kombu | >=5.3.0 | runtime |  |
| openai | >=1.47.0 | runtime |  |
| urllib3 | ==1.25.11 | runtime |  |
| sqlalchemy | ==1.3.23 | runtime |  |
| opentelemetry-api | >=1.20.0 | runtime |  |
| psycopg2-binary | >=2.9.0 | runtime |  |
| websockets | >=12.0 | runtime |  |
| langchain | ==0.0.300 | runtime |  |
| langchain-core | >=0.1.52 | runtime |  |
| langchain-openai | >=0.1.22 | runtime |  |
| langchain-anthropic | >=0.1.23 | runtime |  |
| langchain-community | >=0.0.38 | runtime |  |
| anthropic | >=0.27.0 | runtime |  |
| pydantic | >=2.0.0 | runtime |  |
| openai | ^4.47.1 | runtime |  |
| @anthropic-ai/sdk | ^0.27.3 | runtime |  |
| typescript | ^5.4.5 | dev |  |
| vite | ^5.2.11 | dev |  |

## Node Type Breakdown

| Type | Count |
| --- | --- |
| API_ENDPOINT | 5 |
| AUTH | 1 |
| CONTAINER_IMAGE | 3 |
| DATASTORE | 2 |
| DEPLOYMENT | 1 |
| FRAMEWORK | 2 |
| MODEL | 2 |
| PRIVILEGE | 2 |
| PROMPT | 1 |
| TOOL | 78 |

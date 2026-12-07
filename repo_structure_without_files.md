# Repository structure

Generated from the working tree; hidden folders, generated dependency/cache folders, and entries containing "untitled" are omitted.

```text
industrial-ai-platform/
|-- api/
|   |-- models/
|   |-- routes/
|   +-- services/
|-- applications/
|   |-- anomaly-monitoring-service/
|   |-- api-gateway/
|   |-- core/
|   |-- predictive-maintenance-service/
|   |-- process-optimization-service/
|   |-- reporting-service/
|   +-- root-cause-analysis-service/
|-- config/
|   |-- environments/
|   |   |-- development/
|   |   |-- production/
|   |   +-- staging/
|   |-- feature-flags/
|   |-- platform-config/
|   +-- tier-activation/
|-- core/
|   |-- cognition/
|   |-- features/
|   |-- models/
|   |   |-- anomaly-models/
|   |   |-- energy-optimization/
|   |   |-- model-registry/
|   |   |-- predictive-maintenance/
|   |   |-- process-yields/
|   |   +-- regression/
|   |-- reasoning/
|   |-- services/
|   +-- simulator/
|-- data_platform/
|   |-- data-lake/
|   |   |-- curated-zone/
|   |   |-- labeled/
|   |   |-- metadata-catalog/
|   |   |-- processed-zone/
|   |   |-- raw-zone/
|   |   +-- training/
|   |-- data-quality/
|   |-- feature-store/
|   |-- historian-connectors/
|   |-- ingestion/
|   |   |-- batch/
|   |   |-- edge-ingestion/
|   |   +-- streaming/
|   |-- schema-registry/
|   |-- synthetic/
|   |   |-- data-exploration/
|   |   +-- hydrogen_network/
|   |       +-- v1/
|   +-- time-series-engine/
|-- digital-twin/
|   |-- causal-models/
|   |   |-- bayesian-networks/
|   |   |-- failure-propagation/
|   |   +-- root-cause-graphs/
|   |-- equipment-models/
|   |   |-- compressors/
|   |   |-- heat-exchangers/
|   |   |-- pumps/
|   |   |-- reactors/
|   |   +-- turbines/
|   |-- knowlegde-graph/
|   |-- ontology/
|   |   +-- anaconda_projects/
|   |       +-- db/
|   |-- operational_knowledge/
|   |   |-- flare_safety/
|   |   |   |-- best_practices/
|   |   |   |-- incidents/
|   |   |   |-- kg/
|   |   |   |-- sop/
|   |   |   |-- troubleshooting/
|   |   |   +-- vector_ready/
|   |   |-- hydrogen_network/
|   |   |   |-- best_practices/
|   |   |   |-- incidents/
|   |   |   |-- kg/
|   |   |   |-- sop/
|   |   |   |-- troubleshooting/
|   |   |   +-- vector_ready/
|   |   |-- hydrogen_psa/
|   |   |   |-- best_practices/
|   |   |   |-- incidents/
|   |   |   |-- kg/
|   |   |   |-- sop/
|   |   |   |-- troubleshooting/
|   |   |   +-- vector_ready/
|   |   +-- rotating_equipment/
|   |       |-- best_practices/
|   |       |-- incidents/
|   |       |-- kg/
|   |       |-- sop/
|   |       |-- troubleshooting/
|   |       +-- vector_ready/
|   |-- process-models/
|   |   |-- petrochemical-units/
|   |   |-- refinery-units/
|   |   +-- utilities/
|   |-- semantic_engineering/
|   |   +-- hydrogen_network/
|   |       |-- 0_project_definition/
|   |       |-- 1_domain_research/
|   |       |   |-- inference_semantics/
|   |       |   |-- measurement_evidence/
|   |       |   |-- semantic_grammar/
|   |       |   |-- temporal_semantics/
|   |       |   +-- vocabulary_clusters/
|   |       |-- 2_semantic_foundation/
|   |       +-- 3_competency_questions/
|   +-- simulation/
|       |-- physics-models/
|       |-- process-simulation/
|       +-- scenario-simulation/
|-- docs/
|   |-- api/
|   |-- architecture/
|   |-- deployment/
|   |-- ml-models/
|   |-- optimization/
|   |-- reasoning/
|   +-- user-guides/
|-- engines/
|   |-- anomaly-detection-engine/
|   |   |-- api/
|   |   |-- detectors/
|   |   |   |-- autoencoder/
|   |   |   |-- isolation-forest/
|   |   |   |-- lstm/
|   |   |   |-- statistical/
|   |   |   +-- transformer/
|   |   |-- feature-pipelines/
|   |   |-- inference/
|   |   |-- model-registry/
|   |   +-- training/
|   |-- kpi-engine/
|   |   |-- aggregation/
|   |   |-- api/
|   |   |-- calculation-engine/
|   |   +-- kpi-library/
|   |-- optimization-engine/
|   |   |-- api/
|   |   |-- lp-models/
|   |   |-- milp-models/
|   |   |-- nonlinear-models/
|   |   +-- solver-interface/
|   |-- reliability-engine/
|   |   |-- failure-models/
|   |   |-- maintenance-recommendation/
|   |   +-- rca-engine/
|   +-- structured-data-engine/
|       |-- api/
|       |-- feature-engineering/
|       |-- ingestion/
|       |-- query-engine/
|       +-- schema-mapping/
|-- frontend/
|   |-- public/
|   +-- src/
|       |-- app/
|       |   |-- adaptive_intelligence/
|       |   |-- anomaly/
|       |   |-- dashboard/
|       |   |-- intelligence/
|       |   |-- optimization/
|       |   |-- sign-in/
|       |   |   +-- [[...sign-in]]/
|       |   |-- sign-up/
|       |   |   +-- [[...sign-up]]/
|       |   +-- simulation/
|       |-- assets/
|       |-- components/
|       |   |-- charts/
|       |   |-- layout/
|       |   +-- ui/
|       |-- features/
|       |-- hooks/
|       |-- lib/
|       |-- services/
|       |-- store/
|       |-- styles/
|       +-- types/
|-- ingestion/
|   |-- chunking/
|   |-- embeddings/
|   |-- evaluation/
|   |-- metadata/
|   |-- vector-store/
|   +-- vector_store/
|-- intelligence_hub/
|   |-- config/
|   |-- reasoning/
|   |   |-- causal-ai/
|   |   |   |-- bayesian-networks/
|   |   |   |   |-- engine/
|   |   |   |   |-- mapping/
|   |   |   |   |-- models/
|   |   |   |   +-- scenarios/
|   |   |   |-- causal-graph-builder/
|   |   |   |-- fault-tree-reasoning/
|   |   |   +-- inference-engine/
|   |   |-- knowledge-integration/
|   |   |   |-- equipment-knowledge/
|   |   |   |-- operational-guidelines/
|   |   |   +-- process-knowledge/
|   |   |-- llm-orchestrator/
|   |   |   |-- api/
|   |   |   |-- chain-of-thought/
|   |   |   |-- explanation-engine/
|   |   |   |-- prompt-engine/
|   |   |   +-- reasoning-pipelines/
|   |   +-- rag_engine/
|   |       |-- chunking/
|   |       |-- config/
|   |       |-- document_ingestion/
|   |       |-- embeddings/
|   |       |-- generation/
|   |       |-- knowledge-base/
|   |       |   |-- conversations/
|   |       |   |   |-- docs_clean/
|   |       |   |   +-- docs_raw/
|   |       |   +-- docs/
|   |       |-- pipelines/
|   |       |-- retrieval/
|   |       |-- services/
|   |       |   +-- agents/
|   |       |-- utils/
|   |       +-- vector_store/
|   |           |-- anomaly/
|   |           |-- conversations/
|   |           |-- maintenance/
|   |           |-- petrochem/
|   |           |-- refinery/
|   |           +-- vector_db/
|   |-- services/
|   +-- utils/
|-- interfaces/
|   |-- admin-console/
|   |-- industrial-dashboard/
|   |   |-- anomaly-monitor/
|   |   |-- asset-view/
|   |   |-- kpi-panels/
|   |   |-- optimization-console/
|   |   +-- root-cause-view/
|   +-- mobile-client/
|-- knowledge/
|   |-- asset-hierarchy/
|   |   |-- petrochemical/
|   |   |-- refinery/
|   |   +-- utilities/
|   |-- bayesian-graphs/
|   |-- failure-trees/
|   |   |-- compressors/
|   |   |-- heat-exchangers/
|   |   |-- pumps/
|   |   +-- reactors/
|   |-- kpi-definitions/
|   |-- process-models/
|   +-- sop-library/
|-- logs/
|-- ml/
|   +-- hydrogen_network/
|-- models/
|   +-- models--sentence-transformers--all-MiniLM-L6-v2/
|       |-- blobs/
|       |-- refs/
|       +-- snapshots/
|           +-- c9745ed1d9f207416be6d2e6f8de32d1f16199bf/
|               +-- 1_Pooling/
|-- notebooks/
|-- optimization/
|   |-- petrochemical/
|   |   +-- feedstock-allocation/
|   |-- refinery/
|   |   |-- crude-blending/
|   |   |-- energy-management/
|   |   +-- hyrogen-network/
|   +-- utilities/
|       |-- power-dispatch/
|       +-- steam-network/
|-- platform/
|   |-- audit_trail/
|   |-- authentication/
|   |-- authorization/
|   |-- configuration-service/
|   |-- identity-access/
|   |-- logging/
|   |-- monitoring/
|   |-- notification-service/
|   |-- service-discovery/
|   +-- telemetry/
|-- platform_strategy/
|   |-- _master_index/
|   |-- branding/
|   |   |-- linkedin/
|   |   |   |-- eng/
|   |   |   +-- tr/
|   |   |-- logos/
|   |   |-- screenshots/
|   |   +-- visual_identity/
|   |-- business_development/
|   |   |-- account_lists/
|   |   |-- contact_research/
|   |   |-- customer_profiles/
|   |   |-- email-templates/
|   |   |-- executive_search/
|   |   |-- meeting_notes/
|   |   |-- outreach_campaigns/
|   |   +-- partner_ecosystem/
|   |-- commercialization/
|   |   |-- go_to_market/
|   |   |-- pilot_programs/
|   |   |-- pricing/
|   |   +-- roi_models/
|   |-- enterprise_architecture/
|   |   |-- deployment_models/
|   |   |-- diagrams/
|   |   |-- implementation_roadmaps/
|   |   |-- industrial_cognition/
|   |   |-- industrial_data_quality_observability/
|   |   |-- integrations/
|   |   |-- ontology/
|   |   +-- platform_architecture/
|   |-- investor_relations/
|   |   |-- funding_strategy/
|   |   |-- market_analysis/
|   |   |-- pitch_decks/
|   |   +-- valuation_models/
|   |-- product_positioning/
|   |   |-- capability_maps/
|   |   |-- competetive_positioning/
|   |   |-- industrial_cognition/
|   |   |-- messaging/
|   |   |-- narratives/
|   |   +-- terminology/
|   |-- research/
|   |   |-- competitors/
|   |   |-- industrial_ai/
|   |   |-- industry_trends/
|   |   +-- market_research/
|   |-- roadmap/
|   |   |-- expansion_strategy/
|   |   |-- platform_vision/
|   |   +-- product_roadmap/
|   |-- sales_assets/
|   |   |-- brochures/
|   |   |-- client_presentations/
|   |   |   +-- video/
|   |   |       +-- narratives/
|   |   |-- demo_strategy/
|   |   |-- editorial_design_system/
|   |   |-- linkedin_posts/
|   |   |   |-- eng/
|   |   |   |   |-- definition/
|   |   |   |   |-- deployment_stages/
|   |   |   |   |-- scenarios/
|   |   |   |   |   |-- linkedin_post/
|   |   |   |   |   +-- source_files/
|   |   |   |   +-- value_proposition/
|   |   |   +-- tur/
|   |   |       |-- definition/
|   |   |       |-- deployment_stages/
|   |   |       |-- scenario/
|   |   |       |   |-- linkedin_posts/
|   |   |       |   +-- source_files/
|   |   |       +-- value_proposition/
|   |   |-- objection_intelligence/
|   |   |-- one_pagers/
|   |   |-- proposal_templates/
|   |   |-- sales_deck/
|   |   +-- visual_strategy/
|   |       |-- presentation_slides/
|   |       +-- web_screenshots/
|   +-- zold_deck/
|       +-- images/
|-- rl/
|   |-- agent/
|   |-- feedback/
|   |-- policy_store/
|   +-- training/
|-- scripts/
|-- sdk/
|   |-- cli/
|   |-- js-sdk/
|   +-- python-sdk/
|-- terraform/
|   |-- environments/
|   |   +-- dev/
|   |-- global/
|   +-- modules/
|       |-- auto_schedule/
|       +-- ec2_optimized/
|-- tests/
|   |-- integration/
|   |-- ml-tests/
|   |-- system-tests/
|   +-- unit/
|-- tiers/
|   |-- core/
|   |   |-- anomaly-detection/
|   |   |-- dashboard/
|   |   +-- historian-integration/
|   |-- enterprise/
|   |   |-- causal-ai/
|   |   |-- multi-site-management/
|   |   +-- optimization-engine/
|   +-- professional/
|       |-- kpi-engine/
|       |-- rag-reasoning/
|       +-- root-cause-analysis/
|-- tools/
|   |-- benchmarking/
|   |-- dataset-generators/
|   |-- icp_presentation_studio/
|   |   |-- architecture/
|   |   |-- assets/
|   |   |   |-- audio/
|   |   |   |-- branding/
|   |   |   |-- fonts/
|   |   |   |-- logos/
|   |   |   +-- outro/
|   |   |-- config/
|   |   |-- input/
|   |   |   |-- narration/
|   |   |   |   +-- slides/
|   |   |   +-- presentation/
|   |   |-- output/
|   |   |   |-- audio/
|   |   |   |-- images/
|   |   |   |-- subtitles/
|   |   |   |-- temp/
|   |   |   +-- video/
|   |   |       +-- slides/
|   |   |-- src/
|   |   |   |-- audio/
|   |   |   |-- exporters/
|   |   |   |-- models/
|   |   |   |-- narration/
|   |   |   |-- ppt/
|   |   |   |-- render/
|   |   |   |-- subtitles/
|   |   |   |-- timeline/
|   |   |   +-- utils/
|   |   +-- tests/
|   +-- simulation-tools/
+-- utils/
```

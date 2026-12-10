swarm_run_id: "swarm-prod-8942a"
orchestrator: "LangGraph v0.2 · Stateful Checkpointer"
execution_trace:
  - step: 1
    node: "supervisor_router"
    action: "decomposed_task -> [schema_profile, hybrid_retrieval, transform_exec]"
    latency_ms: 42
  - step: 2
    node: "profiler_agent"
    status: "SUCCESS"
    inferred_schema: "parquet_nested | 14_columns | strict_typing=true"
  - step: 3
    node: "hybrid_rag_agent"
    retrieval: "pgvector(top_k=5) ∩ postgresql(tenant_id='org_04', budget<=500)"
    guardrail: "PASSED"
  - step: 4
    node: "healing_agent"
    trigger: "None (0 retries required · trace persisted to DynamoDB/Langfuse)"

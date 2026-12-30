---
title: "Get audit logs"
description: "Retrieve audit log records for the authenticated user's organization in OCSF format."
source: "https://docs.langchain.com/langsmith/smith-api/audit-logs/get-audit-logs"
category: "docs"
tags: [docs, langsmith, smith-api, audit-logs, get-audit-logs]
---

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.langchain.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.langchain.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Get audit logs

> Retrieve audit log records for the authenticated user's organization in OCSF format.

Requires both start_time and end_time parameters to filter logs within a date range.
Returns the newest logs first. A page carries next_cursor, which is the value to send
back as cursor for the next page, and null once the last page has been read.

Returns results in OCSF API Activity (Class UID: 6003) format,
which is compatible with security monitoring and SIEM tools.
Reference: https://schema.ocsf.io/1.7.0/classes/api_activity

## OpenAPI

**/langsmith/langsmith-platform-openapi.json get /api/v1/audit-logs**

````yaml
openapi: 3.1.0
info:
  title: LangSmith
  description: >+
    The LangSmith API is used to programmatically create and manage LangSmith
    resources.

    ## Host

    https://api.smith.langchain.com

    ## Authentication

    To authenticate with the LangSmith API, set the `X-Api-Key` header

    to a valid [LangSmith API
    key](https://docs.langchain.com/langsmith/create-account-api-key#create-a-pat-or-service-key).

  version: 0.1.0
servers:
  - url: /
security: []
tags:
  - name: run
    x-group: Tracing
  - name: runs
    x-group: Tracing
  - name: sessions
    x-group: Tracing
  - name: tracer-sessions
    x-group: Tracing
  - name: threads
    x-group: Threads
  - name: datasets
    x-group: Datasets
  - name: examples
    x-group: Datasets
  - name: evaluators
    x-group: Evaluation
  - name: experiment-view-overrides
    x-group: Evaluation
  - name: experiments
    x-group: Evaluation
  - name: annotation-queues
    x-group: Feedback & Annotation
  - name: annotation_queues
    x-group: Feedback & Annotation
  - name: feedback
    x-group: Feedback & Annotation
  - name: feedback-configs
    x-group: Feedback & Annotation
  - name: alert_rules
    x-group: Monitoring
  - name: bulk-exports
    x-group: Monitoring
  - name: charts
    x-group: Monitoring
  - name: commits
    x-group: Prompts & Playground
  - name: directories
    x-group: Prompts & Playground
  - name: hub_environments
    x-group: Prompts & Playground
  - name: playground-settings
    x-group: Prompts & Playground
  - name: prompt-webhooks
    x-group: Prompts & Playground
  - name: prompts
    x-group: Prompts & Playground
  - name: tag-transitions
    x-group: Prompts & Playground
  - name: comments
    x-group: Prompt Hub
  - name: likes
    x-group: Prompt Hub
  - name: optimization-jobs
    x-group: Prompt Hub
  - name: ownerships
    x-group: Prompt Hub
  - name: repos
    x-group: Prompt Hub
  - name: settings
    x-group: Prompt Hub
  - name: tags
    x-group: Prompt Hub
  - name: integrations
    x-group: Integrations & Tools
  - name: mcp
    x-group: Integrations & Tools
  - name: mcp_vendors
    x-group: Integrations & Tools
  - name: oauth
    x-group: Integrations & Tools
  - name: tools
    x-group: Integrations & Tools
  - name: gateway-policies
    x-group: LLM Gateway
  - name: sandboxes
    x-group: Sandboxes
  - name: issues
    x-group: Issues
  - name: issues-agent
    x-group: Issues
  - name: Organizations
    x-group: Administration
  - name: SCIM Tokens
    x-group: Administration
  - name: TTL Settings
    x-group: Administration
  - name: access_policies
    x-group: Administration
  - name: api-key
    x-group: Administration
  - name: audit-logs
    x-group: Administration
  - name: auth
    x-group: Administration
  - name: aws_marketplace
    x-group: Administration
  - name: data_planes
    x-group: Administration
  - name: me
    x-group: Administration
  - name: orgs
    x-group: Administration
  - name: service-accounts
    x-group: Administration
  - name: tenant
    x-group: Administration
  - name: ttl-settings
    x-group: Administration
  - name: usage-limits
    x-group: Administration
  - name: workspaces
    x-group: Administration
  - name: ace
    x-group: System
  - name: backfills
    x-group: System
  - name: features
    x-group: System
  - name: info
    x-group: System
  - name: model-price-map
    x-group: System
  - name: public
    x-group: System
  - name: agents
    x-hidden: true
  - name: custom-apps
  - name: custom_views
  - name: fleet orgs
  - name: fleet secrets
  - name: fleet tenants
  - name: fleet threads
    x-hidden: true
  - name: fleet users
  - name: productfeedback
    x-hidden: true
  - name: rules
  - name: runsanalytics
  - name: sql
  - name: usage
  - name: user-groups
  - name: users
paths:
  /api/v1/audit-logs:
    get:
      tags:
        - audit-logs
      summary: Get audit logs
      description: >-
        Retrieve audit log records for the authenticated user's organization in
        OCSF format.

        Requires both start_time and end_time parameters to filter logs within a
        date range.

        Returns the newest logs first. A page carries next_cursor, which is the
        value to send

        back as cursor for the next page, and null once the last page has been
        read.

        Returns results in OCSF API Activity (Class UID: 6003) format,

        which is compatible with security monitoring and SIEM tools.

        Reference: https://schema.ocsf.io/1.7.0/classes/api_activity
      operationId: get_audit_logs_api_v1_audit_logs_get
      parameters:
        - name: page_size
          in: query
          required: false
          schema:
            anyOf:
              - type: integer
                maximum: 100
                minimum: 1
              - type: 'null'
            description: >-
              Number of audit logs per page, 1 to 100. When omitted, limit is
              used, which defaults to 10.
            title: Page Size
          description: >-
            Number of audit logs per page, 1 to 100. When omitted, limit is
            used, which defaults to 10.
        - name: limit
          in: query
          required: false
          schema:
            type: integer
            maximum: 100
            minimum: 1
            description: >-
              Number of audit logs per page when page_size is omitted. Replaced
              by page_size.
            deprecated: true
            default: 10
            title: Limit
          description: >-
            Number of audit logs per page when page_size is omitted. Replaced by
            page_size.
          deprecated: true
        - name: cursor
          in: query
          required: false
          schema:
            anyOf:
              - type: string
              - type: 'null'
            description: The next_cursor value from the previous page.
            title: Cursor
          description: The next_cursor value from the previous page.
        - name: workspace_id
          in: query
          required: false
          schema:
            anyOf:
              - type: string
                format: uuid
              - type: 'null'
            description: Filter by workspace ID
            title: Workspace Id
          description: Filter by workspace ID
        - name: start_time
          in: query
          required: true
          schema:
            type: string
            format: date-time
            description: Start datetime (inclusive) in ISO 8601 format
            title: Start Time
          description: Start datetime (inclusive) in ISO 8601 format
        - name: end_time
          in: query
          required: true
          schema:
            type: string
            format: date-time
            description: End datetime (inclusive) in ISO 8601 format
            title: End Time
          description: End datetime (inclusive) in ISO 8601 format
        - name: operations
          in: query
          required: false
          schema:
            anyOf:
              - type: array
                items:
                  $ref: '#/components/schemas/AuditLogOperation'
              - type: 'null'
            description: >-
              Filter by operation names. If omitted, all operations are
              returned.
            title: Operations
          description: Filter by operation names. If omitted, all operations are returned.
        - name: actor_ls_user_ids
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                  format: uuid
                type: array
              - type: 'null'
            description: Filter by human actor (ls_user_id).
            title: Actor Ls User Ids
          description: Filter by human actor (ls_user_id).
        - name: actor_api_key_ids
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                  format: uuid
                type: array
              - type: 'null'
            description: Filter by API key actor (api_key_id).
            title: Actor Api Key Ids
          description: Filter by API key actor (api_key_id).
        - name: resource_ids
          in: query
          required: false
          schema:
            anyOf:
              - items:
                  type: string
                type: array
              - type: 'null'
            description: >-
              Filter by resource ID. Matches if any resource ID is present on
              the log.
            title: Resource Ids
          description: >-
            Filter by resource ID. Matches if any resource ID is present on the
            log.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ListAuditLogsOCSFResponse'
        '422':
          description: Validation Error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HTTPValidationError'
      security:
        - API Key: []
        - Organization ID: []
        - Bearer Auth: []
components:
  schemas:
    AuditLogOperation:
      type: string
      enum:
        - create_api_key
        - delete_api_key
        - create_personal_access_token
        - delete_personal_access_token
        - revoke_personal_access_token
        - reinstate_personal_access_token
        - create_service_key
        - delete_service_key
        - update_service_key
        - create_role
        - update_role
        - delete_role
        - upsert_role_restriction
        - invite_user_to_org
        - invite_users_to_org_batch
        - add_basic_auth_users_to_org
        - update_basic_auth_user
        - delete_org_pending_member
        - update_org_pending_member
        - delete_org_member
        - update_org_member
        - create_sso_settings
        - update_sso_settings
        - delete_sso_settings
        - update_default_sso_provision_organization
        - update_login_methods
        - create_oidc_integration
        - update_oidc_integration
        - delete_oidc_integration
        - create_federation_rule
        - update_federation_rule
        - delete_federation_rule
        - create_oidc_sso_settings
        - update_oidc_sso_settings
        - delete_oidc_sso_settings
        - delete_oidc_sso_login_method
        - update_sso_login_protocol
        - update_organization_info
        - update_business_info
        - update_payment_plan
        - update_payment_method
        - create_payment_setup_intent
        - create_payment_checkout_session
        - confirm_payment_checkout_session
        - create_payment_account_link
        - create_workspace
        - update_workspace
        - delete_workspace
        - add_member_to_workspace
        - add_members_to_workspace_batch
        - delete_workspace_member
        - update_workspace_member
        - delete_workspace_pending_member
        - update_workspace_pending_member
        - read_workspace_encrypted_secrets
        - read_workspace_secrets
        - update_workspace_secrets
        - delete_workspace_secret
        - upsert_workspace_secret
        - read_org_encrypted_secrets
        - update_org_secrets
        - unshare_entities
        - upsert_slack_app_configuration
        - delete_slack_app_configuration
        - upsert_github_app_configuration
        - update_github_app_configuration
        - delete_github_app_configuration
        - upsert_builtin_oauth_app
        - delete_builtin_oauth_app
        - upsert_gitlab_connection
        - delete_gitlab_connection
        - set_tenant_handle
        - create_tag_key
        - update_tag_key
        - delete_tag_key
        - create_tag_value
        - update_tag_value
        - delete_tag_value
        - create_tagging
        - delete_tagging
        - create_agent
        - create_agent_environment
        - update_agent
        - delete_agent
        - create_agent_runtime_binding
        - update_agent_runtime
        - create_agent_environment_api_key
        - delete_agent_environment_api_key
        - create_agent_federated_login
        - delete_agent_federated_login
        - disable_agent_environment
        - enable_agent_environment
        - create_tracer_session
        - update_tracer_session
        - delete_tracer_session
        - delete_tracer_sessions
        - list_rules
        - delete_runs
        - share_run
        - unshare_run
        - share_thread
        - unshare_thread
        - create_dataset
        - create_csv_dataset
        - create_experiment_via_upload
        - create_playground_experiment
        - create_comparative_experiment
        - delete_comparative_experiment
        - delete_dataset
        - delete_datasets
        - update_dataset
        - update_dataset_version
        - update_dataset_splits
        - share_dataset
        - unshare_dataset
        - clone_dataset
        - download_dataset
        - create_example
        - create_examples
        - update_example
        - update_examples
        - update_examples_metadata
        - sync_examples
        - delete_example
        - delete_examples
        - create_bulk_export
        - cancel_bulk_export
        - read_bulk_export_destination
        - create_bulk_export_destination
        - update_bulk_export_destination
        - delete_bulk_export_destination
        - update_ttl_settings
        - update_workspace_pat_access_policy
        - update_usage_limit
        - delete_usage_limit
        - create_model_price_map
        - update_model_price_map
        - delete_model_price_map
        - create_chart
        - update_chart
        - delete_chart
        - create_chart_section
        - update_chart_section
        - delete_chart_section
        - clone_chart_section
        - create_org_chart
        - update_org_chart
        - delete_org_chart
        - create_org_chart_section
        - update_org_chart_section
        - delete_org_chart_section
        - create_prompt_webhook
        - update_prompt_webhook
        - delete_prompt_webhook
        - test_prompt_webhook
        - create_deployment
        - update_deployment
        - delete_deployment
        - cancel_deployment_runs
        - run_deployment_on_behalf_of
        - act_on_deployment_on_behalf_of
        - update_deployment_run_on_behalf_of
        - create_access_policy
        - delete_access_policy
        - list_access_policies
        - read_access_policy
        - update_access_policy
        - attach_access_policies
        - detach_access_policies
        - read_role_access_policies
        - read_team_access_policies
        - create_team
        - update_team
        - delete_team
        - add_team_members
        - attach_team_access_policy
        - detach_team_access_policy
        - remove_team_member
        - create_team_workspace_grant
        - update_team_workspace_grant
        - delete_team_workspace_grant
        - read_user_group_access_policies
        - create_user_group
        - update_user_group
        - delete_user_group
        - add_user_group_members
        - attach_user_group_access_policy
        - detach_user_group_access_policy
        - remove_user_group_member
        - create_user_group_workspace_grant
        - update_user_group_workspace_grant
        - delete_user_group_workspace_grant
        - create_scim_token
        - update_scim_token
        - delete_scim_token
        - create_scim_user
        - update_scim_user
        - delete_scim_user
        - create_scim_group
        - update_scim_group
        - delete_scim_group
        - create_prompt_canvas_quick_action
        - update_prompt_canvas_quick_action
        - delete_prompt_canvas_quick_action
        - create_fleet_usage_limit
        - update_fleet_usage_limit
        - delete_fleet_usage_limit
        - update_credential
        - delete_credential
        - create_experiment_view_override
        - update_experiment_view_override
        - delete_experiment_view_override
        - create_alert_rule
        - update_alert_rule
        - delete_alert_rule
        - test_alert_rule
        - create_forge_configuration
        - update_forge_configuration
        - delete_forge_configuration
        - trigger_forge_configuration
        - add_annotation_queue_reviewer
        - remove_annotation_queue_reviewer
        - get_annotation_queue_reviewers
        - create_custom_view
        - update_custom_view
        - delete_custom_view
        - add_items_to_annotation_queue
        - delete_annotation_queue_item
        - update_annotation_queue_item
        - set_annotation_queue_item_final
        - clear_annotation_queue_item_final
        - update_annotation_queue_item_review
        - get_annotation_queue_item_reviews
        - get_annotation_queue_items
        - submit_nps_response
        - submit_product_feedback
        - update_trace_flight_score
        - create_resource_grant
        - update_resource_grant
        - delete_resource_grant
        - promote_org_resource
        - list_org_resources
        - remove_org_resource
        - create_approval_rule
        - update_approval_rule
        - delete_approval_rule
        - decide_approval_request
        - create_snowflake_installation
        - disable_snowflake_installation
        - create_mcp_server
        - update_mcp_server
        - delete_mcp_server
        - register_mcp_server_oauth
        - create_mcp_credential_session
        - invoke_mcp_server
        - invoke_mcp_gateway
        - create_mcp_gateway
        - update_mcp_gateway
        - delete_mcp_gateway
        - refresh_mcp_gateway_tools
        - update_mcp_oidc_connection
        - delete_mcp_oidc_connection
        - create_mcp_profile
        - update_mcp_profile
        - delete_mcp_profile
        - create_agent_policy
        - update_agent_policy
        - delete_agent_policy
        - create_credential
        - read_credential_secret
        - read_credential_oauth2
        - create_oauth_provider
        - update_oauth_provider
        - delete_oauth_provider
        - start_oauth_connection
        - confirm_oauth_connection
        - complete_oauth_connection
        - start_agent_auth_secret_input
        - create_agent_auth_connection
        - update_agent_auth_connection
        - delete_agent_auth_connection
        - update_agent_auth_app
        - delete_agent_auth_app
        - create_agent_auth_app_installation
        - delete_agent_auth_app_installation
        - create_agent_auth_oidc_integration
        - update_agent_auth_oidc_integration
        - delete_agent_auth_oidc_integration
        - create_agent_auth_outbound_identity
        - update_agent_auth_outbound_identity
        - delete_agent_auth_outbound_identity
        - issue_agent_auth_outbound_identity_token
        - exchange_agent_auth_outbound_identity_token
        - update_agent_auth_settings
        - resolve_agent_auth_agent
        - link_agent_auth_principal_identity
        - unlink_agent_auth_principal_identity
        - create_agent_auth_app
        - create_deployments_github_repository
        - mint_agent_access_token
        - exchange_workload_token
        - access_resource_with_oversight
        - create_channel_subscription
        - delete_channel_subscription
        - create_tool
        - update_tool
        - delete_tool
        - create_connection
        - update_connection
        - delete_connection
        - create_mcp_vendor_settings
        - update_mcp_vendor_settings
        - delete_mcp_vendor_settings
        - create_evaluator
        - update_evaluator
        - delete_evaluator
        - bulk_delete_evaluators
        - test_evaluator
        - upsert_feature_default_model
        - delete_feature_default_model
        - upsert_feature_disabled_model
        - delete_feature_disabled_model
        - create_fleet_webhook
        - update_fleet_webhook
        - delete_fleet_webhook
        - test_fleet_webhook
        - create_webhook_destination
        - update_webhook_destination
        - delete_webhook_destination
        - test_webhook_destination
        - create_commit
        - create_hub_environment
        - update_hub_environment
        - delete_hub_environment
        - create_directory_commit
        - delete_directory
        - create_gateway_policy
        - update_gateway_policy
        - delete_gateway_policy
        - connect_gateway_vendor_admin_key
        - disconnect_gateway_vendor_admin_key
        - invoke_gateway
        - purchase_prepaid_gateway_provider_credits
        - create_sandbox_proxy_profile
        - update_sandbox_proxy_profile
        - delete_sandbox_proxy_profile
        - create_sandbox_policy
        - update_sandbox_policy
        - delete_sandbox_policy
        - create_computer_environment
        - update_computer_environment
        - archive_computer_environment
        - update_fleet_feedback
        - delete_fleet_feedback
        - trigger_fleet_managed_tools_migration
        - list_sandbox_claims
        - get_sandbox_claim
        - get_sandbox_claim_status
        - create_sandbox_claim
        - update_sandbox_claim
        - delete_sandbox_claim
        - batch_delete_sandbox_claims
        - start_sandbox_claim
        - stop_sandbox_claim
        - generate_sandbox_service_url
        - generate_sandbox_download_url
        - capture_sandbox_snapshot
        - list_sandbox_snapshots
        - get_sandbox_snapshot
        - create_sandbox_snapshot
        - tag_sandbox_snapshot
        - delete_sandbox_snapshot
        - list_sandbox_volumes
        - get_sandbox_volume
        - create_sandbox_volume
        - clone_sandbox_volume
        - update_sandbox_volume
        - delete_sandbox_volume
        - list_sandbox_registries
        - get_sandbox_registry
        - create_sandbox_registry
        - update_sandbox_registry
        - delete_sandbox_registry
        - list_sandbox_functions
        - get_sandbox_function
        - create_sandbox_function
        - update_sandbox_function
        - deploy_sandbox_function
        - delete_sandbox_function
        - generate_sandbox_function_token
        - get_sandbox_function_logs
        - activate_sandbox_cluster
        - cordon_sandbox_cluster
        - retire_sandbox_cluster
        - update_sandbox_cluster_volume_uuid
        - update_sandbox_recreate_refusal
        - map_sandbox_workspace_cluster
        - unmap_sandbox_workspace_cluster
        - register_sandbox_cluster
        - rotate_sandbox_cluster_secret
        - finish_sandbox_cluster_rotation
        - set_sandbox_cluster_default
        - forget_sandbox_cluster
        - create_data_plane
        - delete_data_plane
        - update_data_plane
        - create_annotation_queue
        - populate_annotation_queue
        - delete_annotation_queue
        - delete_annotation_queues
        - update_annotation_queue
        - add_runs_to_annotation_queue
        - export_annotation_queue
        - update_annotation_queue_run
        - delete_annotation_queue_run
        - delete_annotation_queue_runs
        - create_annotation_queue_run_status
        - create_annotation_queue_item_status
        - login
        - send_sso_email_confirmation
        - confirm_sso_user_email
        - provision_sso_user
        - execute_custom_code
        - generate_dataset
        - evaluate_experiment
        - create_feedback
        - create_feedback_formula
        - update_feedback_formula
        - delete_feedback_formula
        - create_feedback_config
        - update_feedback_config
        - delete_feedback_config
        - invalidate_mcp_tools_cache
        - mcp_proxy
        - create_onboarding_state
        - update_onboarding_state
        - create_organization
        - delete_organization
        - delete_pending_organization_invite
        - claim_pending_organization_invite
        - create_playground_settings
        - update_playground_settings
        - delete_playground_settings
        - create_service_account
        - update_service_account
        - delete_service_account
        - create_tenant
        - create_filter_view
        - update_filter_view
        - rename_filter_view
        - delete_filter_view
        - create_redaction_rule
        - update_redaction_rule
        - delete_redaction_rule
        - update_redaction_settings
        - create_insights_job
        - create_insights_job_config
        - update_insights_job_config
        - delete_insights_job_config
        - update_insights_job
        - delete_insights_job
        - read_charts
        - read_chart_preview
        - read_chart
        - read_chart_section
        - validate_example
        - validate_examples
        - read_shared_delta
        - read_shared_delta_stream
        - generate_shared_dataset_query
        - generate_runs_query
        - read_tracing_dashboard
        - generate_insights_job_config
        - read_dataset_delta
        - delete_pending_workspace_invite
        - claim_pending_workspace_invite
        - list_annotation_queues
        - get_annotation_queue
        - get_annotation_queue_runs
        - get_annotation_queue_run
        - get_annotation_queues_for_run
        - get_annotation_queue_size
        - get_annotation_queue_archived_size
        - get_annotation_queue_total_size
        - resolve_annotation_queue_run
        - get_audit_logs
        - get_sso_settings
        - list_bulk_exports
        - list_bulk_export_destinations
        - get_bulk_export
        - get_bulk_export_runs
        - get_bulk_export_run
        - get_bulk_export_runs_filtered
        - list_chart_sections
        - get_dataset_versions
        - diff_dataset_versions
        - get_dataset_version
        - read_dataset_share_state
        - count_examples
        - list_feedback_formulas
        - get_feedback_formula
        - list_feedback_configs
        - get_mcp_tools
        - mcp_proxy_get
        - get_onboarding_state
        - read_model_price_map
        - list_organizations
        - get_organization_info
        - get_organization_billing_info
        - get_org_dashboard
        - get_company_info
        - list_organization_roles
        - list_permissions
        - list_pending_organization_invites
        - list_org_members
        - get_org_usage
        - get_granular_usage_traces
        - export_granular_usage_traces_csv
        - get_granular_usage_deployments
        - export_granular_usage_deployments_csv
        - export_usage_backfill_csv
        - get_login_methods
        - get_sso_settings_current
        - list_org_service_keys
        - list_org_personal_access_tokens
        - list_all_org_personal_access_tokens
        - list_service_accounts
        - get_service_account
        - list_filter_views
        - get_filter_view
        - list_insights_jobs
        - list_insights_job_configs
        - get_insights_job
        - get_insights_job_runs
        - get_run_cluster
        - get_usage_limits
        - get_org_usage_limits
        - list_workspaces
        - list_pending_workspace_invites
        - get_workspace_stats
        - list_workspace_members
        - get_shared_tokens
        - get_workspace_usage_limits_info
        - list_tag_keys
        - get_tag_key
        - list_tag_values
        - get_tag_value
        - list_tags
        - list_tags_for_resource
        - list_taggings
        - get_shared_examples_count
        - list_datasets
        - list_dataset_versions
        - list_examples
        - get_example
        - get_experiment_view_overrides
        - get_experiment_view_override
        - get_dataset_comparison_view
        - stream_dataset_comparison_view
        - stream_feedback_delta
        - read_comparative_experiments
        - stream_grouped_experiments
        - read_tracer_session
        - get_run_url
        - query_run
        - query_runs
        - batch_query_runs
        - query_trace
        - query_traces
        - query_trace_messages
        - batch_query_trace_messages
        - query_thread_messages
        - query_single_thread_stats
        - query_thread_stats
        - query_thread_traces
        - query_threads
        - list_github_thread_outcomes
        - query_github_thread_outcomes
        - list_pairwise_queues
        - get_pairwise_queue
        - list_pairwise_entries
        - read_run
        - read_runs
        - read_example
        - read_examples
        - read_feedback
        - read_feedbacks
        - create_license_share_link
        - create_provisioned_saas_org
        - mint_self_hosted_license
        - invite_provisioned_org_member
        - create_self_hosted_customer
        - update_self_hosted_customer
        - update_self_hosted_license
        - get_self_hosted_customer
        - get_provisioned_saas_org
        - update_provisioned_saas_org
        - get_entitlements
        - update_entitlements
        - delete_entitlements
        - create_oauth_client
        - update_oauth_client
        - delete_oauth_client
        - rotate_oauth_client_secret
        - revoke_oauth_grant
        - create_custom_app
        - list_custom_apps
        - update_custom_app
        - delete_custom_app
        - bulk_delete_custom_apps
        - update_custom_app_share
        - update_custom_app_claim
        - download_custom_app_source
        - create_custom_app_editing_credential
        - create_custom_app_editing_sandbox
        - delete_custom_app_editing_sandbox
        - create_taskset
        - update_taskset
        - delete_taskset
        - create_taskset_version
        - download_taskset_bundle
        - create_taskset_task
        - create_taskset_task_version
        - delete_taskset_task
        - get_taskset_task_file_content
        - create_taskset_world
        - create_taskset_world_version
        - get_taskset_world_file_content
        - create_taskset_run
        - cancel_taskset_run
        - upload_taskset_run_artifacts
        - download_taskset_run_artifacts
        - create_taskset_build_reply
        - cancel_taskset_build
        - resolve_taskset_build_flag
        - resolve_taskset_build_blocker
        - create_simulation
        - update_simulation
        - delete_simulation
        - get_simulation_file_content
        - download_simulation_bundle
        - upload_simulation_world
        - upload_simulation_agent_service_graph
        - upload_simulation_task
        - delete_simulation_task
        - create_simulation_version
        - create_simulation_build_reply
        - cancel_simulation_build
        - resume_simulation_build
        - publish_simulation_version
        - create_simulation_run
        - upload_simulation_run_world
        - upload_simulation_run_agent_service_graph
        - upload_simulation_run_task
        - delete_simulation_run_task
        - start_simulation_run
        - cancel_simulation_run
        - download_simulation_run_bundle
        - upload_simulation_run_artifacts
        - download_simulation_run_artifacts
        - create_simulation_flag_or_blocker
        - resolve_simulation_flag_or_blocker
        - create_red_team_target
        - create_red_team_run
        - cancel_red_team_run
        - update_red_team_target
        - update_red_team_issue
        - test_red_team_connection
        - refresh_red_team_discovery
        - test_op_generic
      title: AuditLogOperation
      description: Operations that are logged in audit_logs database table.
      x-extensible-enum: true
    ListAuditLogsOCSFResponse:
      properties:
        next_cursor:
          anyOf:
            - type: string
            - type: 'null'
          title: Next Cursor
          description: >-
            Cursor for the next page, to send back as cursor. Null after the
            last page.
        cursor:
          anyOf:
            - type: string
            - type: 'null'
          title: Cursor
          description: >-
            Same value as next_cursor. The SDK pagers read this field, which
            lets them also page servers that return only cursor, so it stays.
        items:
          items:
            $ref: '#/components/schemas/OCSFApiActivity'
          type: array
          title: Items
      type: object
      required:
        - next_cursor
        - cursor
        - items
      title: ListAuditLogsOCSFResponse
      description: Response model for listing audit logs in OCSF format with pagination.
    HTTPValidationError:
      properties:
        detail:
          items:
            type: string
          type: array
          title: Detail
      type: object
      title: HTTPValidationError
    OCSFApiActivity:
      properties:
        class_uid:
          $ref: '#/components/schemas/OCSFClassUid'
        class_name:
          $ref: '#/components/schemas/OCSFClassName'
        category_uid:
          $ref: '#/components/schemas/OCSFCategoryUid'
        category_name:
          $ref: '#/components/schemas/OCSFCategoryName'
        severity_id:
          $ref: '#/components/schemas/OCSFSeverityId'
        type_uid:
          $ref: '#/components/schemas/OCSFTypeUid'
        activity_id:
          $ref: '#/components/schemas/OCSFActivityId'
        activity_name:
          type: string
          title: Activity Name
        status_id:
          $ref: '#/components/schemas/OCSFStatusId'
        status:
          type: string
          title: Status
        time:
          type: integer
          title: Time
        metadata:
          $ref: '#/components/schemas/OCSFMetadata'
        api:
          $ref: '#/components/schemas/OCSFApi'
        http_request:
          $ref: '#/components/schemas/OCSFHttpRequest'
        http_response:
          $ref: '#/components/schemas/OCSFHttpResponse'
        actor:
          $ref: '#/components/schemas/OCSFActor'
        src_endpoint:
          $ref: '#/components/schemas/OCSFEndpoint'
        resources:
          items:
            $ref: '#/components/schemas/OCSFResourceDetails'
          type: array
          title: Resources
        unmapped:
          $ref: '#/components/schemas/OCSFUnmapped'
      type: object
      required:
        - class_uid
        - class_name
        - category_uid
        - category_name
        - severity_id
        - type_uid
        - activity_id
        - activity_name
        - status_id
        - status
        - time
        - metadata
        - api
        - http_request
        - http_response
        - actor
        - src_endpoint
        - resources
        - unmapped
      title: OCSFApiActivity
      description: >-
        OCSF API Activity event (Class UID: 6003).

        This represents an API call event in the OCSF format.

        Reference: https://schema.ocsf.io/1.7.0/classes/api_activity

        Remember to try to validate the OCSF event against the official OCSF
        schema validator API:
        https://schema.ocsf.io/doc/index.html#/Tools/SchemaWeb.SchemaController.validate

        Or with `test_ocsf_validates_against_schema()` in
        test_audit_logs_models.py.
    OCSFClassUid:
      type: integer
      enum:
        - 6003
      title: OCSFClassUid
      description: OCSF class UIDs.
    OCSFClassName:
      type: string
      enum:
        - API Activity
      title: OCSFClassName
      description: OCSF class names.
    OCSFCategoryUid:
      type: integer
      enum:
        - 6
      title: OCSFCategoryUid
      description: OCSF category UIDs.
    OCSFCategoryName:
      type: string
      enum:
        - Application Activity
      title: OCSFCategoryName
      description: OCSF category names.
    OCSFSeverityId:
      type: integer
      enum:
        - 99
      title: OCSFSeverityId
      description: Severity levels for OCSF events.
    OCSFTypeUid:
      type: integer
      enum:
        - 600300
        - 600301
        - 600302
        - 600303
        - 600304
        - 600399
      title: OCSFTypeUid
      description: OCSF type UIDs for API Activity (class_uid * 100 + activity_id).
    OCSFActivityId:
      type: integer
      enum:
        - 0
        - 1
        - 2
        - 3
        - 4
        - 99
      title: OCSFActivityId
      description: Activity types for API Activity class.
    OCSFStatusId:
      type: integer
      enum:
        - 0
        - 1
        - 2
        - 99
      title: OCSFStatusId
      description: Status values for OCSF events.
    OCSFMetadata:
      properties:
        uid:
          type: string
          format: uuid
          title: Uid
        product:
          $ref: '#/components/schemas/OCSFProduct'
      type: object
      required:
        - uid
        - product
      title: OCSFMetadata
      description: OCSF event metadata.
    OCSFApi:
      properties:
        operation:
          $ref: '#/components/schemas/AuditLogOperation'
      type: object
      required:
        - operation
      title: OCSFApi
      description: OCSF API details object.
    OCSFHttpRequest:
      properties:
        http_method:
          type: string
          title: Http Method
        url:
          $ref: '#/components/schemas/OCSFUrl'
      type: object
      required:
        - http_method
        - url
      title: OCSFHttpRequest
      description: OCSF HTTP request object.
    OCSFHttpResponse:
      properties:
        code:
          anyOf:
            - type: integer
            - type: 'null'
          title: Code
      type: object
      required:
        - code
      title: OCSFHttpResponse
      description: OCSF HTTP response object.
    OCSFActor:
      properties:
        user:
          $ref: '#/components/schemas/OCSFUser'
      type: object
      required:
        - user
      title: OCSFActor
      description: OCSF actor object.
    OCSFEndpoint:
      properties:
        ip:
          anyOf:
            - type: string
            - type: 'null'
          title: Ip
        port:
          anyOf:
            - type: integer
            - type: 'null'
          title: Port
        intermediate_ips:
          anyOf:
            - items:
                type: string
              type: array
            - type: 'null'
          title: Intermediate Ips
      type: object
      required:
        - ip
        - port
        - intermediate_ips
      title: OCSFEndpoint
      description: OCSF network endpoint object.
    OCSFResourceDetails:
      properties:
        uid:
          type: string
          format: uuid
          title: Uid
      type: object
      required:
        - uid
      title: OCSFResourceDetails
      description: OCSF resource details object.
    OCSFUnmapped:
      properties:
        original_audit_log:
          $ref: '#/components/schemas/AuditLogMessage'
      type: object
      required:
        - original_audit_log
      title: OCSFUnmapped
      description: |-
        OCSF unmapped attribute for source-specific data.

        Reference: https://schema.ocsf.io/1.7.0/classes/base_event
    OCSFProduct:
      properties:
        name:
          type: string
          title: Name
        vendor_name:
          type: string
          title: Vendor Name
      type: object
      required:
        - name
        - vendor_name
      title: OCSFProduct
      description: OCSF product object.
    OCSFUrl:
      properties:
        path:
          type: string
          title: Path
      type: object
      required:
        - path
      title: OCSFUrl
      description: OCSF URL object.
    OCSFUser:
      properties:
        uid:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Uid
        credential_uid:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Credential Uid
      type: object
      required:
        - uid
        - credential_uid
      title: OCSFUser
      description: OCSF user object within actor.
    AuditLogMessage:
      properties:
        id:
          type: string
          format: uuid
          title: Id
        operation_name:
          type: string
          title: Operation Name
        operation_succeeded:
          anyOf:
            - type: boolean
            - type: 'null'
          title: Operation Succeeded
        request_time:
          type: string
          format: date-time
          title: Request Time
        api_key_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Api Key Id
        user_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: User Id
        ls_user_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Ls User Id
        organization_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Organization Id
        workspace_id:
          anyOf:
            - type: string
              format: uuid
            - type: 'null'
          title: Workspace Id
        enrichments:
          anyOf:
            - $ref: '#/components/schemas/AuditLogEnrichments'
            - type: 'null'
      type: object
      required:
        - id
        - operation_name
        - operation_succeeded
        - request_time
        - api_key_id
        - user_id
        - ls_user_id
        - organization_id
        - workspace_id
        - enrichments
      title: AuditLogMessage
      description: |-
        Represents an audit log message.

        Indexed columns are individual DB columns. All other fields
        (request_method, request_path, client_host, etc.) live in the
        enrichments JSONB column.
    AuditLogEnrichments:
      properties:
        request_method:
          type: string
          title: Request Method
        request_path:
          type: string
          title: Request Path
        client_host:
          anyOf:
            - type: string
            - type: 'null'
          title: Client Host
        client_port:
          anyOf:
            - type: integer
            - type: 'null'
          title: Client Port
        x_forwarded_for:
          anyOf:
            - type: string
            - type: 'null'
          title: X Forwarded For
        response_status_code:
          anyOf:
            - type: integer
            - type: 'null'
          title: Response Status Code
        resource_ids:
          anyOf:
            - items:
                type: string
              type: array
            - type: 'null'
          title: Resource Ids
        workspace_ids:
          anyOf:
            - items:
                type: string
              type: array
            - type: 'null'
          title: Workspace Ids
          description: Workspaces the organization had when its deletion was requested.
        resource_owner_ls_user_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Resource Owner Ls User Id
          description: >-
            LangSmith user ID of the member the resource belonged to, set when
            that is not the actor.
        delegated_from_sandbox_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Delegated From Sandbox Id
          description: >-
            Sandbox that made the call under an access-delegation grant, set
            when the actor fields name its delegator rather than a user acting
            directly.
        delegated_from_function_id:
          anyOf:
            - type: string
            - type: 'null'
          title: Delegated From Function Id
          description: >-
            Function whose access-delegation grant the call was made under, set
            when the delegating sandbox was one of its instances.
        federated_workload:
          anyOf:
            - $ref: '#/components/schemas/AuditLogFederatedWorkload'
            - type: 'null'
          description: >-
            Workload that made the call with a token exchanged under a
            federation rule, with no user or API key.
        duration_milliseconds:
          anyOf:
            - type: integer
            - type: 'null'
          title: Duration Milliseconds
          description: Time the server took to handle the request, in milliseconds.
        user_agent:
          anyOf:
            - type: string
            - type: 'null'
          title: User Agent
          description: User-Agent header of the request, truncated to 256 bytes.
        tool_name:
          anyOf:
            - type: string
            - type: 'null'
          title: Tool Name
          description: Tool the request invoked, as named by the caller.
        caller:
          anyOf:
            - type: string
            - type: 'null'
          title: Caller
          description: LangSmith product that made the request, as reported by the caller.
        is_tool_error:
          type: boolean
          title: Is Tool Error
          description: >-
            True when the invoked tool reported a failure inside a successful
            response.
        simulation:
          anyOf:
            - type: string
              enum:
                - run
                - check
            - type: 'null'
          title: Simulation
          description: >-
            Set when the call came from the Tool Gateway simulator. `run` called
            the tool as usual. `check` ran the gateway's checks and stopped
            before calling the server, so no tool ran even when the operation
            succeeded.
        gateway:
          anyOf:
            - $ref: '#/components/schemas/AuditLogGateway'
            - type: 'null'
          description: Managed Tools gateway the request went through.
        upstream:
          anyOf:
            - $ref: '#/components/schemas/AuditLogUpstream'
            - type: 'null'
          description: Server and tool a Managed Tools gateway routed the call to.
        server:
          anyOf:
            - $ref: '#/components/schemas/AuditLogServer'
            - type: 'null'
          description: Managed Tools MCP server the request reached.
        workload_token_exchange:
          anyOf:
            - $ref: '#/components/schemas/AuditLogWorkloadTokenExchange'
            - type: 'null'
          description: >-
            A workload's token exchange under a federation rule. A refused one
            is written to the rule's organization alone.
        agent_access_token:
          anyOf:
            - $ref: '#/components/schemas/AuditLogAgentAccessToken'
            - type: 'null'
          description: >-
            Agent access token the request minted. The entry is written to the
            org of the agent the token names.
        federated_agent_access_token:
          anyOf:
            - $ref: '#/components/schemas/AuditLogFederatedAgentAccessToken'
            - type: 'null'
          description: Token minted for a federated agent environment.
        sandbox_cluster:
          anyOf:
            - $ref: '#/components/schemas/AuditLogSandboxCluster'
            - type: 'null'
          description: >-
            Sandbox cluster an instance-admin registration, rotation or rotation
            finish call wrote. Never the cluster's secret.
        agent_check:
          anyOf:
            - $ref: '#/components/schemas/AuditLogAgentCheck'
            - type: 'null'
          description: >-
            Agent the request was refused for because it is disabled, or whose
            access token named another agent than the API key.
        sso_provisioning:
          anyOf:
            - $ref: '#/components/schemas/AuditLogSSOProvisioning'
            - type: 'null'
          description: >-
            Memberships SSO just-in-time provisioning created at the user's
            sign-in. The user is the actor.
      type: object
      title: AuditLogEnrichments
      description: Non-indexed request metadata stored in the enrichments JSONB column.
    AuditLogFederatedWorkload:
      properties:
        federation_rule_id:
          type: string
          title: Federation Rule Id
          description: Workload identity federation rule it acted under.
        service_account_id:
          type: string
          title: Service Account Id
          description: Service account the rule lets it act as.
      type: object
      required:
        - federation_rule_id
        - service_account_id
      title: AuditLogFederatedWorkload
      description: Workload that acted as a service account under a federation rule.
    AuditLogGateway:
      properties:
        id:
          type: string
          title: Id
        name:
          type: string
          title: Name
      type: object
      required:
        - id
        - name
      title: AuditLogGateway
      description: Managed Tools gateway a request went through.
    AuditLogUpstream:
      properties:
        server_id:
          type: string
          title: Server Id
        builtin_server_key:
          type: string
          title: Builtin Server Key
        tool_name:
          type: string
          title: Tool Name
      type: object
      required:
        - tool_name
      title: AuditLogUpstream
      description: Server and tool a Managed Tools gateway routed a call to.
    AuditLogServer:
      properties:
        id:
          type: string
          title: Id
        key:
          type: string
          title: Key
        name:
          type: string
          title: Name
        host:
          type: string
          title: Host
      type: object
      required:
        - name
      title: AuditLogServer
      description: Managed Tools MCP server a request reached.
    AuditLogWorkloadTokenExchange:
      properties:
        federation_rule_id:
          type: string
          title: Federation Rule Id
        service_account_id:
          type: string
          title: Service Account Id
        issuer:
          type: string
          title: Issuer
          description: The rule's issuer.
        subject:
          type: string
          title: Subject
          description: The workload token's subject, once its signature checked out.
        refusal_reason:
          type: string
          title: Refusal Reason
        jti:
          type: string
          title: Jti
          description: ID of the access token issued.
        exp:
          type: string
          format: date-time
          title: Exp
      type: object
      required:
        - federation_rule_id
        - service_account_id
        - issuer
      title: AuditLogWorkloadTokenExchange
      description: A workload's swap under a federation rule. Never either token.
    AuditLogAgentAccessToken:
      properties:
        sub:
          type: string
          title: Sub
        ls_agent_id:
          type: string
          title: Ls Agent Id
        ls_agent_uuid:
          type: string
          title: Ls Agent Uuid
        ls_env:
          type: string
          title: Ls Env
        ls_proof:
          type: string
          title: Ls Proof
        ls_user_id:
          type: string
          title: Ls User Id
          description: User the agent acts for, not the actor of the mint.
        aud:
          type: string
          title: Aud
        jti:
          type: string
          title: Jti
        exp:
          type: string
          format: date-time
          title: Exp
        ls_deployment_id:
          type: string
          title: Ls Deployment Id
        ls_trigger:
          $ref: '#/components/schemas/AuditLogAgentAccessTokenTrigger'
      type: object
      required:
        - sub
        - ls_agent_id
        - ls_agent_uuid
        - ls_env
        - ls_proof
        - aud
        - jti
        - exp
        - ls_deployment_id
      title: AuditLogAgentAccessToken
      description: Claims of a minted agent access token. Never the token itself.
    AuditLogFederatedAgentAccessToken:
      properties:
        sub:
          type: string
          title: Sub
        ls_agent_id:
          type: string
          title: Ls Agent Id
        ls_agent_uuid:
          type: string
          title: Ls Agent Uuid
        ls_env:
          type: string
          title: Ls Env
        ls_proof:
          type: string
          title: Ls Proof
        ls_user_id:
          type: string
          title: Ls User Id
          description: User the agent acts for, not the actor of the mint.
        aud:
          type: string
          title: Aud
        jti:
          type: string
          title: Jti
        exp:
          type: string
          format: date-time
          title: Exp
        ls_agent_environment_id:
          type: string
          title: Ls Agent Environment Id
      type: object
      required:
        - sub
        - ls_agent_id
        - ls_agent_uuid
        - ls_env
        - ls_proof
        - aud
        - jti
        - exp
        - ls_agent_environment_id
      title: AuditLogFederatedAgentAccessToken
      description: Claims of a token minted for a federated agent without a deployment.
    AuditLogSandboxCluster:
      properties:
        name:
          type: string
          title: Name
        ingress_url:
          type: string
          title: Ingress Url
        volume_uuid:
          type: string
          title: Volume Uuid
        is_quiet_window_skip_requested:
          type: boolean
          title: Is Quiet Window Skip Requested
          description: >-
            Set on a rotation finish sent with skip_quiet_window: true, which
            drops the previous secret even while hosts still sign with it. Also
            set when the call was refused.
      type: object
      required:
        - name
        - ingress_url
      title: AuditLogSandboxCluster
      description: >-
        Sandbox cluster an instance-admin registration, rotation or rotation
        finish wrote.
    AuditLogAgentCheck:
      properties:
        outcome:
          type: string
          title: Outcome
          description: >-
            agent_disabled: a workspace admin disabled the agent.
            agent_mismatch: the request's agent access token names another agent
            than its API key. agent_found: the request ran as the agent its
            agent service account belongs to.
        found_by:
          type: string
          title: Found By
          description: >-
            How the request named the agent: key (an API key bound to the
            agent), agent_service_account (a federated login as the agent's
            service account), access_token, or fleet_agent. For a refused token
            request, how the agent proved itself, as in ls_proof.
        ls_agent_id:
          type: string
          title: Ls Agent Id
        ls_agent_uuid:
          type: string
          title: Ls Agent Uuid
        ls_environment_id:
          type: string
          title: Ls Environment Id
        ls_env:
          type: string
          title: Ls Env
        ls_service_account_id:
          type: string
          title: Ls Service Account Id
        ls_federation_rule_id:
          type: string
          title: Ls Federation Rule Id
        ls_user_id:
          type: string
          title: Ls User Id
      type: object
      required:
        - outcome
      title: AuditLogAgentCheck
      description: >-
        Agent a request was refused or flagged for, or ran as, and how the
        request named it.
    AuditLogSSOProvisioning:
      properties:
        method:
          type: string
          enum:
            - saml
            - oidc
            - self_hosted_oidc
          title: Method
          description: >-
            How the user signed in: SAML SSO, an organization's OIDC SSO, or a
            self-hosted instance's OIDC SSO.
        organization_role_id:
          type: string
          title: Organization Role Id
          description: >-
            Role of the created organization membership, set when the user was
            not already a member.
        workspace_role_id:
          type: string
          title: Workspace Role Id
          description: Role of the created workspace memberships.
        workspace_ids:
          items:
            type: string
          type: array
          title: Workspace Ids
          description: Workspaces the user was added to.
      type: object
      required:
        - method
      title: AuditLogSSOProvisioning
      description: Memberships SSO just-in-time provisioning created at the user's sign-in.
    AuditLogAgentAccessTokenTrigger:
      properties:
        kind:
          type: string
          title: Kind
        id:
          type: string
          title: Id
      type: object
      required:
        - kind
        - id
      title: AuditLogAgentAccessTokenTrigger
      description: Cron that started the agent's run.
  securitySchemes:
    API Key:
      type: apiKey
      in: header
      name: X-API-Key
    Organization ID:
      type: apiKey
      in: header
      name: X-Organization-Id
    Bearer Auth:
      type: http
      description: >-
        Bearer tokens are used to authenticate from the UI. Must also specify
        x-tenant-id or x-organization-id (for org scoped apis).
      scheme: bearer

````

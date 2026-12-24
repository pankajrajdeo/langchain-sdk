---
title: "Update data plane settings"
description: "Update specific settings for a data plane owned by the caller's organization."
source: "https://docs.langchain.com/langsmith/smith-api/data_planes/update-data-plane-settings"
category: "docs"
tags: [docs, langsmith, smith-api, data_planes, update-data-plane-settings]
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

# Update data plane settings

> Update specific settings for a data plane owned by the caller's organization.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json patch /orgs/current/data-planes/{id}**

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
  /orgs/current/data-planes/{id}:
    patch:
      tags:
        - data_planes
      summary: Update data plane settings
      description: >-
        Update specific settings for a data plane owned by the caller's
        organization.
      parameters:
        - description: Data plane ID
          name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/data_planes.UpdateDataPlaneRequest'
      responses:
        '200':
          description: Updated data plane
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.PublicDataPlane'
        '400':
          description: Invalid request
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '403':
          description: BYOC not enabled or insufficient permissions
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
        '409':
          description: Data plane is not ready or its status does not allow updates
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/shared.ProblemDetails'
      security:
        - API Key: []
        - Organization ID: []
        - Bearer Auth: []
components:
  schemas:
    data_planes.UpdateDataPlaneRequest:
      type: object
      properties:
        firewall:
          description: >-
            Firewall changes the outbound firewall. AWS only; fails when the
            firewall is disabled. Omitted fields keep their value.
          allOf:
            - $ref: '#/components/schemas/data_planes.UpdateDataPlaneFirewallSettings'
        fleet_oidc:
          description: >-
            FleetOIDC changes the Fleet OIDC authentication settings. Not
            supported for GCP data planes. Omitted fields keep their value.
          allOf:
            - $ref: >-
                #/components/schemas/data_planes.UpdateDataPlaneFleetOIDCSettings
        ingress:
          description: |-
            Ingress is supported for AWS and GCP data planes.
            Ingress replaces the current allowed source CIDR list.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneIngressSettings'
        maintenance_window:
          description: >-
            MaintenanceWindow is a weekly UTC window such as
            sun:02:00-sun:04:00, starting on the hour. It lasts 2 hours on AWS
            and GCP, or 4 hours on Azure.
          type: string
        sandbox_hosts:
          description: >-
            SandboxHosts changes the sandbox host pool size. AWS only; fails
            when sandboxes are off. Omitted fields keep their value.
          allOf:
            - $ref: >-
                #/components/schemas/data_planes.UpdateDataPlaneSandboxHostSettings
        ttl:
          description: >-
            TTL changes blob retention. Not supported for GCP data planes.
            Omitted fields keep their value.
          allOf:
            - $ref: '#/components/schemas/data_planes.UpdateDataPlaneTTLSettings'
    data_planes.PublicDataPlane:
      type: object
      properties:
        api_url:
          type: string
        created_at:
          type: string
        custom_domain:
          $ref: '#/components/schemas/data_planes.DataPlaneCustomDomain'
        firewall:
          $ref: '#/components/schemas/data_planes.DataPlaneFirewallSettings'
        fleet_oidc:
          $ref: '#/components/schemas/data_planes.DataPlaneFleetOIDCSettings'
        id:
          type: string
        image_registry:
          description: >-
            ImageRegistry is the customer's repository a GCP data plane pulls
            LangSmith's images from. Omitted when it pulls them from LangSmith's
            registry.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneImageRegistry'
        ingress:
          $ref: '#/components/schemas/data_planes.DataPlaneIngressSettings'
        maintenance_window:
          type: string
        name:
          type: string
        provisioning_settings:
          $ref: '#/components/schemas/data_planes.DataPlaneProvisioningSettings'
        region:
          type: string
        sandbox_hosts:
          description: >-
            SandboxHosts sizes the pool of hosts that run sandboxes. AWS only;
            omitted when sandboxes are off.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneSandboxHostSettings'
        status:
          $ref: '#/components/schemas/data_planes.Status'
        status_updated_at:
          type: string
        ttl:
          $ref: '#/components/schemas/data_planes.DataPlaneTTLSettings'
        workspaces:
          type: array
          items:
            $ref: '#/components/schemas/data_planes.PublicDataPlaneWorkspace'
    shared.ProblemDetails:
      description: RFC 7807 problem details returned on V2 API errors.
      type: object
      properties:
        detail:
          type: string
        details:
          description: >-
            Details is a LangSmith extension carrying structured fields for
            ErrorClass.
          allOf:
            - $ref: '#/components/schemas/shared.ParseErrorDetails'
        error_class:
          description: |-
            ErrorClass is a LangSmith extension sub-categorizing a status code.
            Additional values require expanding this enum and adding a oneOf
            discriminator on Details to keep the class↔details contract typed.
          type: string
          enum:
            - PARSE_FAILURE
        instance:
          type: string
        remedy:
          description: Remedy is a LangSmith extension for user-recoverable errors.
          type: string
        status:
          type: integer
        title:
          type: string
        type:
          type: string
    data_planes.UpdateDataPlaneFirewallSettings:
      type: object
      properties:
        allow_http:
          description: >-
            AllowHTTP allows outbound plain HTTP in addition to HTTPS. Keeps its
            value when omitted.
          type: boolean
        allowed_cidrs:
          description: >-
            AllowedCidrs replaces the map of IPv4 CIDRs that workloads may reach
            to their allowed TCP ports: up to 500 CIDRs, each with 1 to 20
            unique ports. Keeps its value when omitted.
          type: object
          additionalProperties:
            items:
              type: integer
            type: array
        allowed_domains:
          description: >-
            AllowedDomains replaces the domains that workloads may reach: up to
            500 unique lowercase domains, including .aws.langchain-byoc.com. A
            leading dot also matches subdomains. Keeps its value when omitted.
          type: array
          items:
            type: string
    data_planes.UpdateDataPlaneFleetOIDCSettings:
      type: object
      properties:
        audience:
          description: >-
            Audience is the audience that tokens must carry. Keeps its value
            when omitted.
          type: string
        email_claim:
          description: >-
            EmailClaim is the token claim that holds the user email. Keeps its
            value when omitted.
          type: string
        groups_claim:
          description: >-
            GroupsClaim is the token claim that holds the user groups. Keeps its
            value when omitted.
          type: string
        is_enabled:
          description: >-
            Enabled turns Fleet OIDC on or off. Enabling requires issuer_url and
            audience, already set or sent here. Keeps its value when omitted.
          type: boolean
        issuer_url:
          description: >-
            IssuerURL is the provider's HTTPS issuer URL, without credentials,
            query or fragment. Keeps its value when omitted.
          type: string
        provider:
          description: >-
            Provider is a label for the identity provider. Keeps its value when
            omitted.
          type: string
        subject_claim:
          description: >-
            SubjectClaim is the token claim that identifies the user. Keeps its
            value when omitted.
          type: string
        tenant_claim:
          description: >-
            TenantClaim is the claim that selects a workspace through
            tenant_mappings. Required when enabled with mappings. Keeps its
            value when omitted.
          type: string
        tenant_mappings:
          description: >-
            TenantMappings maps tenant claim values to workspace UUIDs, at most
            500. Replaces the whole map; an empty object clears it. Keeps its
            value when omitted.
          type: object
          additionalProperties:
            type: string
    data_planes.DataPlaneIngressSettings:
      type: object
      properties:
        allowed_source_cidrs:
          description: >-
            IPv4 CIDR blocks allowed to reach the data plane load balancer on
            port 443. Empty allows all sources. On AWS, a private load balancer
            also always allows the data plane VPC CIDR. On GCP, the load
            balancer also always allows the cluster's node and pod CIDRs.
          type: array
          maxItems: 50
          items:
            type: string
    data_planes.UpdateDataPlaneSandboxHostSettings:
      type: object
      properties:
        headroom_hosts:
          description: >-
            HeadroomHosts is how many empty hosts are kept ready above current
            need, from 0 to max_hosts. Keeps its value when omitted.
          type: integer
          minimum: 0
        max_hosts:
          description: >-
            MaxHosts is the most sandbox hosts the pool scales up to, at least
            min_hosts and at most max_hosts_limit. Keeps its value when omitted.
          type: integer
          minimum: 1
        min_hosts:
          description: >-
            MinHosts is the fewest sandbox hosts kept running, at least 1 and at
            most max_hosts. Keeps its value when omitted.
          type: integer
          minimum: 1
    data_planes.UpdateDataPlaneTTLSettings:
      type: object
      properties:
        enabled:
          description: >-
            Enabled turns blob retention on or off. Keeps its value when
            omitted.
          type: boolean
        long_days:
          description: >-
            LongDays is the long blob retention period in days. Must be greater
            than zero. Keeps its value when omitted.
          type: integer
        short_days:
          description: >-
            ShortDays is the short retention in days, greater than zero and at
            most long_days (the stored value when long_days is omitted). Keeps
            its value when omitted.
          type: integer
    data_planes.DataPlaneCustomDomain:
      type: object
      properties:
        certificate_secret_id:
          description: |-
            CertificateSecretID is the Secret Manager secret with the customer's
            certificate.
          type: string
        dns_records:
          description: >-
            DNSRecords are the records to add in the hostname's DNS zone. Each
            appears

            once its value is known, so the list fills in during provisioning.

            Omitted when the data plane's live state cannot be read.
          type: array
          items:
            $ref: '#/components/schemas/data_planes.DataPlaneDNSRecord'
        hostname:
          description: Hostname is the customer hostname, such as langsmith.example.com.
          type: string
    data_planes.DataPlaneFirewallSettings:
      type: object
      required:
        - allow_http
        - allowed_cidrs
        - allowed_domains
      properties:
        allow_http:
          description: >-
            AllowHTTP is whether outbound plain HTTP is allowed in addition to
            HTTPS.
          type: boolean
        allowed_cidrs:
          description: >-
            AllowedCidrs maps each IPv4 CIDR that workloads may reach to the TCP
            ports allowed on it.
          type: object
          additionalProperties:
            items:
              type: integer
            type: array
        allowed_domains:
          description: AllowedDomains are the domains that workloads may reach.
          type: array
          items:
            type: string
    data_planes.DataPlaneFleetOIDCSettings:
      type: object
      required:
        - audience
        - email_claim
        - groups_claim
        - is_enabled
        - issuer_url
        - provider
        - subject_claim
        - tenant_claim
        - tenant_mappings
      properties:
        audience:
          description: >-
            Audience is the audience that tokens must carry. Required when
            enabled.
          type: string
        email_claim:
          description: >-
            EmailClaim is the token claim that holds the user email. Defaults to
            email.
          type: string
        groups_claim:
          description: >-
            GroupsClaim is the token claim that holds the user groups. Defaults
            to groups.
          type: string
        is_enabled:
          description: Enabled is whether Fleet accepts tokens from the OIDC provider.
          type: boolean
        issuer_url:
          description: >-
            IssuerURL is the provider's HTTPS issuer URL, without credentials,
            query or fragment. Required when enabled.
          type: string
        provider:
          description: >-
            Provider is a label for the identity provider. Defaults to
            custom-oidc.
          type: string
        subject_claim:
          description: >-
            SubjectClaim is the token claim that identifies the user. Defaults
            to sub.
          type: string
        tenant_claim:
          description: >-
            TenantClaim is the claim that selects a workspace through
            tenant_mappings. Required when enabled with mappings.
          type: string
        tenant_mappings:
          description: >-
            TenantMappings maps tenant claim values to workspace UUIDs. At most
            500 mappings.
          type: object
          additionalProperties:
            type: string
    data_planes.DataPlaneImageRegistry:
      type: object
      required:
        - location
        - repository_id
      properties:
        location:
          description: Location is the repository's location, such as us-central1.
          type: string
        repository_id:
          description: >-
            RepositoryID is the repository's ID: 1 to 63 lowercase letters,
            digits or hyphens, starting with a letter and ending with a letter
            or digit.
          type: string
    data_planes.DataPlaneProvisioningSettings:
      type: object
      properties:
        additional_tags:
          description: >-
            AdditionalTags are the customer tags on the cloud resources. GCP
            data

            planes have none.
          type: object
          additionalProperties:
            type: string
        azure_entra_tenant_id:
          description: EntraTenantID is the Microsoft Entra tenant of the resource group.
          type: string
        byoiam:
          description: BYOIAM reports customer-managed IAM on AWS and Azure data planes.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneBYOIAMSettings'
        byovpc:
          description: BYOVPC is the existing customer VPC that the data plane uses.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneBYOVPCSettings'
        cloud:
          description: 'Cloud is the cloud provider of the data plane: AWS, AZURE or GCP.'
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneCloud'
        gcp_project_id:
          description: ProjectID is the customer project that hosts the data plane.
          type: string
        is_eks_api_privatelink_disabled:
          description: >-
            IsEKSAPIPrivateLinkDisabled is true when the EKS API is public,
            limited to LangSmith control-plane egress IPs, instead of
            PrivateLink.
          type: boolean
        is_gcp_byoiam_enabled:
          description: >-
            IsGCPBYOIAMEnabled is true when the customer created the data plane

            service accounts. It has its own name because AWS has the byoiam
            object.
          type: boolean
        is_public_load_balancer:
          description: >-
            IsPublicLoadBalancer is true when the data plane load balancer is
            internet-facing.
          type: boolean
        is_sandboxes_enabled:
          description: IsSandboxesEnabled is whether sandboxes are turned on.
          type: boolean
        load_balancer_type:
          description: >-
            LoadBalancerType is the load balancer in front of the data plane
            ingress.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneLoadBalancerType'
        provisioner_service_account:
          description: |-
            ProvisionerServiceAccount is the customer service account that the
            control plane impersonates.
          type: string
        resource_group_id:
          description: >-
            ResourceGroupID is /subscriptions/<subscription
            ID>/resourceGroups/<name>, the group of the data plane.
          type: string
        role_arn:
          description: >-
            RoleARN is the customer IAM role that LangSmith assumes to manage
            the data plane.
          type: string
        trace_storage:
          description: >-
            TraceStorage is the run and trace store. It is SMITHDB when SmithDB
            is

            enabled and serves queries, and CLICKHOUSE otherwise, including for
            data

            planes created before this setting existed.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneTraceStorage'
        vpc_cidr:
          description: >-
            VPCCIDR is the effective AWS VPC, Azure VNet, or GCP VPC network
            CIDR, including for customer-managed VPCs.
          type: string
    data_planes.DataPlaneSandboxHostSettings:
      type: object
      required:
        - headroom_hosts
        - max_hosts
        - max_hosts_limit
        - min_hosts
      properties:
        headroom_hosts:
          description: >-
            HeadroomHosts is how many empty hosts are kept ready above current
            need.
          type: integer
        max_hosts:
          description: MaxHosts is the most sandbox hosts the pool scales up to.
          type: integer
        max_hosts_limit:
          description: >-
            MaxHostsLimit is the highest max_hosts this data plane accepts.
            Contact LangChain to raise it.
          type: integer
        min_hosts:
          description: >-
            MinHosts is the fewest sandbox hosts kept running, even when no
            sandboxes run. Raise it before a large burst so sandboxes start
            without waiting for new hosts.
          type: integer
    data_planes.Status:
      type: string
      enum:
        - requested
        - provisioning
        - provisioning_failed
        - active
        - updating
        - inactive
        - deprovisioning
        - deleted
        - revoked
      x-enum-varnames:
        - DataPlaneStatusRequested
        - DataPlaneStatusProvisioning
        - DataPlaneStatusProvisioningFailed
        - DataPlaneStatusActive
        - DataPlaneStatusUpdating
        - DataPlaneStatusInactive
        - DataPlaneStatusDeprovisioning
        - DataPlaneStatusDeleted
        - DataPlaneStatusRevoked
    data_planes.DataPlaneTTLSettings:
      type: object
      required:
        - enabled
        - long_days
        - short_days
      properties:
        enabled:
          description: Enabled is whether blob retention applies.
          type: boolean
        long_days:
          description: LongDays is the long blob retention period in days.
          type: integer
        short_days:
          description: ShortDays is the short blob retention period in days.
          type: integer
    data_planes.PublicDataPlaneWorkspace:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
    shared.ParseErrorDetails:
      description: Structured fields describing an adapter parse failure.
      type: object
      required:
        - adapter
        - item_type
      properties:
        adapter:
          type: string
        item_type:
          type: string
        run_id:
          type: string
    data_planes.DataPlaneDNSRecord:
      type: object
      properties:
        name:
          description: Name is the record's fully qualified name.
          type: string
        type:
          description: 'Type is the record type: A or CNAME.'
          type: string
          enum:
            - A
            - CNAME
        value:
          description: >-
            Value is the IP address of an A record, or the target of a CNAME
            record.
          type: string
    data_planes.DataPlaneBYOIAMSettings:
      type: object
      properties:
        is_enabled:
          description: True when the customer created the data plane IAM resources.
          type: boolean
    data_planes.DataPlaneBYOVPCSettings:
      type: object
      properties:
        private_app_subnet_ids:
          description: >-
            PrivateAppSubnetIDs are 2 or 3 unique private subnets for
            application workloads.
          type: array
          items:
            type: string
        private_db_subnet_ids:
          description: >-
            PrivateDBSubnetIDs are 2 or 3 unique private subnets for databases.
            They may repeat private_app_subnet_ids.
          type: array
          items:
            type: string
        public_subnet_ids:
          description: >-
            PublicSubnetIDs are up to 3 public subnets for an internet-facing
            load balancer, required when public_load_balancer is true. They
            cannot also be private subnets.
          type: array
          items:
            type: string
        vpc_id:
          description: >-
            VPCID is the ID of the existing VPC, for example
            vpc-0123456789abcdef0.
          type: string
    data_planes.DataPlaneCloud:
      type: string
      enum:
        - AWS
        - AZURE
        - GCP
      x-enum-varnames:
        - DataPlaneCloudAWS
        - DataPlaneCloudAzure
        - DataPlaneCloudGCP
    data_planes.DataPlaneLoadBalancerType:
      type: string
      enum:
        - NLB
        - ALB
      x-enum-varnames:
        - DataPlaneLoadBalancerTypeNLB
        - DataPlaneLoadBalancerTypeALB
    data_planes.DataPlaneTraceStorage:
      type: string
      enum:
        - CLICKHOUSE
        - SMITHDB
      x-enum-varnames:
        - DataPlaneTraceStorageClickHouse
        - DataPlaneTraceStorageSmithDB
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

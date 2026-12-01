---
title: "Create a new data plane"
description: "Creates a new data plane object. Persists the rendered data plane spec, and returns 202 with the data plane in status=requested. Requires BYOC enabled org and org admin. The cloud of the control..."
source: "https://docs.langchain.com/langsmith/smith-api/data_planes/create-a-new-data-plane"
category: "docs"
tags: [docs, langsmith, smith-api, data_planes, create-a-new-data-plane]
---

# Create a new data plane

> Creates a new data plane object. Persists the rendered data plane spec, and returns 202 with the data plane in status=requested. Requires BYOC enabled org and org admin.
The cloud of the control plane selects the AWS, the Azure, or the GCP request. For AWS, the control plane uses the organization's assigned external ID to assume the AWS role. Configure that ID in the role's trust policy before creating a data plane. For Azure, the control plane uses the Entra tenant and the resource group in the request. For GCP, the control plane impersonates the provisioner service account in the request. That service account must be in the request's project, and its description must be the organization's assigned external ID.

## OpenAPI

**/langsmith/langsmith-platform-openapi.json post /orgs/current/data-planes**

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
    key](https://docs.langchain.com/langsmith/create-account-api-key#create-an-api-key).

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
  /orgs/current/data-planes:
    post:
      tags:
        - data_planes
      summary: Create a new data plane
      description: >-
        Creates a new data plane object. Persists the rendered data plane spec,
        and returns 202 with the data plane in status=requested. Requires BYOC
        enabled org and org admin.

        The cloud of the control plane selects the AWS, the Azure, or the GCP
        request. For AWS, the control plane uses the organization's assigned
        external ID to assume the AWS role. Configure that ID in the role's
        trust policy before creating a data plane. For Azure, the control plane
        uses the Entra tenant and the resource group in the request. For GCP,
        the control plane impersonates the provisioner service account in the
        request. That service account must be in the request's project, and its
        description must be the organization's assigned external ID.
      parameters: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/data_planes.CreateDataPlaneRequest'
      responses:
        '202':
          description: Data plane requested
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.PublicDataPlane'
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.ErrorResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.ErrorResponse'
        '403':
          description: BYOC not enabled or insufficient permissions
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.ErrorResponse'
        '409':
          description: >-
            Name already exists or the organization's external ID needs
            configuration
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.CreateErrorResponse'
        '422':
          description: Customer AWS resource conflict or quota exceeded
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.CreateErrorResponse'
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/data_planes.ErrorResponse'
      security:
        - API Key: []
        - Organization ID: []
        - Bearer Auth: []
components:
  schemas:
    data_planes.CreateDataPlaneRequest:
      oneOf:
        - $ref: '#/components/schemas/data_planes.CreateDataPlaneRequestAws'
        - $ref: '#/components/schemas/data_planes.CreateDataPlaneRequestAzure'
        - $ref: '#/components/schemas/data_planes.CreateDataPlaneRequestGCP'
    data_planes.PublicDataPlane:
      type: object
      properties:
        api_url:
          type: string
        created_at:
          type: string
        firewall:
          $ref: '#/components/schemas/data_planes.DataPlaneFirewallSettings'
        fleet_oidc:
          $ref: '#/components/schemas/data_planes.DataPlaneFleetOIDCSettings'
        id:
          type: string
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
    data_planes.ErrorResponse:
      type: object
      properties:
        code:
          type: string
        error:
          type: string
        missing_permissions:
          type: array
          items:
            $ref: '#/components/schemas/data_planes.MissingPermission'
    data_planes.CreateErrorResponse:
      type: object
      required:
        - code
        - detail
        - status
        - title
        - type
      properties:
        code:
          type: string
        detail:
          type: string
        instance:
          type: string
        status:
          type: integer
        title:
          type: string
        type:
          type: string
    data_planes.CreateDataPlaneRequestAws:
      type: object
      required:
        - name
        - region
        - role_arn
      properties:
        additional_tags:
          type: array
          maxItems: 40
          items:
            $ref: '#/components/schemas/aws.ResourceTag'
        byoiam:
          $ref: '#/components/schemas/data_planes.CreateDataPlaneBYOIAMSettings'
        byovpc:
          $ref: '#/components/schemas/data_planes.DataPlaneBYOVPCSettings'
        customer_managed_keys:
          description: >-
            CustomerManagedKeys encrypts data plane storage with
            customer-managed KMS keys.
          allOf:
            - $ref: '#/components/schemas/data_planes.CreateDataPlaneCMKSettings'
        eks_api_privatelink_disabled:
          description: >-
            Use a public EKS API endpoint restricted to LangSmith control-plane
            egress IPs instead of creating a managed PrivateLink endpoint
            service. Defaults to false.
          type: boolean
        ingress:
          description: Ingress restricts inbound access to the data plane load balancer.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneIngressSettings'
        is_sandboxes_enabled:
          description: >-
            SandboxesEnabled turns on sandboxes when the data plane is created.
            Defaults to false.
          type: boolean
        load_balancer_type:
          description: >-
            LoadBalancerType selects the load balancer in front of the data
            plane ingress. Choose ALB to attach your own AWS WAF web ACL.
            Defaults to NLB.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneLoadBalancerType'
        name:
          type: string
        public_load_balancer:
          type: boolean
        region:
          type: string
        role_arn:
          type: string
        tier:
          description: >-
            Tier selects the initial size and availability of the data plane.
            DEV is smaller and not highly available. Defaults to PROD. The tier
            applies only at creation and is not returned when the data plane is
            read.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneTier'
        trace_storage:
          description: TraceStorage selects the run and trace store. Defaults to SMITHDB.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneTraceStorage'
        vpc_cidr:
          description: VPCCIDR is used only when LangSmith creates the VPC.
          type: string
      additionalProperties: false
    data_planes.CreateDataPlaneRequestAzure:
      type: object
      required:
        - azure_entra_tenant_id
        - name
        - region
        - resource_group_id
        - vpc_cidr
      properties:
        additional_tags:
          description: >-
            AdditionalTags are added to every Azure resource that LangSmith
            creates.

            Azure allows only 15 tags on DNS resources, so the limit is 14 plus
            the

            managed_by system tag.
          type: array
          maxItems: 14
          items:
            $ref: '#/components/schemas/azure.ResourceTag'
        azure_entra_tenant_id:
          description: EntraTenantID is the Microsoft Entra tenant of the resource group.
          type: string
        byoiam:
          description: >-
            Use customer-managed identities created by the LangSmith BYOC
            Terraform

            module with byo_iam = true. LangSmith then needs no User Access

            Administrator assignment on the resource group.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneBYOIAMSettings'
        name:
          type: string
        private_link:
          description: >-
            PrivateLink puts a Private Link Service on the internal load
            balancer, so

            private endpoints in other VNets reach the data plane without
            peering.
          type: boolean
        public_load_balancer:
          type: boolean
        region:
          type: string
        resource_group_id:
          description: >-
            ResourceGroupID is /subscriptions/<subscription
            ID>/resourceGroups/<name>:

            the group that the LangSmith BYOC Terraform module created for this
            data

            plane. It must contain only the data plane Key Vault. LangSmith
            deletes the

            group when the data plane is deleted.
          type: string
        vpc_cidr:
          description: VPCCIDR is the VNet that LangSmith creates.
          type: string
      additionalProperties: false
    data_planes.CreateDataPlaneRequestGCP:
      type: object
      required:
        - gcp_project_id
        - name
        - provisioner_service_account
        - region
        - vpc_cidr
      properties:
        byoiam_enabled:
          description: >-
            Use customer-managed service accounts created by the LangSmith GCP
            BYOC Terraform module with byo_iam = true.
          type: boolean
        gcp_project_id:
          description: ProjectID is the customer project that hosts the data plane.
          type: string
        mtu_bytes:
          description: >-
            MTUBytes is the VPC network's MTU, 1300 to 8896, for example 1440 to
            match

            a peered network or interconnect. Defaults to GCP's 1460.
          type: integer
        name:
          type: string
        provisioner_service_account:
          description: >-
            ProvisionerServiceAccount is the customer service account that the

            control plane impersonates to create the data plane resources. It
            must be

            in the project, and its description must be the organization's
            external ID.
          type: string
        public_load_balancer:
          type: boolean
        region:
          type: string
        sandboxes_enabled:
          description: Deploy LangSmith sandboxes in the data plane. Defaults to false.
          type: boolean
        vpc_cidr:
          description: VPCCIDR is the VPC network that LangSmith creates.
          type: string
      additionalProperties: false
    data_planes.DataPlaneFirewallSettings:
      type: object
      required:
        - allow_http
        - allowed_cidrs
        - allowed_domains
      properties:
        allow_http:
          type: boolean
        allowed_cidrs:
          type: object
          additionalProperties:
            items:
              type: integer
            type: array
        allowed_domains:
          items:
            type: string
          type: array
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
          type: string
        email_claim:
          type: string
        groups_claim:
          type: string
        is_enabled:
          type: boolean
        issuer_url:
          type: string
        provider:
          type: string
        subject_claim:
          type: string
        tenant_claim:
          type: string
        tenant_mappings:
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
          $ref: '#/components/schemas/data_planes.DataPlaneBYOIAMSettings'
        byovpc:
          $ref: '#/components/schemas/data_planes.DataPlaneBYOVPCSettings'
        cloud:
          $ref: '#/components/schemas/data_planes.DataPlaneCloud'
        gcp_project_id:
          description: ProjectID is the customer project that hosts the data plane.
          type: string
        is_eks_api_privatelink_disabled:
          type: boolean
        is_gcp_byoiam_enabled:
          description: >-
            IsGCPBYOIAMEnabled is true when the customer created the data plane

            service accounts. It has its own name because AWS has the byoiam
            object.
          type: boolean
        is_public_load_balancer:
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
          type: string
        role_arn:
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
          type: boolean
        long_days:
          type: integer
        short_days:
          type: integer
    data_planes.PublicDataPlaneWorkspace:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
    data_planes.MissingPermission:
      type: object
      properties:
        action:
          type: string
        decision:
          type: string
        resource_arn:
          type: string
    aws.ResourceTag:
      type: object
      required:
        - key
      properties:
        key:
          type: string
          maxLength: 128
          minLength: 1
        value:
          type: string
          maxLength: 256
    data_planes.CreateDataPlaneBYOIAMSettings:
      type: object
      properties:
        is_enabled:
          description: >-
            Use customer-managed IAM roles created by the LangSmith BYOIAM
            Terraform module.
          type: boolean
        resource_names:
          description: >-
            Custom names of the customer-managed IAM resources. Requires
            is_enabled.
          allOf:
            - $ref: '#/components/schemas/data_planes.DataPlaneBYOIAMResourceNames'
    data_planes.DataPlaneBYOVPCSettings:
      type: object
      properties:
        private_app_subnet_ids:
          items:
            type: string
          type: array
        private_db_subnet_ids:
          items:
            type: string
          type: array
        public_subnet_ids:
          items:
            type: string
          type: array
        vpc_id:
          type: string
    data_planes.CreateDataPlaneCMKSettings:
      type: object
      properties:
        key_arn:
          description: >-
            KMS key ARN that encrypts S3, EBS, EKS secrets, RDS, and
            ElastiCache. Must be in the data plane region.
          type: string
        service_key_arns:
          description: >-
            KMS key ARNs keyed by service: s3, ebs, eks, rds, or elasticache.
            Each overrides key_arn for its service. Without key_arn, services
            not listed keep AWS-managed encryption.
          type: object
          additionalProperties:
            type: string
      anyOf:
        - required:
            - key_arn
          properties:
            key_arn:
              minLength: 1
        - required:
            - service_key_arns
          properties:
            service_key_arns:
              minProperties: 1
    data_planes.DataPlaneLoadBalancerType:
      type: string
      enum:
        - NLB
        - ALB
      x-enum-varnames:
        - DataPlaneLoadBalancerTypeNLB
        - DataPlaneLoadBalancerTypeALB
    data_planes.DataPlaneTier:
      type: string
      enum:
        - PROD
        - DEV
      x-enum-varnames:
        - DataPlaneTierProd
        - DataPlaneTierDev
    data_planes.DataPlaneTraceStorage:
      type: string
      enum:
        - CLICKHOUSE
        - SMITHDB
      x-enum-varnames:
        - DataPlaneTraceStorageClickHouse
        - DataPlaneTraceStorageSmithDB
    azure.ResourceTag:
      type: object
      required:
        - key
      properties:
        key:
          type: string
          maxLength: 128
          minLength: 1
        value:
          type: string
          maxLength: 256
    data_planes.DataPlaneBYOIAMSettings:
      type: object
      properties:
        is_enabled:
          description: True when the customer created the data plane IAM resources.
          type: boolean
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
    data_planes.DataPlaneBYOIAMResourceNames:
      type: object
      properties:
        karpenter_instance_profile_name:
          description: >-
            Name of the Karpenter node instance profile. Supply the module's
            karpenter_instance_profile_name output.
          type: string
        role_names:
          description: >-
            Role names keyed by role, such as eks-cluster-role. Supply the
            module's role_names output.
          type: object
          additionalProperties:
            type: string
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

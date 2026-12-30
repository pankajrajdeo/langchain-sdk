---
title: "Create a sandbox"
description: "Create a new sandbox from a snapshot. Provide at most one of snapshot_id or snapshot_name; if neither is provided, the server uses the default snapshot. snapshot_name accepts a Docker-style name or..."
source: "https://docs.langchain.com/langsmith/smith-api/sandboxes/create-a-sandbox"
category: "docs"
tags: [docs, langsmith, smith-api, sandboxes, create-a-sandbox]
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

# Create a sandbox

> Create a new sandbox from a snapshot. Provide at most one of `snapshot_id` or `snapshot_name`; if neither is provided, the server uses the default snapshot. `snapshot_name` accepts a Docker-style `name` or `name:tag` reference (a bare name resolves to `name:latest`).

## OpenAPI

**/langsmith/langsmith-platform-openapi.json post /api/v2/sandboxes/boxes**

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
  /api/v2/sandboxes/boxes:
    post:
      tags:
        - sandboxes
      summary: Create a sandbox
      description: >-
        Create a new sandbox from a snapshot. Provide at most one of
        `snapshot_id` or `snapshot_name`; if neither is provided, the server
        uses the default snapshot. `snapshot_name` accepts a Docker-style `name`
        or `name:tag` reference (a bare name resolves to `name:latest`).
      parameters: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/sandboxes.CreateSandboxPayload'
      responses:
        '201':
          description: Created
          headers:
            Location:
              description: URL of the created sandbox
              schema:
                type: string
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.SandboxResponse'
        '400':
          description: Snapshot not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '403':
          description: A requested feature is not enabled for this workspace
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '409':
          description: >-
            Name already exists, SandboxClusterConflict (the snapshot and
            volumes are not all in the workspace's cluster, or not all in one
            cluster), or SnapshotNotInCluster (the snapshot is not in this
            sandbox cluster)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '422':
          description: >-
            Validation error, including an architecture the snapshot is not
            built for or this deployment does not run
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '429':
          description: >-
            Quota exceeded (`QuotaExceeded`), or the workspace is creating
            sandboxes faster than its organization allows (`RateLimited`)
          headers:
            Retry-After:
              description: >-
                Seconds to wait before retrying; sent only with `RateLimited`. A
                `QuotaExceeded` 429 has no Retry-After and does not clear by
                waiting.
              schema:
                type: integer
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '500':
          description: Sandbox creation failed or internal error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '503':
          description: >-
            SandboxClusterUnavailable: the workspace's sandbox cluster is not
            configured or not taking new sandboxes
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
        '504':
          description: Sandbox did not become ready in time
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/sandboxes.ErrorResponse'
      security:
        - API Key: []
        - Tenant ID: []
        - Bearer Auth: []
        - X-Service-Key: []
components:
  schemas:
    sandboxes.CreateSandboxPayload:
      type: object
      properties:
        access_delegation:
          description: >-
            AccessDelegation lets code inside the sandbox call the LangSmith API
            as you, with at most the permissions granted here. Omit for no
            access.
          allOf:
            - $ref: '#/components/schemas/sandboxes.AccessDelegation'
        architecture:
          description: >-
            Architecture is the CPU architecture to run the sandbox on: amd64
            (x86-64) or arm64. With no snapshot named, or a

            system/ snapshot, the sandbox boots that architecture's build of it;
            any other snapshot must be built for it.

            Omitted, the sandbox runs on the architecture of its snapshot, or
            the deployment's default for a system snapshot.

            A deployment with no hosts of the architecture rejects the request.
          type: string
          enum:
            - amd64
            - arm64
        cpu_millicores:
          description: >-
            CPUMillicores optionally requests CPU at millicore granularity (e.g.
            500 = 0.5 vCPU); takes precedence over VCPUs. Fractional (sub-vCPU)
            values are not available for every sandbox.
          type: integer
        delete_after_stop_seconds:
          type: integer
        env_vars:
          type: object
          additionalProperties:
            type: string
        fs_capacity_bytes:
          description: >-
            Disk for the sandbox, in bytes; defaults to the snapshot's and
            cannot be smaller. A sandbox with persistent=false gets at most 16
            GiB of disk per vCPU, so at most 256 GiB: omit CPU and it is derived
            from the disk, set it and a larger disk is rejected.
          type: integer
        idle_ttl_seconds:
          type: integer
          maximum: 2147483640
          minimum: 0
        labels:
          description: >-
            Labels are free-form key/value metadata persisted with the sandbox
            and returned on reads. Labels from the source snapshot are inherited
            unless overridden here.
          allOf:
            - $ref: '#/components/schemas/sandboxes.Labels'
        mem_bytes:
          description: >-
            Memory for the sandbox, in bytes. Memory is tied to CPU at 4 GiB per
            vCPU: omit it and it follows that ratio; set it and it must stay
            within 50% of the ratio for the requested CPU, so a 1 vCPU sandbox
            accepts 2-6 GiB. Setting memory without CPU derives the CPU from the
            same ratio. Maximum 64 GiB.
          type: integer
        mount_config:
          $ref: '#/components/schemas/sandboxes.SandboxMountConfig'
        name:
          type: string
        nested_virtualization:
          description: >-
            NestedVirtualization, when true, lets the sandbox run virtual
            machines of its own, for example with KVM.

            It requires an organization with nested virtualization enabled; a
            create that asks for it without that is

            rejected. When omitted, the sandbox takes its snapshot's setting,
            which defaults to false.
          type: boolean
        persistent:
          description: >-
            Persistent keeps the sandbox's filesystem across stops (the default,
            true). Set it to false for a disposable sandbox: its writes are
            discarded whenever it stops, the next start boots it fresh from its
            snapshot, and it is never charged for storage. A sandbox that is not
            persistent cannot preserve memory on stop or have its filesystem
            captured as a snapshot (exporting a Docker image from it with
            docker_image still works), and some snapshots captured from other
            sandboxes cannot start one; such a create is rejected.
          type: boolean
        preserve_memory_on_stop:
          description: >-
            PreserveMemoryOnStop, when true, suspends the sandbox's memory on a

            voluntary stop (idle timeout or explicit stop) so the next start
            resumes

            from where it left off. Default false discards memory and keeps only
            the

            filesystem, so the next start is a cold boot. Restarts triggered by

            infrastructure maintenance always preserve memory regardless of this
            setting.

            Saved memory is deleted 7 days after the stop; a later start
            cold-boots.
          type: boolean
        proxy_config:
          $ref: '#/components/schemas/sandboxes.ProxyConfig'
        restore_memory:
          description: >-
            RestoreMemory selects how the sandbox handles a snapshot's captured
            memory:

              nil   → if-present: resume from memory when the snapshot has it, else cold-boot (default).
              true  → always: resume from memory; rejected if the snapshot has none.
              false → never: always cold-boot.

            A snapshot's memory is deleted 7 days after capture and then counts
            as

            none: the default cold-boots, and true is rejected.

            Applies to this request only.
          type: boolean
        run_config:
          description: >-
            RunConfig overrides the snapshot's run config for this sandbox: user
            and

            work_dir replace the snapshot's, env_vars merge over it. The result
            is

            what the sandbox boots with, and what a snapshot captured from it
            carries.
          allOf:
            - $ref: '#/components/schemas/sandboxapi.RunConfig'
        snapshot:
          description: >-
            Snapshot is a Docker-style name or name:tag reference to boot from.
            A bare name resolves to name:latest.
          type: string
        snapshot_id:
          type: string
        snapshot_name:
          description: >-
            SnapshotName is a synonym for Snapshot, accepted for compatibility
            with clients that predate it. Set one or the other.
          type: string
        startup_command:
          description: >-
            StartupCommand is a command the sandbox keeps running in the
            background, as its run_config user and in its work_dir. It starts at

            create and at every start after a stop that discarded memory, and
            again whenever it exits: a second later at first, waiting twice as

            long after each quick exit, up to five minutes. It must stay in the
            foreground, as a container's main process does: once it exits,

            whatever it left running (`cmd &`, a daemon that forked) is killed
            before it restarts. A start that restores memory keeps it running

            as it was. A string runs through the sandbox's shell; an array is an
            argv. Omitted, the sandbox takes its snapshot's; an empty

            string or array sets none.

            Anyone who can read the sandbox sees it, so pass credentials in
            run_config.env_vars, not on its command line.
          oneOf:
            - type: string
            - items:
                type: string
              type: array
        tag_value_ids:
          items:
            type: string
          type: array
        vcpus:
          type: integer
        volumes:
          description: >-
            Volumes (beta) attaches existing volumes at mount paths inside the
            sandbox. At most 4; requires sandbox volumes to be enabled for your
            workspace. Attaching a volume requires being its creator or holding
            sandboxes:exec.
          type: array
          maxItems: 4
          items:
            $ref: '#/components/schemas/sandboxes.VolumeMountRequest'
    sandboxes.SandboxResponse:
      type: object
      properties:
        access_delegation:
          description: >-
            AccessDelegation is the LangSmith access this sandbox was granted,
            absent when it has none. It is reported exactly as it was requested
            at create.
          allOf:
            - $ref: '#/components/schemas/sandboxes.AccessDelegation'
        architecture:
          description: >-
            Architecture is the CPU architecture the sandbox runs on, that of
            the snapshot it was created from. Absent when that

            snapshot predates recording its architecture or no longer exists.
          type: string
          enum:
            - amd64
            - arm64
        cpu_millicores:
          type: integer
        created_at:
          type: string
        created_by:
          type: string
        dataplane_url:
          type: string
        delete_after_stop_seconds:
          type: integer
        fs_capacity_bytes:
          type: integer
        id:
          type: string
        idle_ttl_seconds:
          type: integer
        labels:
          $ref: '#/components/schemas/sandboxes.Labels'
        mem_bytes:
          type: integer
        mount_config:
          $ref: '#/components/schemas/sandboxes.SandboxMountConfig'
        name:
          type: string
        nested_virtualization:
          description: >-
            NestedVirtualization reports whether the sandbox asked to run
            virtual machines of its own. It takes effect only

            while its organization has nested virtualization enabled, from the
            sandbox's next start.
          type: boolean
        persistent:
          description: >-
            Persistent reports whether the sandbox keeps its filesystem across
            stops. When false, its writes are discarded whenever it stops and it
            is not charged for storage.
          type: boolean
        preserve_memory_on_stop:
          type: boolean
        proxy_config:
          $ref: '#/components/schemas/sandboxes.ProxyConfig'
        run_config:
          description: >-
            RunConfig is what the sandbox's commands run with: the user, working
            directory and base env beneath env_vars.
          allOf:
            - $ref: '#/components/schemas/sandboxapi.RunConfig'
        size_class:
          type: string
        snapshot_id:
          type: string
        startup_command:
          description: >-
            StartupCommand is the command the sandbox keeps running in the
            background. Absent when it has none.
          oneOf:
            - type: string
            - items:
                type: string
              type: array
        status:
          type: string
        status_message:
          type: string
        stopped_at:
          type: string
        updated_at:
          type: string
        updated_by:
          type: string
        vcpus:
          type: integer
        volumes:
          description: >-
            Volumes (beta) are the volumes attached to the sandbox, in slot
            order. Absent when the workspace does not have sandbox volumes
            enabled.
          type: array
          items:
            $ref: '#/components/schemas/sandboxes.SandboxVolumeResponse'
    sandboxes.ErrorResponse:
      type: object
      properties:
        detail:
          type: object
          properties:
            error:
              type: string
            error_id:
              type: string
            message:
              type: string
    sandboxes.AccessDelegation:
      type: object
      required:
        - mode
        - permissions
      properties:
        mode:
          $ref: '#/components/schemas/auth.SandboxDelegationMode'
        permissions:
          type: array
          minItems: 1
          items:
            type: string
    sandboxes.Labels:
      type: object
      additionalProperties:
        type: string
    sandboxes.SandboxMountConfig:
      type: object
      properties:
        auth:
          $ref: '#/components/schemas/sandboxes.SandboxMountAuthConfig'
        mounts:
          type: array
          items:
            $ref: '#/components/schemas/sandboxapi.MountSpec'
    sandboxes.ProxyConfig:
      type: object
      properties:
        access_control:
          $ref: '#/components/schemas/sandboxes.AccessControl'
        callbacks:
          type: array
          items:
            $ref: '#/components/schemas/sandboxes.Callback'
        description:
          description: >-
            Description says what this configuration as a whole lets the sandbox
            reach, complementing the per-rule descriptions. At most 1024
            characters.
          type: string
          maxLength: 1024
        no_proxy:
          items:
            type: string
          type: array
        outbound:
          description: >-
            Outbound is the sandbox's outbound handler: an endpoint the proxy
            asks what to do with HTTP(S) egress that no access list, rule or
            callback has decided. The handler answers tunnel, forward, inspect,
            respond or deny; it is never asked about LangSmith or the platform's
            own hosts.
          allOf:
            - $ref: '#/components/schemas/sandboxes.ProxyOutbound'
        rules:
          type: array
          items:
            $ref: '#/components/schemas/sandboxes.ProxyRule'
    sandboxapi.RunConfig:
      type: object
      properties:
        env_vars:
          type: object
          additionalProperties:
            type: string
        user:
          type: string
        work_dir:
          type: string
    sandboxes.VolumeMountRequest:
      type: object
      required:
        - mount_path
        - volume
      properties:
        mount_path:
          description: >-
            MountPath is the absolute directory inside the sandbox where the
            volume appears.
          type: string
        read_only:
          description: >-
            ReadOnly mounts the volume read-only; many sandboxes may do so at
            once. Deprecated: multi-sandbox access is moving to volume-level
            access_mode.
          type: boolean
          deprecated: true
        volume:
          description: Volume is the volume's ID or name.
          type: string
    sandboxes.SandboxVolumeResponse:
      type: object
      properties:
        mount_path:
          type: string
        read_only:
          description: >-
            ReadOnly reports whether the volume is mounted read-only.
            Deprecated: multi-sandbox access is moving to volume-level
            access_mode.
          type: boolean
          deprecated: true
        volume_id:
          type: string
        volume_name:
          type: string
    auth.SandboxDelegationMode:
      type: string
      enum:
        - EXPLICIT
      x-enum-varnames:
        - SandboxDelegationModeExplicit
    sandboxes.SandboxMountAuthConfig:
      type: object
      properties:
        aws:
          $ref: '#/components/schemas/sandboxes.SandboxAWSMountAuthConfig'
        azure:
          $ref: '#/components/schemas/sandboxes.SandboxAzureMountAuthConfig'
        gcp:
          $ref: '#/components/schemas/sandboxes.SandboxGCPMountAuthConfig'
    sandboxapi.MountSpec:
      type: object
      required:
        - id
        - mount_path
        - type
      properties:
        azure_blob:
          $ref: '#/components/schemas/sandboxapi.AzureBlobMountSpec'
        cache:
          $ref: '#/components/schemas/sandboxapi.MountCacheSpec'
        contexthub:
          $ref: '#/components/schemas/sandboxapi.ContextHubMountSpec'
        encryption:
          $ref: '#/components/schemas/sandboxapi.MountEncryptionSpec'
        gcs:
          $ref: '#/components/schemas/sandboxapi.GCSMountSpec'
        git:
          $ref: '#/components/schemas/sandboxapi.GitMountSpec'
        id:
          type: string
          maxLength: 64
        mount_path:
          type: string
        read_only:
          type: boolean
        refresh_interval_seconds:
          description: >-
            RefreshIntervalSeconds is the longest a bucket or git mount goes
            without picking up a change made at its source, such as an object
            another client added to the bucket.

            Defaults to 300 for bucket mounts and 30 for git mounts. A bucket
            mount lists each directory it reads again once per interval, so a
            short interval on a very large directory slows access to it.
          type: integer
          minimum: 1
        s3:
          $ref: '#/components/schemas/sandboxapi.S3MountSpec'
        type:
          enum:
            - s3
            - gcs
            - azure_blob
            - git
            - contexthub
          allOf:
            - $ref: '#/components/schemas/sandboxapi.MountKind'
      discriminator:
        mapping:
          s3: '#/components/schemas/sandboxapi.S3BucketMountSpec'
          gcs: '#/components/schemas/sandboxapi.GCSBucketMountSpec'
          git: '#/components/schemas/sandboxapi.GitRepoMountSpec'
          contexthub: '#/components/schemas/sandboxapi.ContextHubRepoMountSpec'
          azure_blob: '#/components/schemas/sandboxapi.AzureBlobContainerMountSpec'
        propertyName: type
      oneOf:
        - $ref: '#/components/schemas/sandboxapi.S3BucketMountSpec'
        - $ref: '#/components/schemas/sandboxapi.GCSBucketMountSpec'
        - $ref: '#/components/schemas/sandboxapi.GitRepoMountSpec'
        - $ref: '#/components/schemas/sandboxapi.ContextHubRepoMountSpec'
        - $ref: '#/components/schemas/sandboxapi.AzureBlobContainerMountSpec'
    sandboxes.AccessControl:
      type: object
      properties:
        allow_list:
          items:
            type: string
          type: array
        deny_list:
          items:
            type: string
          type: array
    sandboxes.Callback:
      type: object
      required:
        - ttl_seconds
        - url
      properties:
        attribution_headers:
          description: >-
            AttributionHeaders selects required all-egress response headers
            instead of destination credentials; omit match_hosts and
            full_request, and return expires_at with the headers.
          type: array
          maxItems: 16
          items:
            type: string
        full_request:
          type: boolean
        match_hosts:
          type: array
          minItems: 1
          items:
            type: string
        request_headers:
          type: array
          items:
            $ref: '#/components/schemas/sandboxes.ProxyHeader'
        ttl_seconds:
          type: integer
          maximum: 3600
          minimum: 60
        url:
          type: string
    sandboxes.ProxyOutbound:
      type: object
      required:
        - url
      properties:
        intercept_https:
          description: >-
            InterceptHTTPS lets the handler answer forward, inspect or respond
            for HTTPS destinations, which terminates TLS for them with the
            proxy's CA. When false the handler can only tunnel or deny an HTTPS
            destination.
          type: boolean
        request_headers:
          description: >-
            RequestHeaders are sent verbatim on every call to URL. Plaintext or
            opaque; workspace secrets are not allowed.
          type: array
          items:
            $ref: '#/components/schemas/sandboxes.ProxyHeader'
        timeout_seconds:
          description: >-
            TimeoutSeconds bounds each call to URL; on timeout the request is
            refused with 502. Default 10.
          type: integer
          maximum: 30
          minimum: 1
        ttl_seconds:
          description: >-
            TTLSeconds is how long an answer is cached when it names no
            ttl_seconds of its own; 0 disables caching. Default 60.
          type: integer
          maximum: 3600
          minimum: 0
        url:
          description: URL is the handler's endpoint, validated as a callback URL.
          type: string
    sandboxes.ProxyRule:
      type: object
      required:
        - name
      properties:
        aws:
          $ref: '#/components/schemas/sandboxes.ProxyAWSConfig'
        azure:
          $ref: '#/components/schemas/sandboxes.ProxyAzureConfig'
        description:
          description: >-
            Description says what this rule lets the sandbox reach, so an agent
            driving the sandbox can be told its capabilities. At most 1024
            characters.
          type: string
          maxLength: 1024
        enabled:
          type: boolean
        env_vars:
          description: >-
            EnvVars are plaintext env vars set for every command in the sandbox
            while this rule is enabled. Use them for tools that refuse to run
            unless a credential env var is present (e.g. gh needs GH_TOKEN) even
            though this rule injects the real credential on the wire — set a
            dummy value here so the command starts. Explicit per-sandbox
            env_vars win over these, and provider-managed (AWS/GCP) vars win
            over both.
          type: object
          additionalProperties:
            type: string
        gcp:
          $ref: '#/components/schemas/sandboxes.ProxyGCPConfig'
        headers:
          type: array
          items:
            $ref: '#/components/schemas/sandboxes.ProxyHeader'
        match_headers:
          description: >-
            MatchHeaders restricts a header injection or rewrite rule to
            requests carrying every listed header, each written "name: value"
            with a lowercase name and an exact value. Pair with headers of the
            same name to swap a placeholder the sandbox sends (e.g.
            "authorization: Bearer account-b") for a real credential, so one
            host can serve several accounts. Rules are evaluated in order and
            the first match wins.
          type: array
          items:
            type: string
        match_hosts:
          description: >-
            MatchHosts lists the hosts a header injection, rewrite, or relay
            rule

            covers. AWS and GCP rules match their provider's hosts built in;
            there

            MatchHosts optionally narrows them to the listed hosts (e.g.

            "sts.amazonaws.com", "bigquery.googleapis.com"), and when empty the
            rule

            covers every host the provider can authenticate. A host no rule
            covers is

            passed through without TLS interception. Azure rules do not accept
            it. A

            relay rule may also list IP addresses and CIDR blocks (10.0.0.0/8),
            which

            match connections the sandbox makes to an IP address rather than a
            name.
          type: array
          items:
            type: string
        match_paths:
          description: >-
            MatchPaths restricts a header injection or rewrite rule to requests
            whose path matches one of the patterns, so one host can use a
            different credential per route. The path excludes the query string.
            A pattern is an exact path (`/v1/runs`); a prefix, written as the
            prefix followed by a slash and `*` or `**`, which matches any path
            starting with that prefix (the prefix `/v1` also matches `/v10`); a
            suffix, written as `*`, a slash, and then the ending, which matches
            any path that ends with that text (the ending `runs` also matches
            `/v1/xruns`); or `*` alone for every path. A wildcard in the middle
            of a path is not supported. An empty list matches every path. A
            request whose path is not canonical (a `.` or `..` segment, an empty
            segment such as `//`, a backslash, or a percent-encoded slash,
            backslash, or dot) matches no pattern. Rules are evaluated in order
            and the first match wins. Rejected on aws, gcp, azure, and relay
            rules.
          type: array
          items:
            type: string
        match_port:
          type: integer
          maximum: 65535
          minimum: 1
        match_scheme:
          type: string
          enum:
            - https
        name:
          type: string
        relay_id:
          description: >-
            RelayID is the ID of the LangSmith relay (a connection of kind
            relay) that carries connections to match_hosts when type is relay.
            Those connections leave from the relay's connector, and its network
            and IP, instead of the sandbox host. Access control still applies
            first, the first enabled matching relay rule wins, and a matched
            host never falls back to a direct connection.
          type: string
          format: uuid
        rewrite:
          $ref: '#/components/schemas/sandboxapi.ProxyRewriteConfig'
        type:
          description: >-
            Type selects the rule action; attribution adds up to 16 literal
            plaintext X- metadata headers to every proxy-handled HTTP(S)
            destination, independently of credential rules. At most one
            attribution rule is allowed, without matching, provider, relay,
            rewrite or environment fields.
          type: string
    sandboxes.SandboxAWSMountAuthConfig:
      type: object
      oneOf:
        - $ref: '#/components/schemas/sandboxes.SandboxAWSMountRoleAuthConfig'
        - $ref: '#/components/schemas/sandboxes.SandboxAWSMountStaticAuthConfig'
    sandboxes.SandboxAzureMountAuthConfig:
      type: object
      oneOf:
        - $ref: >-
            #/components/schemas/sandboxes.SandboxAzureMountWorkloadIdentityAuthConfig
        - $ref: '#/components/schemas/sandboxes.SandboxAzureMountAccountKeyAuthConfig'
        - $ref: '#/components/schemas/sandboxes.SandboxAzureMountSASAuthConfig'
    sandboxes.SandboxGCPMountAuthConfig:
      type: object
      oneOf:
        - $ref: >-
            #/components/schemas/sandboxes.SandboxGCPMountWorkloadIdentityAuthConfig
        - $ref: >-
            #/components/schemas/sandboxes.SandboxGCPMountServiceAccountAuthConfig
    sandboxapi.AzureBlobMountSpec:
      type: object
      required:
        - container
        - storage_account
      properties:
        container:
          type: string
        prefix:
          type: string
        storage_account:
          description: >-
            StorageAccount is the storage account name: 3 to 24 lowercase
            letters and digits.
          type: string
          maxLength: 24
          minLength: 3
          pattern: ^[a-z0-9]+$
    sandboxapi.MountCacheSpec:
      type: object
      properties:
        max_size_bytes:
          type: integer
          minimum: 0
        writeback_seconds:
          type: integer
          minimum: 0
    sandboxapi.ContextHubMountSpec:
      type: object
      required:
        - repo
      properties:
        initial_pull_only:
          description: >-
            InitialPullOnly syncs the repo once at startup instead of polling
            for

            updates for the sandbox's lifetime.
          type: boolean
        repo:
          description: |-
            Repo is the Context Hub repository to sync, as "owner/repo"
            (e.g. "-/my-agent", where "-" is the current workspace). The repo's
            latest commit tree is mirrored into the mount path.
          type: string
    sandboxapi.MountEncryptionSpec:
      type: object
      required:
        - kms_key
      properties:
        kms_key:
          description: >-
            KMSKey is the key to encrypt uploads with. S3 mounts take a KMS key
            ARN in the mount's region.
          type: string
    sandboxapi.GCSMountSpec:
      type: object
      required:
        - bucket
      properties:
        bucket:
          type: string
        location:
          description: >-
            Location sends the mount's requests to the regional endpoint
            `https://storage.<location>.rep.googleapis.com` instead of the
            global storage.googleapis.com. Set it to the bucket's region, such
            as europe-west1 or asia-southeast1: a regional endpoint serves only
            buckets in its location, and is faster for a bucket far from the
            sandbox. Leave it unset for a multi-region (US, EU, ASIA) or
            dual-region bucket.
          type: string
          maxLength: 63
          pattern: ^[a-z][a-z0-9-]*[a-z0-9]$
        prefix:
          type: string
    sandboxapi.GitMountSpec:
      type: object
      required:
        - remote_url
      properties:
        ref:
          $ref: '#/components/schemas/sandboxapi.GitMountRefSpec'
        refresh_interval_seconds:
          description: >-
            RefreshIntervalSeconds is equivalent to the mount's
            refresh_interval_seconds. Set only one of the two.
          type: integer
          minimum: 1
        remote_url:
          type: string
    sandboxapi.S3MountSpec:
      type: object
      required:
        - bucket
        - region
      properties:
        bucket:
          type: string
        endpoint_url:
          type: string
        path_style:
          type: boolean
        prefix:
          type: string
        region:
          type: string
    sandboxapi.MountKind:
      type: string
      enum:
        - s3
        - gcs
        - azure_blob
        - git
        - contexthub
      x-enum-varnames:
        - MountKindS3
        - MountKindGCS
        - MountKindAzureBlob
        - MountKindGit
        - MountKindContextHub
    sandboxapi.S3BucketMountSpec:
      type: object
      required:
        - id
        - mount_path
        - type
        - s3
      properties:
        cache:
          $ref: '#/components/schemas/sandboxapi.MountCacheSpec'
        encryption:
          $ref: '#/components/schemas/sandboxapi.MountEncryptionSpec'
        id:
          type: string
          maxLength: 64
        mount_path:
          type: string
        read_only:
          type: boolean
        refresh_interval_seconds:
          description: >-
            RefreshIntervalSeconds is the longest a bucket or git mount goes
            without picking up a change made at its source, such as an object
            another client added to the bucket.

            Defaults to 300 for bucket mounts and 30 for git mounts. A bucket
            mount lists each directory it reads again once per interval, so a
            short interval on a very large directory slows access to it.
          type: integer
          minimum: 1
        s3:
          $ref: '#/components/schemas/sandboxapi.S3MountSpec'
        type:
          enum:
            - s3
          allOf:
            - $ref: '#/components/schemas/sandboxapi.MountKind'
      not:
        anyOf:
          - required:
              - gcs
          - required:
              - git
          - required:
              - contexthub
          - required:
              - azure_blob
    sandboxapi.GCSBucketMountSpec:
      type: object
      required:
        - id
        - mount_path
        - type
        - gcs
      properties:
        cache:
          $ref: '#/components/schemas/sandboxapi.MountCacheSpec'
        gcs:
          $ref: '#/components/schemas/sandboxapi.GCSMountSpec'
        id:
          type: string
          maxLength: 64
        mount_path:
          type: string
        read_only:
          type: boolean
        refresh_interval_seconds:
          description: >-
            RefreshIntervalSeconds is the longest a bucket or git mount goes
            without picking up a change made at its source, such as an object
            another client added to the bucket.

            Defaults to 300 for bucket mounts and 30 for git mounts. A bucket
            mount lists each directory it reads again once per interval, so a
            short interval on a very large directory slows access to it.
          type: integer
          minimum: 1
        type:
          enum:
            - gcs
          allOf:
            - $ref: '#/components/schemas/sandboxapi.MountKind'
      not:
        anyOf:
          - required:
              - s3
          - required:
              - git
          - required:
              - contexthub
          - required:
              - azure_blob
          - required:
              - encryption
    sandboxapi.GitRepoMountSpec:
      type: object
      required:
        - id
        - mount_path
        - type
        - git
      properties:
        git:
          $ref: '#/components/schemas/sandboxapi.GitMountSpec'
        id:
          type: string
          maxLength: 64
        mount_path:
          type: string
        read_only:
          type: boolean
        refresh_interval_seconds:
          description: >-
            RefreshIntervalSeconds is the longest a bucket or git mount goes
            without picking up a change made at its source, such as an object
            another client added to the bucket.

            Defaults to 300 for bucket mounts and 30 for git mounts. A bucket
            mount lists each directory it reads again once per interval, so a
            short interval on a very large directory slows access to it.
          type: integer
          minimum: 1
        type:
          enum:
            - git
          allOf:
            - $ref: '#/components/schemas/sandboxapi.MountKind'
      not:
        anyOf:
          - required:
              - s3
          - required:
              - gcs
          - required:
              - contexthub
          - required:
              - azure_blob
          - required:
              - cache
          - required:
              - encryption
    sandboxapi.ContextHubRepoMountSpec:
      type: object
      required:
        - id
        - mount_path
        - type
        - contexthub
      properties:
        contexthub:
          $ref: '#/components/schemas/sandboxapi.ContextHubMountSpec'
        id:
          type: string
          maxLength: 64
        mount_path:
          type: string
        read_only:
          type: boolean
        type:
          enum:
            - contexthub
          allOf:
            - $ref: '#/components/schemas/sandboxapi.MountKind'
      not:
        anyOf:
          - required:
              - s3
          - required:
              - gcs
          - required:
              - git
          - required:
              - azure_blob
          - required:
              - cache
          - required:
              - encryption
          - required:
              - refresh_interval_seconds
    sandboxapi.AzureBlobContainerMountSpec:
      type: object
      required:
        - id
        - mount_path
        - type
        - azure_blob
      properties:
        azure_blob:
          $ref: '#/components/schemas/sandboxapi.AzureBlobMountSpec'
        cache:
          $ref: '#/components/schemas/sandboxapi.MountCacheSpec'
        id:
          type: string
          maxLength: 64
        mount_path:
          type: string
        read_only:
          type: boolean
        refresh_interval_seconds:
          description: >-
            RefreshIntervalSeconds is the longest a bucket or git mount goes
            without picking up a change made at its source, such as an object
            another client added to the bucket.

            Defaults to 300 for bucket mounts and 30 for git mounts. A bucket
            mount lists each directory it reads again once per interval, so a
            short interval on a very large directory slows access to it.
          type: integer
          minimum: 1
        type:
          enum:
            - azure_blob
          allOf:
            - $ref: '#/components/schemas/sandboxapi.MountKind'
      not:
        anyOf:
          - required:
              - s3
          - required:
              - gcs
          - required:
              - git
          - required:
              - contexthub
          - required:
              - encryption
    sandboxes.ProxyHeader:
      type: object
      required:
        - name
        - type
      properties:
        is_set:
          type: boolean
        name:
          type: string
        type:
          enum:
            - plaintext
            - opaque
            - workspace_secret
          allOf:
            - $ref: '#/components/schemas/sandboxes.HeaderType'
        value:
          type: string
    sandboxes.ProxyAWSConfig:
      type: object
      oneOf:
        - $ref: '#/components/schemas/sandboxes.ProxyAWSRoleConfig'
        - $ref: '#/components/schemas/sandboxes.ProxyAWSStaticConfig'
    sandboxes.ProxyAzureConfig:
      type: object
      oneOf:
        - $ref: '#/components/schemas/sandboxes.ProxyAzureWorkloadIdentityConfig'
        - $ref: '#/components/schemas/sandboxes.ProxyAzureAccountKeyConfig'
        - $ref: '#/components/schemas/sandboxes.ProxyAzureSASConfig'
    sandboxes.ProxyGCPConfig:
      type: object
      oneOf:
        - $ref: '#/components/schemas/sandboxes.ProxyGCPWorkloadIdentityConfig'
        - $ref: '#/components/schemas/sandboxes.ProxyGCPServiceAccountConfig'
    sandboxapi.ProxyRewriteConfig:
      type: object
      required:
        - port
      properties:
        credentials:
          description: >-
            Credentials is what happens to credential headers the sandbox sent,
            such as Authorization and Cookie: "strip" (the default) removes
            them, "redact" keeps each with its value replaced by "redacted"
            (after an auth scheme such as "Bearer "), and "keep" forwards them
            unchanged.
          type: string
          enum:
            - strip
            - redact
            - keep
        host:
          description: >-
            Host is an HTTPS destination. Exactly one of host and sandbox is
            set.
          type: string
        port:
          type: integer
          maximum: 65535
          minimum: 1
        sandbox:
          description: >-
            Sandbox is the name or ID of a sandbox to send requests to, over
            plain HTTP. A sandbox link from this sandbox to that sandbox's port
            must exist. Exactly one of host and sandbox is set.
          type: string
    sandboxes.SandboxAWSMountRoleAuthConfig:
      type: object
      properties:
        role_arn:
          description: >-
            IAM role to assume with AssumeRoleWithWebIdentity, using a
            short-lived OIDC token LangSmith signs for this workspace; the
            role's trust policy must trust LangSmith's issuer for the token
            subject. LangSmith scopes the credentials to the configured S3
            mounts. Mutually exclusive with static credentials, and cannot be
            changed after creation.
          type: string
          minLength: 1
        subject_scope:
          description: >-
            SubjectScope picks the token subject the role trusts: "workspace"
            (the default) or `"tag:<tag value id>"`, which must be one of the
            sandbox's tag_value_ids. Only valid with role_arn.
          type: string
          pattern: >-
            ^(workspace|tag:[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})$
      required:
        - role_arn
      additionalProperties: false
    sandboxes.SandboxAWSMountStaticAuthConfig:
      type: object
      properties:
        access_key_id:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
        role_arn:
          description: >-
            IAM role to assume with AssumeRoleWithWebIdentity, using a
            short-lived OIDC token LangSmith signs for this workspace; the
            role's trust policy must trust LangSmith's issuer for the token
            subject. LangSmith scopes the credentials to the configured S3
            mounts. Mutually exclusive with static credentials, and cannot be
            changed after creation.
          type: string
          enum:
            - ''
        secret_access_key:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - access_key_id
        - secret_access_key
      not:
        anyOf:
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
    sandboxes.SandboxAzureMountWorkloadIdentityAuthConfig:
      type: object
      properties:
        tenant_id:
          description: >-
            TenantID is the Entra tenant (directory) ID, a GUID. Setting it
            selects workload identity: LangSmith signs an OIDC token for this
            workspace and exchanges it at Entra ID for storage access tokens of
            client_id. Cannot be changed after creation.
          type: string
          minLength: 1
          pattern: >-
            ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$
        client_id:
          description: >-
            ClientID is the application (client) ID, a GUID, of the app
            registration or user-assigned managed identity whose federated
            identity credential trusts LangSmith's issuer. Required with
            tenant_id.
          type: string
          minLength: 1
          pattern: >-
            ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$
        subject_scope:
          description: >-
            SubjectScope picks the token subject the federated credential
            trusts: "workspace" (the default) or `"tag:<tag value id>"`, which
            must be one of the sandbox's tag_value_ids. Only valid with
            tenant_id.
          type: string
          pattern: >-
            ^(workspace|tag:[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})$
      required:
        - tenant_id
        - client_id
      not:
        anyOf:
          - required:
              - account_key
          - required:
              - sas_token
    sandboxes.SandboxAzureMountAccountKeyAuthConfig:
      type: object
      properties:
        account_key:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - account_key
      not:
        anyOf:
          - required:
              - sas_token
          - required:
              - tenant_id
            properties:
              tenant_id:
                minLength: 1
          - required:
              - client_id
            properties:
              client_id:
                minLength: 1
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
    sandboxes.SandboxAzureMountSASAuthConfig:
      type: object
      properties:
        sas_token:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - sas_token
      not:
        anyOf:
          - required:
              - account_key
          - required:
              - tenant_id
            properties:
              tenant_id:
                minLength: 1
          - required:
              - client_id
            properties:
              client_id:
                minLength: 1
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
    sandboxes.SandboxGCPMountWorkloadIdentityAuthConfig:
      type: object
      properties:
        workload_identity_provider:
          description: >-
            WorkloadIdentityProvider federates an OIDC token LangSmith signs for
            this workspace through Workload Identity Federation instead of a
            service account key:
            `//iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>`.
            Mutually exclusive with service_account_json. Cannot be changed
            after creation.
          type: string
          minLength: 1
        service_account_email:
          description: >-
            ServiceAccountEmail is the service account to impersonate with the
            federated token. Omit it to use the federated principal directly.
            Only valid with workload_identity_provider.
          type: string
        subject_scope:
          description: >-
            SubjectScope picks the token subject the provider trusts:
            "workspace" (the default) or `"tag:<tag value id>"`, which must be
            one of the sandbox's tag_value_ids. Only valid with
            workload_identity_provider.
          type: string
          pattern: >-
            ^(workspace|tag:[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})$
      required:
        - workload_identity_provider
      not:
        required:
          - service_account_json
    sandboxes.SandboxGCPMountServiceAccountAuthConfig:
      type: object
      properties:
        service_account_json:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - service_account_json
      not:
        anyOf:
          - required:
              - workload_identity_provider
            properties:
              workload_identity_provider:
                minLength: 1
          - required:
              - service_account_email
            properties:
              service_account_email:
                minLength: 1
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
    sandboxapi.GitMountRefSpec:
      type: object
      required:
        - name
        - type
      properties:
        name:
          type: string
        type:
          type: string
          enum:
            - branch
            - tag
    sandboxes.HeaderType:
      type: string
      enum:
        - plaintext
        - opaque
        - workspace_secret
      x-enum-varnames:
        - HeaderTypePlaintext
        - HeaderTypeOpaque
        - HeaderTypeWorkspaceSecret
    sandboxes.ProxyAWSRoleConfig:
      type: object
      properties:
        role_arn:
          description: >-
            IAM role to assume with AssumeRoleWithWebIdentity, using a
            short-lived OIDC token LangSmith signs for this workspace. The
            role's trust policy must trust LangSmith's issuer for the token
            subject. Credentials renew automatically, and access follows the
            role's effective AWS permissions. Mutually exclusive with static
            keys, and cannot be changed after creation.
          type: string
          minLength: 1
        subject_scope:
          description: >-
            SubjectScope picks the token subject the role trusts: "workspace"
            (the default) or `"tag:<tag value id>"`, which must be one of the
            sandbox's tag_value_ids. Only valid with role_arn.
          type: string
          pattern: >-
            ^(workspace|tag:[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})$
        session_tags:
          description: >-
            SessionTags are AWS session tags on the role session, for role
            policies that scope access with `${aws:PrincipalTag/<key>}`. The
            role's trust policy must allow sts:TagSession. At most 50; keys are
            1-128 and values 1-256 letters, numbers, spaces or _.:=+-@ (keys may
            also contain /); keys starting with aws: or langsmith: are reserved.
            Only valid with role_arn, and cannot be changed after creation.
          type: object
          additionalProperties:
            type: string
          maxProperties: 50
      required:
        - role_arn
      not:
        anyOf:
          - required:
              - access_key_id
          - required:
              - secret_access_key
    sandboxes.ProxyAWSStaticConfig:
      type: object
      properties:
        access_key_id:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
        role_arn:
          description: >-
            IAM role to assume with AssumeRoleWithWebIdentity, using a
            short-lived OIDC token LangSmith signs for this workspace. The
            role's trust policy must trust LangSmith's issuer for the token
            subject. Credentials renew automatically, and access follows the
            role's effective AWS permissions. Mutually exclusive with static
            keys, and cannot be changed after creation.
          type: string
          enum:
            - ''
        secret_access_key:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - access_key_id
        - secret_access_key
      not:
        anyOf:
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
          - required:
              - session_tags
            properties:
              session_tags:
                minProperties: 1
    sandboxes.ProxyAzureWorkloadIdentityConfig:
      type: object
      properties:
        tenant_id:
          description: >-
            TenantID is the Entra tenant (directory) ID, a GUID. Setting it
            selects workload identity: LangSmith signs an OIDC token for this
            workspace and exchanges it at Entra ID for access tokens of
            client_id, so no secret is stored. Cannot be changed after creation.
          type: string
          minLength: 1
          pattern: >-
            ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$
        client_id:
          description: >-
            ClientID is the application (client) ID, a GUID, of the app
            registration or user-assigned managed identity whose federated
            identity credential trusts LangSmith's issuer. Required with
            tenant_id.
          type: string
          minLength: 1
          pattern: >-
            ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$
        subject_scope:
          description: >-
            SubjectScope picks the token subject the federated credential
            trusts: "workspace" (the default) or `"tag:<tag value id>"`, which
            must be one of the sandbox's tag_value_ids. Only valid with
            tenant_id.
          type: string
          pattern: >-
            ^(workspace|tag:[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})$
        resources:
          description: >-
            Resources narrows the Entra resources access tokens are obtained
            for, from https://storage.azure.com, https://vault.azure.net,
            https://management.azure.com and
            https://cognitiveservices.azure.com. Defaults to all of them. Only
            valid with tenant_id.
          type: array
          items:
            type: string
            enum:
              - https://storage.azure.com
              - https://vault.azure.net
              - https://management.azure.com
              - https://cognitiveservices.azure.com
          uniqueItems: true
      required:
        - tenant_id
        - client_id
      not:
        anyOf:
          - required:
              - account_key
          - required:
              - sas_token
          - required:
              - storage_account
    sandboxes.ProxyAzureAccountKeyConfig:
      type: object
      properties:
        storage_account:
          minLength: 3
          description: >-
            StorageAccount is the storage account static credentials
            authenticate to: requests to its blob, dfs, queue, table and file
            endpoints. Requires exactly one of account_key (requests are signed
            with SharedKey) or sas_token (appended to each request).
          type: string
          maxLength: 24
          pattern: ^[a-z0-9]+$
        account_key:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - storage_account
        - account_key
      not:
        anyOf:
          - required:
              - sas_token
          - required:
              - tenant_id
            properties:
              tenant_id:
                minLength: 1
          - required:
              - client_id
            properties:
              client_id:
                minLength: 1
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
          - required:
              - resources
            properties:
              resources:
                minItems: 1
    sandboxes.ProxyAzureSASConfig:
      type: object
      properties:
        storage_account:
          minLength: 3
          description: >-
            StorageAccount is the storage account static credentials
            authenticate to: requests to its blob, dfs, queue, table and file
            endpoints. Requires exactly one of account_key (requests are signed
            with SharedKey) or sas_token (appended to each request).
          type: string
          maxLength: 24
          pattern: ^[a-z0-9]+$
        sas_token:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
      required:
        - storage_account
        - sas_token
      not:
        anyOf:
          - required:
              - account_key
          - required:
              - tenant_id
            properties:
              tenant_id:
                minLength: 1
          - required:
              - client_id
            properties:
              client_id:
                minLength: 1
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
          - required:
              - resources
            properties:
              resources:
                minItems: 1
    sandboxes.ProxyGCPWorkloadIdentityConfig:
      type: object
      properties:
        workload_identity_provider:
          description: >-
            WorkloadIdentityProvider federates an OIDC token LangSmith signs for
            this workspace through Workload Identity Federation instead of a
            service account key. Use the full resource name:
            `//iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>`.
            Cannot be changed after creation.
          type: string
          minLength: 1
        service_account_email:
          description: >-
            ServiceAccountEmail is the service account to impersonate with the
            federated token. Omit it to use the federated principal directly.
          type: string
        subject_scope:
          description: >-
            SubjectScope picks the token subject the provider trusts:
            "workspace" (the default) or `"tag:<tag value id>"`, which must be
            one of the sandbox's tag_value_ids. Only valid with
            workload_identity_provider.
          type: string
          pattern: >-
            ^(workspace|tag:[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})$
        scopes:
          description: >-
            Scopes are the OAuth scopes requested for the access token. Omit
            them to use https://www.googleapis.com/auth/cloud-platform.
          type: array
          items:
            type: string
      required:
        - workload_identity_provider
      not:
        required:
          - service_account_json
    sandboxes.ProxyGCPServiceAccountConfig:
      type: object
      properties:
        service_account_json:
          $ref: '#/components/schemas/sandboxes.ProxySecretValue'
        scopes:
          description: >-
            Scopes are the OAuth scopes requested for the access token. Omit
            them to use https://www.googleapis.com/auth/cloud-platform.
          type: array
          items:
            type: string
      required:
        - service_account_json
      not:
        anyOf:
          - required:
              - workload_identity_provider
            properties:
              workload_identity_provider:
                minLength: 1
          - required:
              - service_account_email
            properties:
              service_account_email:
                minLength: 1
          - required:
              - subject_scope
            properties:
              subject_scope:
                minLength: 1
    sandboxes.ProxySecretValue:
      type: object
      required:
        - type
      properties:
        is_set:
          type: boolean
        type:
          enum:
            - plaintext
            - opaque
            - workspace_secret
          allOf:
            - $ref: '#/components/schemas/sandboxes.HeaderType'
        value:
          type: string
  securitySchemes:
    API Key:
      type: apiKey
      in: header
      name: X-API-Key
    Tenant ID:
      type: apiKey
      in: header
      name: X-Tenant-Id
    Bearer Auth:
      type: http
      description: >-
        Bearer tokens are used to authenticate from the UI. Must also specify
        x-tenant-id or x-organization-id (for org scoped apis).
      scheme: bearer

````

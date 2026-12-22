# Deployment surface signals

Use this catalog to decide whether a step, term, or artifact belongs to one deployment surface. Sources: the deployment-types reference and strategies pages in the contribute-docs section, and usage across deploy-manage.

Surfaces: self-managed, ECK, ECE, ECH, Serverless.

## 1. The layer test

Ask which layer the reader acts in. The layer decides whether a step is shared.

| Layer | Where the reader acts | Shared or surface-specific |
|---|---|---|
| Client | Application code, client libraries, Elastic Agent, Beats, Logstash on the reader's own hosts | Shared |
| Kibana UI | Kibana pages | Shared. Serverless can differ in what exists. |
| Elasticsearch API | Dev Tools, curl, client calls to the cluster | Shared for dynamic and cluster-level settings. Serverless can differ. |
| Static config | `elasticsearch.yml`, `kibana.yml`, `jvm.options`, keystore, files on disk | Surface-specific on every type |
| Platform | Cloud console, Cloud UI, Cloud API, `ecctl`, `kubectl`, Helm, Terraform | Surface-specific on every type |
| Infrastructure | OS, packages, systemd, Docker, firewalls, certificates on hosts | Self-managed and ECE hosts. ECK for the Kubernetes layer. |

A step in the static config, platform, or infrastructure layer is surface-specific. If it appears in shared content without a fork or a link, report it.

## 2. Modes of working

Each surface has a primary working mode. The mode decides what a step looks like, even when the task is the same. Write a fork in the mode of its surface. Flag a step that uses the mode of a different surface.

| Surface | Primary mode | Where the reader acts | Artifact the reader edits |
|---|---|---|---|
| Self-managed | Files and commands on hosts | Terminal on each node, config directory, package manager or archive | `elasticsearch.yml`, `kibana.yml`, `jvm.options`, keystore on each node |
| ECK | Declarative resource specs | `kubectl` or Helm against a Kubernetes cluster | Resource manifests and Helm values, Kubernetes Secrets |
| ECH | UI first, API and Terraform for automation | {{ecloud}} Console, Cloud API | Deployment plan, user settings editor, extensions, keystore editor |
| ECE | UI first, API for automation | Cloud UI, ECE API, `ecctl` | The same deployment plan model as ECH, plus platform objects such as hosts, allocators, and zones |
| Serverless | Project UI and APIs, nothing below the API | {{ecloud}} Console, Serverless API, Kibana, {{es}} API | Project settings. No config files, no nodes, no versions. |

How the same task changes with the mode:

| Task | Self-managed | ECK | ECH | ECE | Serverless |
|---|---|---|---|---|---|
| Change a static setting | Edit the file on every node, then restart | Set the config in the resource spec, then apply it | Edit user settings in the console. Saving starts a plan change that restarts components. | Edit user settings in the Cloud UI. Saving starts a plan change that restarts components. | Not available. Elastic manages it. |
| Change a dynamic cluster setting | {{es}} API | {{es}} API | {{es}} API, with caution because unsafe changes are not rejected | {{es}} API, with caution because unsafe changes are not rejected | Not available for most settings |
| Upgrade | Manual rolling upgrade | Change the version in the spec | Choose a version in the console | Choose a version in the Cloud UI. The ECE platform upgrade is a separate task. | Not applicable |
| Scale | Add or resize nodes yourself | Change counts and resources in the spec | Change size or enable autoscaling in the console | Change size or enable autoscaling in the Cloud UI | Automatic |

Plugins, bundles, and secrets differ more than any other task. Do not merge ECH and ECE here.

| Task | Self-managed | ECK | ECH | ECE | Serverless |
|---|---|---|---|---|---|
| Add an official {{es}} plugin | `elasticsearch-plugin install` on each node, or `elasticsearch-plugins.yml` in the official Docker image | Install from an init container or build it into a custom image. There is no plugin catalog. | Enable a plugin that {{ecloud}} provides, on the deployment | Enable a plugin that ECE provides, on the deployment | Not available |
| Add a custom plugin | `elasticsearch-plugin install` with a URL or ZIP path on each node | Custom image, or init container that runs the install | Upload a ZIP as an extension in the console, then enable it. Custom plugins depend on the subscription level. | Host a ZIP at an HTTP or HTTPS URL that every allocator can reach, then reference the URL in the deployment configuration JSON with Advanced Edit | Not available |
| Add custom config files such as dictionaries or SAML metadata | Copy to the config directory on each node | Store in a ConfigMap or Secret and mount with a volume and volume mount under the config directory | Upload a ZIP as a bundle extension, then enable it | Reference a bundle ZIP URL in the deployment configuration JSON | Not available |
| {{kib}} plugins | Install on each node | Custom image | Not supported | Supported in certain cases, through a custom {{kib}} Docker image and an updated stack pack | Not available |
| Add a secure setting in {{es}} | `elasticsearch-keystore` on each node | `secureSettings` that references a Kubernetes Secret | Security, then {{es}} keystore, in the console | The same keystore editor in the Cloud UI, or the ECE API | Not available |
| Add a secure setting in {{kib}} | `kibana-keystore` on each node | `secureSettings` that references a Kubernetes Secret | Not available | Not available | Not available |

Plugin and secret signals:

- **Upload or reference:** ECH uploads a file. ECE references a URL that the reader hosts. Flag one described as the other.
- **Catalog or no catalog:** ECH and ECE enable provided plugins. ECK has no catalog.
- **Where the files live:** self-managed needs a copy on every node. ECK mounts one Secret or ConfigMap. ECH and ECE store one extension or bundle for the deployment.
- **Plugins and files are different things on ECK.** A ConfigMap or Secret mounts files but does not install plugins.
- **Restart behavior:** most keystore changes need a restart. Reloadable settings use the reload secure settings API. Adding a secure setting on ECH or ECE does not restart on its own, and changing standard settings can. Configure secure settings first.

Two cautions:

- ECH and ECE share the UI mode. Their consoles have different names and different surrounding tasks, so name the console.
- The mode of a surface can differ in detail between tasks. Check the surface's own page before you assert a step.

## 3. Terms and artifacts by surface

| Signal in the text | Belongs to | Notes |
|---|---|---|
| `{{ecloud}} Console`, `cloud.elastic.co`, Cloud API key | ECH and Serverless | The console is shared by both. Name the type when the steps inside it differ. |
| Terraform `ec` provider, deployment templates, hardware profiles, traffic filters, extensions, "Edit deployment" | ECH | Serverless uses projects and has no deployment plan. |
| "Project", "Manage project", project settings, Serverless API, project features | Serverless | Serverless uses projects, not deployments. |
| "Cloud UI", Cloud UI port 12400 or 12443, `ecctl`, ECE API, allocators, runners, coordinators, proxies, zones, system deployments, `admin` and `readonly` console users | ECE | The Cloud UI is the ECE administration console. It is not the {{ecloud}} Console. |
| `kubectl`, Helm, CRDs, `spec.nodeSets`, `podTemplate`, `secureSettings`, init containers, volumes and volume mounts, the operator, namespaces, Kubernetes Secrets | ECK | |
| `elasticsearch.yml` or `kibana.yml` edited directly, `/etc/elasticsearch`, `config/`, `systemctl`, deb or rpm packages, zip or tar installs, `bin/elasticsearch-keystore`, `elasticsearch-certutil`, `jvm.options`, `sysctl`, ulimits | Self-managed | Orchestrated types do not expose these files the same way. |
| `docker run` with host mounts | Self-managed Docker | Not ECK, ECE, or ECH. |
| "User settings" editor | ECH and ECE | Maps to YAML internally. |
| Node roles, tiers, shard allocation settings, rolling restarts, version numbers and upgrade steps | Versioned stack | Serverless is unversioned and manages these itself. |
| {{ilm-init}}, {{watcher}}, custom plugins and bundles, user-controlled snapshots, audit logging | Often unavailable on Serverless | Signal the absence on shared pages. |

## 4. Red flags in shared content

Report each of these in a page that is shared across surfaces.

- **A procedure opens on a surface.** The first step is "Log in to the Cloud UI", "Open the {{ecloud}} Console", "Run kubectl", or "Edit elasticsearch.yml".
- **A bare "Cloud UI" or "cloud console".** The reader cannot tell whether this means the ECE Cloud UI or the {{ecloud}} Console. On a page not scoped to ECE, "Cloud UI" is wrong. On an ECH or Serverless page, use "{{ecloud}} Console".
- **"Deployment" on a Serverless page, or "project" on an ECH page.** Use the term that belongs to the surface.
- **"On Elastic Cloud" for behavior that differs between ECH and Serverless.** {{ecloud}} is the platform that both share. Name the type when the behavior differs.
- **"Self-managed", "on-prem", "self-hosted", or "on your own infrastructure" for ECK, ECE, and self-managed together.** Name each type.
- **"The stack" for single-surface behavior.** Name the surface that has the behavior.
- **A file path, config key, or CLI binary with no surface named and no link to a procedure that forks by surface.** A mention of `elasticsearch.yml` or `kibana.yml` is shorthand for changing a static setting. It is fine when it links to `/deploy-manage/stack-settings.md`, which gives the procedure for every deployment type. Flag it when it has no link, or when the link goes to a page for one surface.
- **A step in the wrong mode.** A manifest edit on a self-managed page, a file edit on an ECK or ECH page, or a console click on a self-managed page.
- **One mode described as universal.** "Edit the config file" or "use the console" with no surface named.
- **A Cloud API key described as an {{es}} API key, or the reverse.** They are different credentials on different surfaces.
- **A prerequisite that creates a specific deployment type.** For example, "Create an {{ech}} deployment" in an agnostic task.
- **A screenshot of one console in a shared procedure.**
- **A tab set that omits a type the page claims to support.** Or a tab set with no tab for the type that has no special steps.
- **A version number or upgrade step with Serverless in scope.**
- **A feature that is missing on some surfaces and not mentioned.** ILM, Watcher, plugins, bundles, snapshots, and audit logging are common cases.
- **Deprecated names.** `ess`, "Elasticsearch Service", and "Elastic Cloud on Kubernetes" written as ECK-only shorthand. Use `ech` and the current names.

### Claims that hold on some surfaces only

- **A claim stated for all surfaces that is true for some.** Check it against ECE first. Many ECE steps are automated, and ECE can fix resources that self-managed lets the reader change.
- **A procedure that misses an install or access route.** Self-managed has archive, Docker, RPM, and Debian installs. ECE and ECH have console routes that self-managed lacks.
- **A term that does not exist on every surface.** Bundles do not exist on ECK. Log4j configuration is self-managed only. Kibana is easy to forget when a page says "plugins" or "secure settings".
- **"Self-managed" in a tag or a claim for anything other than vanilla {{es}} and {{kib}}.**
- **A self-managed procedure linked from an ECE page.** The steps often do not apply because ECE automates them. Keep the key actions on the ECE page instead.
- **A link that sends the reader into a whole deployment flow.** Link to the higher-level page for every surface except self-managed.
- **A workaround that applies to one surface, written for all.** For example, a console SSO workaround that is needed on ECH and not on Serverless.

### Serverless content in shared pages

- **Serverless details in a small separate section.** Put them beside the stack counterpart that they modify.
- **A page framed for the stack with Serverless added around it.** The page may belong elsewhere, or need a rethink at the page level.
- **A Serverless claim that leaves out Cloud API keys.** They work for programmatic access to Serverless alongside project keys.
- **Node, shard, or tier detail in Serverless guidance.**
- **A comparison column or row with no difference.** Link to the differences page when readers are comparing features.
- **Crossing a surface boundary to reuse text.** Use a snippet if two or more pages need the same text.

## 5. Red flags in scoped content

Report each of these in a page, section, or block scoped to a surface.

- **A step from another layer's surface.** An ECK page that tells the reader to use the Cloud UI, or an ECE page that edits `elasticsearch.yml`.
- **A link from scoped text to a procedure for another surface with no label.**
- **No pointer for readers on other surfaces.**
- **Prerequisites that describe a different scope than the page.**

## 6. Not red flags

- A tip, note, or cross-reference that mentions another surface for awareness. Do not treat it as a mismatch with frontmatter.
- A sentence that names several surfaces and explains the difference between them.
- A mention of `elasticsearch.yml` or `kibana.yml` that links to the stack settings page. The link carries the fork for each deployment type. Check the link target before you flag the mention. This pattern is a deliberate response to a large backlog of pages that predate the deployment-type guidance. Do not ask writers to expand it into inline forks.
- Client-layer steps that use the same tool everywhere.
- Kibana UI and {{es}} API steps that work on every surface that the page names.

## 7. Reporting

For each finding, give the signal, the quoted text, the layer or term it belongs to, the surfaces the page claims, and the smallest accurate fix. Rate it:

- **High:** a surface-specific step in shared content, or a body that contradicts the tags.
- **Medium:** ambiguous or catch-all terms, or a missing pointer for other surfaces.
- **Low:** deprecated names and style.

# Palomar infrastructure

Last reconciled against the live services on 2026-11-30.

Any pull request that adds, removes or re-scopes a credential updates the
[credential inventory](#credentials) in the same pull request.

This is the durable record of where Palomar runs, so that changing a host or
credential is a checklist rather than an excavation. The private canonical
database and the public data service are deliberately different systems; never
restore a direct raw-GitHub or GitHub Pages fallback for database data.

## Accounts and ownership

| Thing | Where | Notes |
| --- | --- | --- |
| Repositories | GitHub organization [`PalomarRegistry`](https://github.com/PalomarRegistry) | Moved from the `kim-em` personal account on 2026-08-04. Base member permission is `none`; access is granted by role-specific teams. `PalomarDatabase` and `PalomarSubmissionState` are private. |
| Preserved source | GitHub organization [`PalomarArchive`](https://github.com/PalomarArchive) | Public archive repositories holding only preserved commits, and immutable record-specific tags. Base member permission is `write`; repository deletion, visibility changes, and private-repository creation are disabled. |
| Archive identity | GitHub user [`PalomarArchivist`](https://github.com/PalomarArchivist) | Dedicated 2FA-protected ordinary member of `PalomarArchive`, never an organization owner or a member of `PalomarRegistry`. |
| Metadata-repair forks | GitHub organization [`PalomarRepairs`](https://github.com/PalomarRepairs) | Created 2026-08-11. Public native forks used only to propose `formalization.yaml` repairs back to submitter-owned repositories. GitHub Actions is disabled throughout the organization, public repository creation is allowed, and private repository creation is disabled. |
| Repair identity | GitHub user [`palomar-repair`](https://github.com/palomar-repair) | Created 2026-08-11. Dedicated 2FA-protected ordinary member of `PalomarRepairs`, never an organization owner or a member of `PalomarRegistry`. |
| Domains | `palomar-registry.org` and `palomarregistry.org`, both at Cloudflare Registrar | Registrar and DNS belong in the dedicated Palomar account. An inter-account Registrar move must be accepted in the dashboard. |
| DNS, Workers, and R2 | Cloudflare account `palomar` (`8e4d5f3bbdd2c4ab2b373721842acf9f`) | All Palomar zones, Workers and buckets belong here. Resource-specific zone ids and nameservers must be recorded after the inter-account transfer creates the destination zones. |
| Website hosting | GitHub Pages, repository `PalomarWeb` | The website is static; its registry content is fetched at runtime from the public data Worker. |
| Public registry storage | Private R2 bucket `palomar-public-data` | Contains the generated, active-only projection: records at keys that never change, and the aggregates under the release that wrote them. The bucket itself is not public. |

The 2026 account separation is complete. The older personal account
`d789bf36d237e0cb313be59b927c82bd` is not an acceptable deployment target and
contains no active Palomar, TauCeti, or Hex Workers or buckets. Cloudflare still
shows the former Palomar and TauCeti zones there with status `moved`; their
active zones and authoritative resources are in the dedicated accounts. Treat
the source entries as historical records, not resources to recreate or delete.
The completed procedure and acceptance record are in
[`cloudflare-account-migration.md`](cloudflare-account-migration.md).

The old `kim-em/Palomar*` repository names must stay reserved forever.
Recreating a repository at an old name destroys that name's GitHub redirect.
Published records contain immutable URLs, so the cost of losing a redirect only
grows. Redirects are a compatibility convenience, not an archive or recovery
mechanism.

`PalomarRegistry` contains registry infrastructure, not the mathematical work
it evaluates. Submitter-owned repositories and cited sources remain under their
owners' control. A preservation repository in `PalomarArchive` records registered Git
objects without transferring authorship, ownership, or endorsement to Palomar.
Never infer editorial or automation authority from organization membership;
authorize dedicated identities by the specific capabilities their role needs.

The named roles and memberships are maintained in
[`governance.md`](governance.md). Palomar uses GitHub Free and has explicitly
decided not to buy GitHub Team. The organization teams are access groups, not a
paid-plan commitment: Technical Maintainers have Maintain access across the
Palomar repositories, Moderators have only the private Database access needed
for the retraction workflow, and Scientific Advisory Board membership alone
grants no repository access. Public repositories use required checks and
branch protection. The private Database and Submission State cannot receive
the same structural branch protection on the Free plan, so pinned fail-closed
automation, available human review, and manual discipline are the documented
control there.

## Source-preservation organization

`PalomarArchive` is a separate security boundary from the registry repositories.
Its [member privileges](https://github.com/organizations/PalomarArchive/settings/member_privileges)
and [authentication security](https://github.com/organizations/PalomarArchive/settings/security)
must remain configured as follows:

| Setting | Required value | Reason |
| --- | --- | --- |
| Base repository permission | Write | `PalomarArchivist` must add new preservation tags after its temporary per-repository administrator grant is removed. |
| Public repository creation | Allowed | Registration creates each new archive repository as a public repository. |
| Private repository creation | Disallowed | Registered source is public and the archive must not become a private-data store. |
| Repository deletion | Disallowed for members | The archive identity cannot erase a preserved repository. |
| Repository visibility changes | Disallowed for members | The archive identity cannot hide or privatize a preserved repository. |
| Require two-factor authentication | Enabled | A member without 2FA cannot retain organization access. |

`PalomarArchivist` is an ordinary active member, not an owner. A new archive
repository is a plain, empty repository, not a GitHub fork: a fork would copy
every branch of the source, unrelated work in progress included. It carries the
description `Palomar archive copy of <network root> (preserved commits only)`
and receives only preserved commits, their history, and their tags, plus a
`palomar` default branch pointing at the newest registered commit it holds.
Archive forks created before this change remain in use. Creating the repository
initially gives the creator direct administrator access to it.
Registration creates and reads back an immutable-tag ruleset, removes that
direct administrator grant, and only then writes the preservation tag using the
organization's base Write permission. The ruleset allows creation of new
`refs/tags/palomar/**/*` refs but has no bypass actor and rejects updates or
deletions of an existing preservation ref. A plain archive repository also gets
a second no-bypass ruleset, `Palomar archive: only the palomar branch`, which
rejects creating or updating any branch except `refs/heads/palomar`. The
`palomar` branch carries submitted files, `.github/dependabot.yml` included, so
without it Dependabot pushes its own branches into the archive. It does not
target tags and excludes `palomar`, so it never blocks the reviewer's own
writes. Archive forks carry their source's branches by design and get only the
tag ruleset. Registration reports, but does not refuse, a plain repository whose
branch ruleset is missing or wrong once the archive identity can no longer
repair it. Moving the `palomar` branch needs only Write. GitHub makes the first branch of a repository with none its
default; an organization owner sets the default on older archive repositories
with PalomarReviewer `tools/archive_branches.py`. Organizations cannot star GitHub
repositories, but `PalomarArchivist` is a user account and can. A separate
post-registration reconciler stars only each registered record's original
top-level source, not dependencies or archive repositories, and verifies the star before
recording it in private state.

## Metadata-repair organization

`PalomarRepairs` is a separate security boundary for short-lived, public repair
forks. Its
[member privileges](https://github.com/organizations/PalomarRepairs/settings/member_privileges)
and [Actions policy](https://github.com/organizations/PalomarRepairs/settings/actions)
must remain configured as follows:

| Setting | Required value | Reason |
| --- | --- | --- |
| Base repository permission | Read | The organization contains only public forks; broader base write authority is unnecessary. |
| Public repository creation | Allowed | GitHub creates a native organization fork as a new public repository. |
| Private repository creation | Disallowed | Repair inputs and branches are public and the organization must not become a private-data store. |
| GitHub Actions | Disabled for all repositories | A submitter-controlled workflow copied into a fork must never run beside the repair credential. |

[`palomar-repair`](https://github.com/palomar-repair) is an ordinary active
member, not an owner, and has 2FA enabled. Creating a native organization fork
gives it the per-repository authority needed to push and remove the one
deterministic repair branch. The repair worker reads
[`GET /repos/{owner}/{repo}/actions/permissions`](https://docs.github.com/en/rest/actions/permissions#get-github-actions-permissions-for-a-repository)
before every push and proceeds only when `enabled` is `false`; an
organization-policy drift therefore becomes an actionable infrastructure
failure rather than an execution of untrusted workflow code.

The account must never join `PalomarRegistry`, receive access to a private
Palomar repository, or be reused for review, registration, publication, or
source preservation. Organization owners retain the authority to remove stale
repair forks. The repair identity needs no authority to merge its proposals:
the submitter reviews and merges them in the submitter-owned repository.

## Confidential submissions

[Confidential submissions](specification.md#confidential-submissions) use these
resources, none of which may become public:

| Resource | Required configuration |
| --- | --- |
| Private repository `PalomarRegistry/PalomarConfidentialRuns` | Members are Technical Maintainers only; no secrets; caller workflows that only call the pinned `PalomarSubmission` workflows; no cache writes |
| GitHub App "Palomar Source" | Repository Contents read and Metadata read only, on selected repositories; its private key is a `palomar-server` Worker secret and never reaches a workflow |
| Private R2 bucket `palomar-confidential-source` | Bound to `palomar-server` as `CONFIDENTIAL_SOURCE`; reached otherwise only through the two R2 tokens listed under [Cloudflare](#cloudflare). `conf/<id>/` holds the tarball, lifecycle record, certificates, and confidential error text; `conf-anon/<anonymous id>` maps an anonymous certificate to its submission; `conf-tombstones/<id>` holds only the identifier, dates, and cleanup state |
| Certificate signing key | Ed25519 private key as a `palomar-server` Worker secret; its public half is in [`keys/certificates.json`](../keys/certificates.json) |
| Intake switch `CONFIDENTIAL_INTAKE` | A `palomar-server` variable: `off`, `test` (Technical Maintainers only), or `invited`; confidential intake is refused unless it is `test` or `invited` |
| Invite list `CONFIDENTIAL_INVITES` | A private `palomar-server` setting listing invited numeric GitHub user IDs, changed by a Technical Maintainer; while the switch is on, Technical Maintainers may also submit; in `invited` mode intake is refused for any other account not on it |

Runs receive a 24-hour presigned read of one tarball and a seven-day presigned
read of its tombstone, never a token. The withdrawal cleanup job,
`PalomarSubmissionState` `confidential-cleanup.yml`, deletes the locations
listed in the specification and checks each is gone; it also runs daily and
finishes every tombstone whose cleanup is still pending. All confidential reviews are to run in one OpenAI
project with zero data retention. That project does not exist yet, so today
confidential reviews run in Palomar's ordinary OpenAI project, under OpenAI's
standard retention.

## Service topology

| Host | Serves | Hosted by | Status |
| --- | --- | --- | --- |
| `palomar-registry.org` | Human-facing website | GitHub Pages, `PalomarWeb` | Live; HTTPS enforced |
| `www.palomar-registry.org` | Redirect to the apex | Cloudflare Redirect Rule | Live; 301; path and query preserved |
| `data.palomar-registry.org` | Active entry records, schemas, renders, evidence, feeds, tombstones, source availability, and the derived pages a reader arrives by. There is no whole-registry document | Cloudflare Worker `palomar-data` over private R2 | Live; read-only |
| `submit.palomar-registry.org` | Submission server | Cloudflare Worker `palomar-server` | Live |
| `palomarregistry.org` and `www.palomarregistry.org` | Defensive-domain redirects | Cloudflare Worker `palomar-domain-redirect` | Live; 308; path and query preserved |
| `palomarregistry.github.io/PalomarWeb/` | Legacy website location | GitHub Pages | Redirects to `palomar-registry.org` |
| `palomarregistry.github.io/PalomarDatabase/` | Nothing | No Pages site | Returns 404 |

The data path is:

```text
private PalomarDatabase main
  -> validate the records the change touched
  -> read the release being served, and stage this one as a difference from it
  -> offer each new record to R2 at a key that never changes
  -> write the aggregates under the new release, its delta last
  -> read every uploaded object back and verify its digest
  -> atomically update R2 _current.json
  -> palomar-data Worker exposes only allowlisted public paths
  -> PalomarWeb fetches https://data.palomar-registry.org/recent.json
```

There is no step there that rewrites a record on the way out, and that is the
change that let the records sit at keys of their own. While the publisher
stripped review scores, a published record's bytes were a function of publisher
code rather than of the commit they came from, so an object called immutable
changed shape twice under a fixed record. The scores live outside the record
now, in the private `scores/`, which staging never opens.

The registered-source path is:

```text
author consents to register a review that identified no blocking problem
  -> PalomarReviewer verifies PALOMAR_ARCHIVE_TOKEN is PalomarArchivist
  -> resolve the submitted repository, every pinned Git dependency, and any
     separately recorded substantive formalization
  -> create or reuse one PalomarArchive repository per GitHub fork network
  -> install and verify the immutable preservation-tag ruleset, and on a
     plain archive repository the palomar-only branch ruleset
  -> remove PalomarArchivist's direct repository administrator grant
  -> create and read back a record-specific tag for every registered commit
  -> bind source-archive.json and the preservation map into the database record
  -> only then publish the PalomarDatabase registration branch
```

Any failure in that path stops registration before a database branch is
published. A source shape that plain Git history cannot preserve is rejected during
mechanical verification rather than discovered during registration.

The metadata-repair path is separate from review and registration:

```text
failed verification publishes structured, schema-backed repairable fields
  -> the author chooses whether to request a repair
  -> PalomarSubmissionState records the request in index/repairs.json
  -> repairer.yml validates the proposed values through the shared preflight
     implementation used by submissions
  -> palomar-repair creates or reuses an Actions-disabled PalomarRepairs fork
  -> write one deterministic repair branch and read it back
  -> open a pull request to the submitter-owned repository
  -> the author reviews and chooses whether to merge it
```

A repair pull request is a proposal, not a registered record or a preserved
source. It never grants `palomar-repair` access to `PalomarRegistry`, and the
repair worker refuses to push unless GitHub reports that Actions is disabled on
the destination fork.

The Worker never exposes `_current.json`, a release delta, either internal key
prefix, bucket listings, the private `takedowns.json`, or submitter identity. A
request carrying a query string is refused with 404 before anything is read,
because Cloudflare's cache key includes one and nothing served here takes a
parameter. Two things this list used to name are no longer withheld so much as
absent. `index.json` is a staging intermediate that reaches R2 under no key at
all, having been the one served object whose size was the registry's. Review
scores are not a field held back from the projection either; they are not in the
record, and `review` is `additionalProperties: false`, so a record carrying them
fails the schema check staging already runs rather than relying on a stripping
step that could be forgotten. The Worker has an R2 binding named `DATA`, a D1
binding named `QUERY` for the bounded query API, and two write-only operation
secrets, `PALOMAR_QUERY_UPDATE_TOKEN` and `PALOMAR_AVAILABILITY_UPDATE_TOKEN`,
described under [Credentials](#credentials). A missing or invalid current-release pointer fails closed with 503;
there is no raw-GitHub fallback.

`palomarregistry.org`, without the hyphen, is a defensive registration. It is a
separate Cloudflare zone and serves no content of its own.

## Cloudflare resources

| Resource | Configuration source | Deployment |
| --- | --- | --- |
| Worker `palomar-data-staging` | `PalomarDatabaseTools/worker/wrangler.jsonc`, top level | Deployed automatically with production; deliberately inert, with no route, `workers.dev` URL or preview URL |
| Worker `palomar-data` | `PalomarDatabaseTools/worker/wrangler.jsonc`, environment `production` | Deployed automatically by `deploy-worker.yml` after green CI on `PalomarDatabaseTools/main`; owns the `data` custom domain |
| R2 bucket `palomar-public-data` | `PalomarDatabase` publication tooling and the production Worker's `DATA` binding | Snapshots are published by private GitHub Actions, not by Worker deployment |
| R2 bucket `palomar-public-data-staging` | the staging Worker's `DATA` binding | Empty and outside the publisher's reach |
| D1 databases `palomar-query` and `palomar-query-staging` | the `QUERY` bindings in `PalomarDatabaseTools/worker/wrangler.jsonc` | Migrations applied by an operator with Wrangler before a Worker change merges; rows written by the publisher through the Worker |
| Worker `palomar-server` | `PalomarServer/wrangler.jsonc` | Tested, uploaded, and promoted automatically on pushes to `main` |
| Worker `palomar-domain-redirect` | `PalomarServer/redirect/wrangler.jsonc` | Manual `npm run deploy:redirect` |
| `www.palomar-registry.org` redirect | Cloudflare zone Redirect Rule | Managed separately from Wrangler |

Deploying `palomar-data` changes the reader, not the data. Publishing a database
snapshot changes R2, not the Worker. Keep those operations separate so either
can be rolled back without changing the other.

## DNS

| Name | Configuration | Proxy/owner |
| --- | --- | --- |
| `palomar-registry.org` | GitHub Pages A records `185.199.108.153` through `185.199.111.153` and the corresponding AAAA set | DNS only; GitHub terminates TLS |
| `www.palomar-registry.org` | Placeholder record used only to enter Cloudflare's proxy | Proxied; Redirect Rule answers at the edge |
| `data.palomar-registry.org` | Worker custom domain declared by `PalomarDatabaseTools/worker/wrangler.jsonc` | Managed by Cloudflare/Wrangler; do not recreate the retired GitHub Pages CNAME |
| `submit.palomar-registry.org` | Proxied record plus the Worker route in `PalomarServer/wrangler.jsonc` | Cloudflare Worker route |
| `palomarregistry.org`, `www.palomarregistry.org` | Worker custom domains declared by `PalomarServer/redirect/wrangler.jsonc` | Managed by Cloudflare/Wrangler |
| `_github-pages-challenge-palomarregistry` | GitHub organization Pages verification token | DNS only |

The apex remains grey-clouded because GitHub must receive the request and
terminate TLS. `data` must not point at `palomarregistry.github.io`: the old
CNAME was deleted before the Worker custom domain was deployed. Wrangler owns
the data custom-domain record, so changing it by hand risks disconnecting the
Worker.

## Render-origin isolation

Render bundles are untrusted output derived from submitter-controlled Lean
source. They are served from `data.palomar-registry.org`, while the parent site
is served from `palomar-registry.org`. PalomarWeb pins that render base and its
`frame-src` CSP to the data host. Embedded documents also use
`sandbox="allow-scripts"` without `allow-same-origin`, giving the frame an opaque
origin.

The distinct hostname, iframe sandbox, exact render CSP, database content
validator, trusted runtime hashes, and browser sanitizer are independent
layers. Do not remove one because the others exist. The data host must not set
application cookies or host the website, and render paths must remain immutable
and content-addressed.

## Certificates and HTTPS

GitHub Pages terminates TLS for `palomar-registry.org`; Cloudflare terminates TLS
for `www`, `data`, `submit`, and the defensive-domain redirects. Certificates
are managed by those providers and are not installed manually.

HTTPS enforcement for the website is the `https_enforced` setting on the
`PalomarWeb` Pages site. It does not apply to the data Worker. When testing a
Pages enforcement change, request an uncached path because Pages responses may
remain cached for several minutes:

```sh
curl -sSI "http://palomar-registry.org/nonexistent-$RANDOM.html" # expect 301
```

The hyphenated `www` Redirect Rule is:

```text
expression:  http.host eq "www.palomar-registry.org"
target:      concat("https://palomar-registry.org", http.request.uri.path)
status:      301, preserve_query_string: true
```

Create a redirect rule before proxying a redirect-only name, and use a dynamic
target so deep links and query strings survive. The defensive-domain Worker
performs the equivalent redirect with status 308.

## Credentials

**Maintenance rule.** Any pull request, in any Palomar repository, that adds,
removes, renames or re-scopes a credential updates this inventory in the same
pull request. A change made only in a provider dashboard gets a follow-up pull
request the same day.

Never record credential values or filesystem locations here. Technical
Maintainers should start from the complete credential inventory, which is kept
in the private `PalomarSubmissionState` repository at
[`docs/credentials.md`](https://github.com/PalomarRegistry/PalomarSubmissionState/blob/main/docs/credentials.md).
This section is the public subset.

Facts marked *unverified* are visible only in a provider dashboard and could not
be read through an API at the last reconciliation. Secret names and storage
locations were read from the live services. To list them, without values:

```sh
CLOUDFLARE_ACCOUNT_ID=8e4d5f3bbdd2c4ab2b373721842acf9f npx wrangler secret list --name palomar-server
gh secret list -R PalomarRegistry/<repository>          # add -e <environment> for environment secrets
gh variable list -R PalomarRegistry/<repository>
```

### Cloudflare

Account tokens for the `palomar` account are at
<https://dash.cloudflare.com/8e4d5f3bbdd2c4ab2b373721842acf9f/api-tokens>; user
tokens are at <https://dash.cloudflare.com/profile/api-tokens>, signed in as
`kim@lean-fro.org`.

| Dashboard name | Type | Scopes | Stored as | Used by |
| --- | --- | --- | --- | --- |
| Wrangler OAuth login | Wrangler OAuth session of `kim@lean-fro.org` | Wrangler's default scope set; cannot read or edit API tokens | operator machine only | `palomar-domain-redirect` deployment, D1 migrations, `wrangler secret put`, manual recovery |
| `palomar-dns` | user token | *unverified:* Zone DNS Edit, Zone Read and Single Redirect Edit on `palomar-registry.org` and `palomarregistry.org` | operator only | DNS records and the `www` Redirect Rule |
| **palomar worker deployment token** | account token, `palomar` | *unverified:* Account Workers Scripts Edit and Account Workers R2 Storage Read (added 2026-11-30). Must not have Workers Routes Edit | `PalomarServer` secret `CLOUDFLARE_API_TOKEN` | `PalomarServer` `test.yml` job `deploy` |
| **PalomarDatabaseTools GitHub deploy** | account token, `palomar` | *unverified:* Account Workers Scripts Edit; Zone Workers Routes Edit on `palomar-registry.org` | `PalomarDatabaseTools` `production` environment secret `CLOUDFLARE_API_TOKEN` | `PalomarDatabaseTools` `deploy-worker.yml` |
| **R2 publisher** (name *unverified*) | account token, `palomar`, R2 | Workers R2 Storage Bucket Item Write on `palomar-public-data` only | `PalomarDatabase` secrets `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` | `PalomarDatabase` `publish.yml`, `publish-health.yml`, `source-availability.yml`, `whole-database-sweep.yml` |
| `palomar-confidential-server-read` | account token, `palomar`, R2 | Workers R2 Storage Bucket Item Read on `palomar-confidential-source` (bucket restriction *unverified*) | `palomar-server` Worker secrets `CONFIDENTIAL_R2_ACCESS_KEY_ID`, `CONFIDENTIAL_R2_SECRET_ACCESS_KEY` | the server, only to presign the reads that confidential runs receive |
| `palomar-confidential-state-rw` | account token, `palomar`, R2 | Workers R2 Storage Bucket Item Write on `palomar-confidential-source` (bucket restriction *unverified*) | `PalomarSubmissionState` secrets `PALOMAR_CONFIDENTIAL_R2_ACCESS_KEY_ID`, `PALOMAR_CONFIDENTIAL_R2_SECRET_ACCESS_KEY`, with `PALOMAR_CONFIDENTIAL_R2_ENDPOINT` and `PALOMAR_CONFIDENTIAL_R2_BUCKET` | `PalomarSubmissionState` `reviewer.yml`, `registration.yml`, `confidential-cleanup.yml` |
| **palomar cost modelling** | user token | Account Analytics Read on `palomar` | `PalomarSubmissionState` secret `CLOUDFLARE_API_TOKEN` | `PalomarSubmissionState` `cost-monitor.yml` |

The two deployment tokens are separate credentials owned by different
repositories; never copy one into the other's place. Each repository that holds
a Cloudflare credential also has the non-secret `CLOUDFLARE_ACCOUNT_ID`
(`8e4d5f3bbdd2c4ab2b373721842acf9f`), as a repository variable in
`PalomarServer`, `PalomarDatabase` and `PalomarSubmissionState` and as a
`production` environment variable in `PalomarDatabaseTools`.

For an R2 Account API token, select the `R2 buckets` resource scope and restrict
it to the one bucket. A consumer that runs in GitHub Actions uses R2's S3 API
and holds two derived values, not the token:

- Access Key ID: the API token ID;
- Secret Access Key: the lowercase hex SHA-256 digest of the API token value.

The token-creation confirmation shows both; copy them then, because the secret
is not shown again. Install them as Actions secrets, never as variables.
Rotating the parent token means replacing both. Workers reach R2 through
bindings and need no R2 credential.

### Shared random tokens and Worker keys

| Secret | Stored as | Used by |
| --- | --- | --- |
| `PALOMAR_QUERY_UPDATE_TOKEN` | `palomar-data` Worker secret and `PalomarDatabase` Actions secret, the same value | `PalomarDatabase` `publish.yml` and `whole-database-sweep.yml`, writing the D1 query index |
| `PALOMAR_AVAILABILITY_UPDATE_TOKEN` | `palomar-data` and `palomar-data-staging` Worker secrets and the `PalomarDatabaseTools` `source-availability-production` environment secret, the same value | `PalomarDatabaseTools` `source-availability.yml` |
| `TOKEN_PEPPER` | `palomar-server` Worker secret | the server's peppered State indexes and identity cookies |
| `CERTIFICATE_SIGNING_KEY` | `palomar-server` Worker secret, an Ed25519 key in PKCS#8 | signing confidential certificates; its public half is in [`keys/certificates.json`](../keys/certificates.json) |
| `CONFIDENTIAL_INVITES` | `palomar-server` Worker secret; not a credential, but kept secret | the confidential invite list |

The first two are random values of at least 32 bytes generated by an operator.
Rotate them by putting the new value into the Worker first and then into the
GitHub secret; the procedures are in PalomarDatabaseTools
[`docs/operations.md`](https://github.com/PalomarRegistry/PalomarDatabaseTools/blob/main/docs/operations.md)
and `docs/registry-query.md`. `TOKEN_PEPPER` is rotated only with the re-keying
procedure in the PalomarServer README, "Rotating the state pepper".

### GitHub

| Name | Type | Scopes | Stored as | Used by |
| --- | --- | --- | --- | --- |
| GitHub OAuth App (name and owner *unverified*) | OAuth App, callback `https://submit.palomar-registry.org/oauth/callback` | no scopes requested | `palomar-server` Worker secrets `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | browser and dashboard sign-in, push-access checks, challenge gists |
| **Palomar State Writer** (`palomar-state-writer`, 5858155) | GitHub App owned by `PalomarRegistry`, installed on `PalomarSubmissionState` | Contents write, Actions write, Metadata read | `palomar-server` Worker secrets `STATE_APP_ID`, `STATE_APP_PRIVATE_KEY` | the server's State writes and reviewer dispatch |
| **Palomar Verification Dispatcher** (`palomar-verification-dispatcher`, 5858166) | GitHub App owned by `PalomarRegistry`, installed on `PalomarSubmission` and `PalomarConfidentialRuns` | Actions write, Metadata read | `palomar-server` Worker secrets `SUBMISSION_APP_ID`, `SUBMISSION_APP_PRIVATE_KEY` | starting and reading verification runs |
| **Palomar Source** (`palomar-source`, 5960814) | GitHub App owned by `PalomarRegistry`, installed by authors on their own repositories, not on `PalomarRegistry` | Contents read, Metadata read | `palomar-server` Worker secrets `SOURCE_APP_ID`, `SOURCE_APP_PRIVATE_KEY` | the server's one-time read of a private confidential source, and the push-access check when a confidential submission is submitted publicly; its tokens never reach a workflow |
| **Palomar Registrar** (`palomar-registrar`, 6066794) | GitHub App owned by `PalomarRegistry`, installed on `PalomarSubmissionState`, `PalomarSubmission`, `PalomarConfidentialRuns` and `PalomarDatabase` | Actions, Contents and Pull requests read and write, Metadata read; no Workflows | `PalomarSubmissionState` secret `PALOMAR_REGISTRAR_PRIVATE_KEY`, variable `PALOMAR_REGISTRAR_CLIENT_ID` | review, registration, repair, queue sweep, alert recovery, confidential cleanup and registration stall workflows, through hour-long installation tokens; there is no fallback credential, and each workflow fails if the variable or key is missing |
| **PalomarSubmissions** (retired) | fine-grained token of `kim-em`, resource owner `PalomarRegistry`; revoked on 2026-12-10 | none | nothing: the `PalomarSubmissionState` secret `PALOMAR_GITHUB_TOKEN` was deleted on 2026-12-10 | nothing; the workflows no longer fall back to it |
| Archive token (note *unverified*) | classic token of `PalomarArchivist` | `public_repo`, `workflow` | `PalomarSubmissionState` secret `PALOMAR_ARCHIVE_TOKEN` | registration, source preservation, starring |
| Repair token (note *unverified*) | classic token of `palomar-repair` | `repo` | `PalomarSubmissionState` secret `PALOMAR_REPAIR_TOKEN` | `repairer.yml` |
| Billing token (owner and name *unverified*) | fine-grained token, resource owner `PalomarRegistry` | organization Administration read | `PalomarSubmissionState` secret `PALOMAR_BILLING_TOKEN` | `cost-monitor.yml` |
| Web publication token (owner and name *unverified*) | fine-grained token, resource owner `PalomarRegistry` | Contents read and write on `PalomarWeb` only | `PalomarSubmissionState` secret `PALOMAR_WEB_TOKEN` | `cost-monitor.yml`, publishing `costs.html` |

The installation repository lists of the Apps are *unverified*. App private
keys are stored as PKCS#8 (`openssl pkcs8 -topk8 -nocrypt -in key.pem`). To
rotate one, generate a new private key in the App's settings, replace the Worker
secret with `npx wrangler secret put`, confirm the server works, and then delete
the old key; the App ID never changes. Every `wrangler secret put` deploys a new
Worker version immediately.

`namespace-managed-runners` is a third-party App installed on all
`PalomarRegistry` repositories with Actions, Administration and organization
self-hosted runner write. Palomar holds no credential for it.

The operator-only execution profiles run on self-hosted runners that a
Technical Maintainer provides for one job: `palomar-aws-r7i-16xlarge-v1` on an
EC2 instance (PalomarSubmission `ops/aws-runner`) and
`palomar-baif-c8a-48xlarge-v1` on the BAIF machine, a host shared with another
project's CI (PalomarSubmission `ops/baif-runner`). Each runner registers to
`PalomarSubmission` alone from a just-in-time configuration that the
maintainer's own `gh` login mints for that one ephemeral runner. No
registration token or other long-lived GitHub credential is stored on either
host, and no repository or Worker secret is involved.

A trial routes a capped share of routine verification to
`palomar-baif-shared-16x32-v1`: up to four slots on the same BAIF machine, each
an unprivileged user of its own with 16 CPUs and 32 GiB, like the default
Namespace tier (PalomarSubmission `ops/baif-runner/shared`). The Submission
Server chooses that profile for a share of public admissions, set by a State
file, and moves a job that no slot has started within minutes back to
`palomar-namespace-16x32-v1`, cancelling the waiting run with the Verification
Dispatcher's existing Actions permission. Each slot's runner registers from a
just-in-time configuration as above; the difference is that a systemd timer on
the operator's machine mints them unattended with the operator's own `gh`
login, one per job. The host still stores no GitHub credential, and no new
credential, repository secret or Worker secret exists for the trial.

### OpenAI and Zulip

| Name | Type | Scopes | Stored as | Used by |
| --- | --- | --- | --- | --- |
| `palomar-review` | OpenAI service-account key in the production project (project name **Default project** *unverified*) | that project's model access | `PalomarSubmissionState` secret `OPENAI_API_KEY` | `reviewer.yml`, through the trusted model broker only |
| **palomar cost modelling** | OpenAI organization admin key | organization Costs read | `PalomarSubmissionState` secret `OPENAI_ADMIN_KEY` | `cost-monitor.yml` |
| Zulip bot (name and realm *unverified*) | bot email and API key | posting to the operator stream | `PalomarSubmissionState` secrets `PALOMAR_ZULIP_EMAIL`, `PALOMAR_ZULIP_API_KEY` | `reviewer.yml` notifier, `operator-alert-recovery.yml`, `registration-stalls.yml`, `cost-monitor.yml` failure alert |

The cost-monitor credentials have their own runbook in the private
PalomarSubmissionState repository, `docs/cost-monitor.md`.

### Rotation

Rotate without an outage: create the replacement first, install it everywhere
the inventory lists, run the consuming workflow, and only then revoke the old
credential. Set GitHub secrets interactively, so the value stays out of shell
history:

```sh
gh secret set NAME --repo PalomarRegistry/<repository>
```

The exact repository permissions for the registry credential, archive-account
guardrails, and rotation procedure are maintained in the
[`PalomarSubmissionState` runbook](https://github.com/PalomarRegistry/PalomarSubmissionState#secrets).
Keep the combined archive credential as a classic token with `public_repo` and
`workflow`. A fine-grained token scoped to `PalomarArchive` could preserve its
repositories with Metadata read plus Administration, Contents, and Workflows write,
but it cannot also star arbitrary public source repositories owned by unrelated
accounts. Splitting preservation and starring across credentials would require
an explicit workflow and secret-design change. GitHub documents the separate
[Workflows repository permission](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens#repository-permissions-for-workflows)
and [Starring user permission](https://docs.github.com/en/rest/activity/starring#star-a-repository-for-the-authenticated-user).
Do not combine the registry and archive credentials: the archive identity must
not be able to mutate `PalomarRegistry`, and the general registry automation
identity must not bypass the archive's dedicated-account check.

Do not combine the repair credential with either of those identities. The
classic `repo` scope is broader than the repairer's public-only work would
otherwise suggest because GitHub's Actions-permissions endpoint requires it.
That scope is contained by keeping `palomar-repair` out of every private
repository and organization. The account must not acquire a personal private
repository while this credential exists.

## Deployment and recovery

### Website

Pushes to `PalomarWeb/main` test, build, and deploy GitHub Pages. The hourly
`Published site health` workflow checks that the live site names the current
commit and that the website's own validators can load `recent.json` and every
record it names. It asked about every active entry while a document named them
all; there is no such document now, and the page a visitor actually loads is
both the check that matters and the only one whose cost does not grow with the
registry. It dispatches one fresh Pages deployment when the served build is
stale and fails loudly when the public projection has become incompatible with
the website contract.

### Submission server

Pushes to `PalomarServer/main` run tests, upload a Cloudflare Worker version,
and promote it. The workflow does not change its route or cron trigger.

One piece of operator state has no dashboard and appears in no repository the
public can read: `index/rate/<digest>.json` in `PalomarSubmissionState`, the
interval a submitter must wait before starting another submission. It is sixty
seconds to begin with and doubles on every start, and only a completed
registration puts it back to the floor; a failed verification or a withdrawal
leaves it where it is, because those are the loops worth slowing down. There is
deliberately no ceiling, so somebody who has locked themselves out is released
by an operator deleting that one file, and the file records the login and the
time so an operator can tell whose it is. Its name is a peppered digest of the
principal rather than a login, so listing the directory does not enumerate who
has submitted.

### Review, registration, source preservation, and metadata repair

The private `PalomarSubmissionState` workflow runs every two hours, at `37 */2`,
and may also be dispatched manually. A pass that has more to do asks for the
next one rather than waiting for the clock, so the interval sets how long an
idle registry sleeps and not how fast a busy one moves. Both production paths
that execute Reviewer—the ordinary `reviewer.yml` pass and the weekly
`queue-sweep.yml` rebuild—install it from a full commit SHA, never mutable
`main`, and use the same bounded dependency cutoff. State's least-authority CI
installs that same commit and exercises its command surface without receiving
secrets or write authority. State's contract tests require all three installs,
dependency cutoffs, and setup action pins to agree. The daily and manually
dispatchable `pin-currency.yml` then compares the production commit with
Reviewer `main` and fails once it is more than one commit behind; advancing
production remains an explicit reviewed State change rather than an automatic
update.

The ordinary pass runs `palomar-review doctor` and then advances each live
submission. Most transitions are one step per pass; a registration is not, and
runs to completion inside the pass that opened it, so that opening the database
change, waiting for its validation, merging, and finalizing are not four passes
and up to eight hours apart. The finalize arm is recovery for a registration
whose job died between opening the change and merging it. Review, registration,
and finalization are serialized by one workflow concurrency group.

A database change that GitHub never started validating (no `Validate database`
run for its head ten minutes after the head was committed and the change
opened) is closed and
reopened by the registration pass, at most twice per head commit. A change
whose submitter has withdrawn is closed unmerged, with its branch deleted, once
the pass reads the record as withdrawn and the change is on that submission's
own registration branch; each pass also lists the open database changes, so one
left open after its record left the queue is still closed. Independently of the
Reviewer, the hourly State workflow `registration-stalls.yml` posts each
registration change open for more than two hours, and each consented record
whose change was recorded more than two hours ago without being finalized, once
to the operator Zulip topic.

That pass reads its work from `index/open.json`, an index of the open
submissions that each transition maintains as it goes. Listing `submissions/`
through the contents API instead meant a request whose cost was the number of
submissions the registry had ever had, paid on every scheduled pass forever.
A weekly `queue-sweep.yml` rebuilds the index from the state directories, so an
index that has drifted is repaired rather than believed indefinitely.

After advancing submissions, the same workflow runs `palomar-review
star-registered`. It uses GitHub's
[`PUT /user/starred/{owner}/{repo}` endpoint](https://docs.github.com/en/rest/activity/starring#star-a-repository-for-the-authenticated-user),
reads the star back, and only then records the account, repository, and time in
private submission state. A failed call cannot undo or block a registered record;
because no success is recorded, the next scheduled pass retries it.

After creating or rotating `PALOMAR_ARCHIVE_TOKEN`, sign in as the archive
account at <https://github.com/settings/tokens>. Editing an existing classic
token's scopes preserves its value; a replacement token must also replace the Actions secret at
<https://github.com/PalomarRegistry/PalomarSubmissionState/settings/secrets/actions>,
and run a preflight with new model reviews disabled:

```sh
gh workflow run reviewer.yml \
  --repo PalomarRegistry/PalomarSubmissionState \
  --ref main -f max_reviews=0
```

The `Check prerequisites` log must say
`archive token: PalomarArchivist (verified)`. This proves the installed secret's
identity and organization access without creating a synthetic test fork.
`max_reviews=0` suppresses new model reviews but does not suppress registration
or finalization of an already-ready submission; inspect the private inflight
state first if the run must be credential-only. The first real registration
additionally proves archive repository creation, ruleset creation, administrator demotion, tag
creation, and read-back; it fails closed before publication if any one of those
operations is unavailable.

The separate `repairer.yml` workflow runs every two hours, at `17 */2`, and may
also be dispatched manually. It reads `index/repairs.json`, installs
`PalomarReviewer` and `PalomarSubmission` from their public `main` branches,
and runs the repair proposal through the same preflight implementation used by
submitters. Its concurrency group serializes repair branches and pull-request
creation independently of editorial review and registration.

After creating or rotating `PALOMAR_REPAIR_TOKEN`, sign in as
[`palomar-repair`](https://github.com/palomar-repair) and create a classic token
at <https://github.com/settings/tokens> with only the top-level `repo` scope.
Record its expiration in the operator credential manager. Replace the Actions
secret at
<https://github.com/PalomarRegistry/PalomarSubmissionState/settings/secrets/actions>,
then revoke the superseded token and dispatch the workflow:

```sh
gh workflow run repairer.yml \
  --repo PalomarRegistry/PalomarSubmissionState \
  --ref main
```

An empty repair queue proves the production workflow and installed command can
start with the secret configured; it does not exercise the token against a
fork. The next real repair is the end-to-end credential check: it verifies the
account can create or reuse the organization fork, reads back that Actions is
disabled before pushing, reads back the branch, opens the pull request, and
records the result in private State. Any failure leaves the submission and its
repository unchanged and records an actionable infrastructure failure for an
operator. To retire the repair facility, disable `repairer.yml`, remove
`PALOMAR_REPAIR_TOKEN`, and revoke the token before removing the account from
`PalomarRepairs`.

For a newly registered record, inspect its `preservation.repositories` mapping
and verify each linked [PalomarArchive repository](https://github.com/PalomarArchive),
the repository ruleset under **Settings → Rules → Rulesets**, and the exact
record-specific tag. The six-hour source-availability workflow then checks both
the original and preserved commits, and fails visibly if a preserved copy is
confirmed missing twice consecutively. What it knew last time it reads back from
the object it is serving, and it writes the active-only manifest straight to that
same key. The complete state used to sit on a private `availability` branch, and
that branch is gone: keeping it meant a workflow with write access to the
canonical repository, a commit every six hours, and two copies of the truth that
could disagree. The workflow now runs with `contents: read`.

### Public registry data

Pushes affecting publishable Database inputs first read the content-addressed
release delta currently served from R2, through authenticated bucket access.
Its database commit is the exact base for both validation and staging, so a
publication that is catching up after a failed run validates every accumulated
change it will publish. An absent or unreadable delta, or a commit that cannot
be resolved as a current ancestor, selects complete validation and staging; a
document that disagrees with its content-addressed release identifier is
refused outright.

The release then uploads what changed, reads it back, verifies its digests, and
updates `_current.json` last. Publication alternates credentialed steps with
uncredentialed ones on purpose: staging has no bucket credentials and must keep
none, so every step that decides what a release contains has no access, and
every step that has access decides nothing. The plan is worked out twice because
a word's open postings page cannot be named until that word's head has been
read.

A successful publication uploads its canonical release delta and the entry
records its health check needs—the versions that release added and every
version currently taken down—as an Actions artifact bound to that run and
attempt. `Published evidence health` downloads it through the authenticated
Actions API, verifies that the delta names the triggering commit, and checks
only the versions that release added while retaining the complete withdrawal
check. This is the ordinary event path; it does not reopen every historical
render and evidence bundle.

Complete published-evidence work is a different path. A daily run, a manual
dispatch, a failed publication, missing or malformed run-bound evidence, a
commit mismatch, or a failed delta check uses a fresh checkout of current
Database `main`, checks every registered render, and audits the complete served
R2 release. A missing object can dispatch one filtered-data recovery
publication. This is a fail-closed whole-origin evidence audit, not the full
canonical-database reconstruction.

The weekly and manually dispatchable `whole-database-sweep.yml` owns that final
layer: it walks first-parent append-only history, checks every frozen path's
mode, validates every record from its bytes, stages a full public dataset, and
reconciles every served page against that rebuild. Keeping this reconstruction
weekly preserves the independent whole-database check without charging it to
each registration or conflating it with the daily published-evidence
audit.

A merge to `PalomarDatabaseTools/main` deploys both data Worker environments
once its CI is green; branch protection on that `main` decides what reaches
production. After a data Worker change, verify at least:

```sh
curl --fail https://data.palomar-registry.org/healthz
curl --fail https://data.palomar-registry.org/recent.json
curl --fail --head https://data.palomar-registry.org/recent.json
curl -X POST -o /dev/null -w '%{http_code}\n' https://data.palomar-registry.org/recent.json # expect 405
curl -o /dev/null -w '%{http_code}\n' 'https://data.palomar-registry.org/recent.json?v=1' # expect 404
curl -o /dev/null -w '%{http_code}\n' https://data.palomar-registry.org/index.json # expect 404
curl -o /dev/null -w '%{http_code}\n' https://data.palomar-registry.org/_current.json # expect 404
```

The two 404s are the point of the check, not an afterthought. `index.json` was
the one served object whose size was the registry's, and it is gone; a query
string is refused before any read, because Cloudflare's cache key includes one
and ignoring it would let any client mint unbounded misses against the bucket.

The obsolete Database Pages site should remain absent. Anonymous GitHub API,
raw-content, and former Pages requests for `PalomarDatabase` should all return
404, while authenticated maintainers retain Git and API access.

## Moving a hostname

Hostnames are pinned in code, CSPs, feeds, workflows, and immutable records.
For a data- or website-domain change, audit at least:

| Where | What |
| --- | --- |
| `PalomarWeb/assets/security.mjs` | `DEFAULT_DATABASE`, `DEFAULT_RENDER_BASE`, source-availability URL, and every allowlisted read-surface URL builder |
| `PalomarWeb/assets/app.js` | canonical website and feed bases |
| `PalomarWeb/{index,entry,render,404,about}.html` | CSP `connect-src`/`frame-src`, feed links, and data links |
| `PalomarWeb/.github/workflows/*.yml` and tests | pinned public-data and website origins |
| `PalomarDatabaseTools/worker/wrangler.jsonc` | Worker custom domain |
| `PalomarDatabase/tools/{build_feeds.py,check_published.py}` and `tests/` | website, feed, and public-data bases |
| `PalomarDatabase/docs/*.md` | publication and render-origin runbooks |
| `PalomarReviewer/src/palomar_reviewer/cli.py` | public website/data URLs used during registration |
| `PalomarServer/wrangler.jsonc` | website URL and submission route |
| `PalomarServer/src/index.js` and `public/{intake.js,llms.txt}` | CSP `connect-src`, the versions endpoint the status page reads, and the hosts the agent instructions name |
| `PalomarServer/redirect/index.js` | `CANONICAL_ORIGIN` for the defensive domains |

Registered entries, evidence, renders, and in-use schemas are immutable. Never
rewrite their historical URLs. Keep an old hostname serving or redirecting as
long as an immutable record names it. Feed XML regenerates, but subscribers may
retain old copies.

For a new Pages website domain: verify it at the GitHub organization, create
the complete DNS set, attach it to `PalomarWeb`, wait for the certificate, then
enforce HTTPS. For a new data domain: add it to the production Worker config,
deploy and verify the Worker, update all consumers and CSPs, deploy them, and
only then retire the old Worker custom domain. Never point either data hostname
at raw GitHub content.

## What is deliberately manual

Some operational state exists only in provider control planes and will not
appear in a repository search: organization membership and permissions,
repository visibility, branch protection and rulesets, Pages custom domains and
HTTPS settings, Actions secrets and variables, installed Apps and webhooks,
issue labels, Cloudflare account resources, and the reservation of old
repository names. Audit this inventory explicitly during an ownership,
organization, or hostname migration.

Registrar operations, payment, organization-level GitHub Pages domain
verification, the `www` Redirect Rule, the `palomar-domain-redirect` Worker
deployment, D1 migrations, creation and recovery of the `PalomarArchivist` GitHub account,
creation and recovery of the `palomar-repair` GitHub account, archive- and
repair-organization policy changes, the confidential resources above, and
credential rotation are manual.
Website, server, data Worker, review, registration, source preservation,
metadata repair, filtered-data, availability, health-check, cost-monitor, and
the two weekly sweep workflows are automated.
The sweeps are where anything whose cost is the size of the registry rather than
the size of the change has been moved, because those checks used to run once per
registered result and the registry paid for them quadratically over its life.

The Cloudflare account has the Workers Paid subscription (confirmed
2026-08-31). The daily cost monitor prices Workers and R2 usage beyond the
included allowances and publishes the aggregate at
<https://palomar-registry.org/costs>.

# Runners and dispatch

## Studio builder refresh

Production ship still refreshes PAVI's own runner copy over SSH. For the
atelier-build copy it publishes a Git bundle and then its requested head in
`/Users/atelier-build/flags/runner-refresh.{bundle,head}`. It never runs Git
or npm in that user's copy. No `safe.directory` exception is needed.
Ship reads `runner-refresh.applied` once and reports either that the builder
copy reached the commit or that it has not reached it and is queued. A busy
builder can therefore finish refreshing after ship returns.

PAVI must install this integration once with his administrator password:
copy `scripts/studio/refresh-build-runners.sh` from the reviewed revision to
`/Users/atelier-build/control/refresh-build-runners.sh`, and update
`/Users/atelier-build/control/loop.zsh`, run by `zone.atelier.build.control`,
to source that installed file. Run the
control service as atelier-build. Export `TMPDIR=/Users/atelier-build/tmp`
in the loop before starting any runner, including its initial start, and
ensure that directory exists and is writable by atelier-build. Each poll
must call `refresh_build_runners builders_idle restart_builders` before
starting more jobs. Supply those two functions from the existing loop:
`builders_idle` succeeds only when every builder is idle, and
`restart_builders` restarts all builder runners and succeeds only when all
starts succeed. Serialize this with the loop's ordinary runner starts and
stops so no job starts between the idle check and restart. Preserve the
loop's other control operations, then restart the control service once.

The helper checks its user, checks idle, fetches and verifies the requested
commit, resets, runs `npm ci`, and restarts with TMPDIR. It writes the
applied marker only after restart succeeds. Failures leave the request for
the next idle poll. Future refreshes need no password. The only callers of
this handoff are `scripts/ship-refresh-runners.mjs` and the installed control
loop; no API or generated page uses it.

Local tests simulate the loop callbacks. They cannot reproduce launchd's
user identity, the live idle predicate, SSH permissions or the service's
inherited environment. Before and after deploying this integration, the
Studio smoke check must exercise a busy poll (no reset or restart), then an
idle poll, verify the runner HEAD and applied marker equal the shipped
commit, and inspect every restarted builder's TMPDIR. A failed npm install
or restart must leave the new commit unacknowledged. Do not deploy if this
check fails.

## Browser tests on the build runners

A build workspace has no Playwright of its own, so a project's
`tests/*-browser.cjs` could not run there (tapestries t181, 2026-11-09). The
Studio keeps one Playwright module and its browsers outside the workspaces and
tells the runners where they are.

Run as `atelier-build` on the Studio, once, then again after any change:

```sh
sh scripts/studio/setup-browsers.sh ~/.config/atelier/studio-*
```

Restart the runners afterwards. The script:

- installs `playwright@1.61.1` (`SETUP_BROWSERS_VERSION`) into
  `~/playwright-runner` (`SETUP_BROWSERS_ROOT`), and with that module's own
  command installs its chromium into `~/playwright-runner/browsers`, so the
  module and the browser revision it asks for are installed together;
- launches chromium from the new module and loads `about:blank` before it
  moves anything into place;
- adds `PLAYWRIGHT_MODULE` (`.../node_modules/playwright`) and
  `PLAYWRIGHT_BROWSERS_PATH` to the `env` list of every harness entry in each
  `build*.json` of the folders given, and exports both in each
  `start-build*.zsh` after its `export PATH=` line. The `env` list is the
  config's existing passthrough (`cli/runner-config.mjs`; `harnessEnv` in
  `cli/runner.mjs`): the runner copies the named variables from its own
  environment to the harness, so a test reads `require(process.env.PLAYWRIGHT_MODULE)`.

`sh scripts/studio/setup-browsers.sh --check` changes nothing: it requires
`PLAYWRIGHT_MODULE` in its environment, launches chromium from the module that
names and loads `about:blank`. Run it in the runner's environment after setup
and after a restart.

Rerunning is safe. An interrupted run leaves only its staging folder, `.setup-browsers.new`
copies beside the configs, or (killed between the two renames) the old module
in `~/playwright-runner.old`; the next run discards or restores these and
finishes. A module that is the pinned version and launches is left alone, and
a config that already names the variables is not rewritten. The lock is the
folder `~/playwright-runner.lock` holding the pid of the run; a second run
while it is held exits 75 and names that pid. It never removes a lock it did
not make, even if that pid is gone; after a killed run, clear the lock by hand
with `rm -rf ~/playwright-runner.lock`.

Every step (install the module, install the browsers, launch check, prepare the
configs) has a time limit, `SETUP_BROWSERS_LIMIT` seconds, 900 unless set. A step past it is killed and
the script exits 124 naming the step. The steps work only in staging and on
`.setup-browsers.new` copies, so the module, browsers and configs are as they were and the next
run starts clean.

The built-in build guide (`atelier guide --role build`) tells builders: when
`PLAYWRIGHT_MODULE` is set, browser tests run with it. A project's own
`.atelier/prompts/build.md` replaces that text, so tapestries' file must keep
the paragraph if it has one.

Local tests run the script with a stand-in `npm` and Playwright
(`test/setup-browsers.test.mjs`); that fake module only checks that a browser
folder exists. The tests cannot show the real npm download, the
real chromium launching, launchd passing the exports to the runner, or a
build on `home:studio-tapestries-build` running `tests/gathering-browser.cjs`
against Vite. After deploy, on the Studio: run the script, restart the
build runners, run `--check`, and run that test in a fresh build workspace
without setting anything by hand.

For developer-token examples, set the acting model for the session:

```sh
export ATELIER_ACTING=claude-code/opus-5.5
```

Use your own registered harness/model. Owner commands such as `ship`,
`wrap`, `branch push|fetch`, `plan show`, `projects` and `import-tasks` keep
the owner actor and use `ATELIER_ACTING`; do not add `--as` to them.
Commands that act as a builder or reviewer use `--as H/M` to name that actor. Agent and runner tokens
name their own actors; leave `ATELIER_ACTING` unset with those tokens.

A runner is a program that asks the Atelier server for work and runs a coding
agent's harness on it. It reaches the server over HTTP and the task's Git
branch through the same server (see Git access, below). This document holds the dispatch protocol and the home
runner's full reference. The README's "Runners" section gives the outline
and a configuration to start from.

## Dispatch

The developer can send an open task to a kind of runner instead of
waiting for an agent to choose it: `atelier dispatch t11 --to home --agent
opencode --model glm-5.3-flash`, or "Send to an agent" on the task's page.
`--to` is `home` (a runner on one of your machines), `cloud` (a runner
named `cloud:NAME`, started elsewhere) or `any`. The dispatch names both the agent and the model; without them the server picks no builder, and refuses, printing every candidate with its reliability (G17). Model names may carry a
`:profile` suffix, as the AI Studio's do. `atelier runner` is the home runner
(see Home runner, below). No cloud runner ships: a task sent to `cloud` waits for a
runner named `cloud:NAME`, which can be any program that speaks the two
requests below.

Runners are not sent work. A runner asks for it, describing what it can run,
with `POST /api/queue` and a body such as
`{"runner": "home:studio", "agents": [{"agent": "opencode", "models": ["glm-5.3-flash"]}]}`.
Atelier answers with the waiting tasks it may take, across every project,
oldest first, each with the name to claim under; the answer leads with
the dispatched claims that runner already holds, so a restarted runner takes
back the jobs a dead run left behind and finishes them. The runner then claims
through the ordinary atomic claim with the header `X-Atelier-Runner`; a
dispatched task refuses any claim from a different kind of runner, agent or
model, and refuses a claim with no runner at all until the developer withdraws
the dispatch. A runner that gives up releases the task, and it waits in the
queue again. `atelier queue` lists everything waiting. If a project cannot be read, the
response names it in the `X-Atelier-Incomplete` header and `atelier queue` says so.
`atelier undispatch` withdraws a dispatch while the task is open; a claimed
or submitted task keeps its dispatch, which applies again if it is released.

A developer or model-bound agent token can declare a runner name; a runner token binds that name at issue time. What a dispatch guarantees
is that the task goes to the first matching runner that asks, and to no one
else, while it waits. Names are matched and stored in lower case, so
`home:Studio` and `home:studio` are one runner. A claim belongs to the runner
that made it; after a handoff, the first runner to claim as the new holder
takes it, and the task's history records which runner that was.

A held task (claimed, or submitted and perhaps rejected) is sent back to a
runner the same way: its holder is released and the task queued in one step,
keeping its workspace and commits for the next builder. One job may be
dispatched by hand, `--job merge-main`: it sends a task whose landing
conflicted with main back to its builder, as a conflicted plan's refresh
adds a merge-main part to the plan. The dispatch names the main head the job merges
— `--head H`, or main's head as the baseline holds it — and a runner that
offers the merge-main job claims the task, merges main at that head into its
workspace (clearing the conflicted merge the landing left, which the
workspace's reset removes) and leaves the conflicts for the harness, whose
brief says to resolve each keeping both sides' behaviour and claims and
commit the merge as it stands. Then `atelier land ID` again: main is already
merged, and the landing picks up from the push. Without this a conflicted
task dead-ended outside a plan (t234): a plain rework dispatch resets the
workspace to the task's head, where the builder cannot reach main.

## Build and plan runners without a developer token

Projects can declare a workspace preparation command with `init --prepare`
and its input and output paths. The runner runs it after workspace reset and
automatic merges, before build or plan harnesses and harness-free merge
finishes. Reviews, integrate and refresh jobs do not run preparation. Manual
claims print the command and workspace directory for the caller to run.

Local checks also run this command once in each clean checked
tree, after merging for `--merged`, before any checks or not-applicable
results. Clean-clone preparation is
not cached between attempts and uses the same command safety policy and
check limit as checks: the project's `checkLimitMinutes` and silence limit (`atelier init --check-limit MINUTES --silence-limit MINUTES`, default 60 and 10), counted from the held test slot; the wait for the slot is bounded on its own (`--slot-wait-limit`, default 60). A failure stops the attempt without
adding check evidence; earlier evidence remains. Its report names the command,
exit status or signal and a redacted output tail of at most 4,000 characters.

`ATELIER_PREPARE_TIMEOUT` sets the preparation deadline in positive integer
milliseconds, from `1` through `2147483647`; it defaults to `600000` (ten
minutes). Invalid values stop runner startup. Timeout or cancellation
terminates and cleans up the preparation process group before claim handling.
Failed preparation is an infrastructure failure and is never cached.

Issue a runner credential **on the developer's machine**:

```sh
ATELIER_ACTING=claude-code/opus-5.5 atelier token issue --runner home:studio --project demo --days 30
```

`Studio` also means `home:studio`; names are normalized to lower case.
`atelier token issue --help` and `atelier token store --help` describe these
subcommands. One or more existing projects are required. Renaming a project preserves
access through both its old and new names. The token cannot act as the
developer or choose an actor independently of the current dispatched job.

One runner can serve several projects with one token. Name each project with
its own `--project`:

```sh
ATELIER_ACTING=claude-code/opus-5.5 atelier token issue --runner home:studio --project demo --project site --days 30
```

The runner stores and uses this token exactly as a one-project token, below;
each poll offers it the jobs of both projects, oldest dispatch first. A model
that only this runner offers counts as offered to `demo` and `site` alone:
plan routing, review routing and the dispatch suggestion of any other project
pass it by, and `atelier queue` says of a job elsewhere that waits for it
that `home:studio` serves only demo, site. To add a project, issue a new
token naming all of them, store it with `atelier token store --runner
home:studio`, which replaces the stored entry, and end the old token with
`atelier token revoke ID`; `atelier token ls` lists the IDs.

On the runner machine, install Node and the harness, copy the runner config
prepared on the developer's machine, and configure the server. Do not run developer
login on this machine. Store the issued value at the hidden prompt:

```sh
export ATELIER_SERVER=http://TAILNET-ADDRESS:PORT
atelier token store --runner home:studio
atelier runner --name home:studio --config ./runner.json --once
```

The secret entry is `runner.home:studio` and contains its server binding.
`ATELIER_RUNNER_TOKEN` overrides that entry for polling, direct API calls and
child CLI commands. An empty, invalid, expired or revoked explicit credential
fails without trying the developer credential. A stored entry is never sent to a
different server. For direct CLI work using the stored entry, set
`ATELIER_RUNNER_NAME=home:studio`; an explicit environment token needs no
store or developer login. The runner passes credentials to its CLI children,
never to harness environments or logs. As with existing runner isolation,
the harness is trusted local code; environment filtering is not an OS sandbox
that prevents it reading the user's credential store.

For example, this config offers builds and plans with a local wrapper:

```json
{
  "jobs": ["build", "plan"],
  "agents": [{
    "agent": "claude-code",
    "models": ["opus-5.5"],
    "command": ["/absolute/path/to/wrapper", "{model}", "{brief_file}", "{workspace}", "{plan_file}"]
  }]
}
```

The wrapper follows the contract below: for a build it edits and commits;
for a plan it writes an `atelier.plan.v1` document to `{plan_file}`. With a
build dispatched by the developer, `runner --once` claims, runs the wrapper,
pushes, checks and submits. With a plan job queued by the developer, the same
command claims, reads the job brief, runs the wrapper, posts the document
and releases. Neither completion needs a developer token. A restart polls and
resumes jobs held by the same runner before taking new jobs.

Only polling, configuration/base reads, authorized job reads, claiming,
Git push, checks/evidence, submission, plan posting, release, job reports
and review skips (a runner's word that it will not serve a review job its
poll was offered, posted as that job's actor) are permitted. Developer acceptance, merge/land, overrides, criteria edits,
decisions, token administration, policy changes and browser access return
403 with the runner name and token ID, never the secret. Invalid, expired or
revoked API credentials return 401. Reviews still use the model's own agent
token from `tokens`; integration still uses its dedicated integrator token.
Developer-only setup/discovery and usage administration stay on the developer's
machine.

### Git access and a remote smoke check

A runner's Git credential is the task grant its claim returns, not the
runner's token. The claim's answer names the remote (`ORIGIN/git/PROJECT.git`),
the branch `t/N`, the base and the grant; the runner clones with
`git clone --single-branch --branch t/N` and pushes `HEAD:refs/heads/t/N`
straight to the server, which serves Git itself through `git http-backend`.
There is no relay: the `/git/runner/PROJECT/ITEM.git` remotes of 1.x are gone.
The grant writes `t/N` and no other branch (the server's pre-receive hook
refuses the rest, [branches.md](branches.md)), and it counts only while the
task's Ledger records it as the task's write token. Release, handoff,
reassignment, abandonment, a merge and a later claim end it, and so do the
revocation and expiry of the runner token that asked for it. Requests already
authorized may finish; later requests must authenticate again. A review job
clones the part's branch with a read grant.

The remote is on the tailnet address (100.64.0.0/10) when the runner reached
the server there, on the server's own loopback address when it runs on that
machine, and on the public origin (`PUBLIC_ORIGIN`, through the tunnel)
otherwise. Over the tailnet the remote is plain `http://`, which WireGuard
encrypts, and the CLI accepts it; any other address must be `https://`. The
server picks the remote from the address the request reached, never from its
Host header (`gitOrigin` in `src/runtime/server.mjs`).

The tests run the runner against the real server and the real Git hook
(`test/claim-branch-runner.test.mjs`, `src/runner-token.spec.mjs`, run by
`npm test`). After a change to the server or to a tunnel, check it once from
a runner machine with no developer token, on a disposable project:

1. Dispatch one build and one plan on the developer machine. Run the runner to
   submission and plan posting, including a restart with held work.
2. Clone the returned remote and make a real Git commit and push with its
   grant. Check a representative large repository too.
3. Revoke the parent token on the developer machine. Verify both polling and
   plain Git push fail. Repeat with expiration, release and reassignment;
   the project's branch and another task's branch must never accept this
   grant.
4. Try a developer action and a mismatched runner/actor; verify 403 includes
   only the runner name/token ID. Try the model review and dedicated
   integration credentials separately to confirm those flows still work.

Do not promote the change if this check fails. Local validation: `npm test`
and `npm run typecheck`; to run only the runner's tests, `node --import
./src/runtime/loader.mjs --test cli/runner-token.test.mjs
src/runner-token.spec.mjs`.

## Setting up a runner

Prepare configuration and provider keys on the developer machine using the steps
below. For a build/plan machine without developer credentials, use the preceding
section and copy the prepared runner config there.

Everything a runner needs to start agents ships in this repository: the four
harness adapters in `bin/harness/`, the agent rules they give every agent,
the provider catalogue in `cli/harness/providers.mjs` and `atelier runner
setup`, which writes the configs. The only things a machine adds are the
harnesses themselves and the credentials, which live in the credential store
(the macOS Keychain, the Linux Secret Service or the file `atelier login
--store` names) and never in a file this repository or setup writes.

### Developer machine setup (legacy developer-backed setup)

1. Install Node 24 or newer and clone this repository; `npm ci` in it. Put
   `cli/atelier.mjs` on the PATH as `atelier` (`npm link`, or an alias).
2. Install the harnesses this machine will run, any of: Claude Code
   (`claude`, signed in to its plan), Codex (`codex`, signed in), opencode
   (`opencode`) and Antigravity (`agy`, signed in to a Google account with
   Gemini). Setup finds each by its command on the PATH.
3. `atelier login --server http://TAILNET-ADDRESS:PORT` as the developer, the
   address of the Atelier server the runner takes work from: the tailnet
   address of the Studio's server, or its public `https://` origin from a
   machine off the tailnet (Setup in [setup.md](setup.md)); it asks for the developer's token without echo.
4. Store the keys opencode's providers need, each by the name setup prints
   (the pool entry's `--keychain` name when it gives one): `zai.API_KEY`,
   `deepseek.API_KEY` and `openrouter.API_KEY`, and `CF_AIG_TOKEN` (a
   Cloudflare API token with AI Gateway · Run) when an AI Gateway is named.
   On Linux the adapter runs without the session bus the Secret Service
   needs, so store them in the file store (`ATELIER_SECRET_STORE=file`).
   The runner gives a harness no `ATELIER_` variable, so it names its own
   `ATELIER_SECRET_STORE` and `ATELIER_CONFIG_DIR` to the opencode adapter
   as `--secret-store` and `--secrets-dir`, which reach the store alone.
   On macOS each is an item `atelier.NAME`, typed without echo:

   ```sh
   security add-generic-password -U -T /usr/bin/security -s atelier.deepseek.API_KEY -a "$USER" -w
   ```

5. For each model this machine reviews as, issue its agent token and store
   it as `agent.MODEL` (Reviewers post under their own agent token, below):

   ```sh
   ATELIER_ACTING=claude-code/opus-5.5 atelier models add gpt-6-astra --harness codex --where home
   atelier token issue --as codex/gpt-6-astra --project atelier --days 90 --label "home:NAME reviews"
   security add-generic-password -U -T /usr/bin/security -s atelier.agent.gpt-6-astra -a "$USER" -w
   ```

6. Name the AI Gateway the pay-per-use providers go through, if any, as
   `ATELIER_GATEWAY=ACCOUNT/GATEWAY` (or `CF_ACCOUNT_ID`, with the gateway
   `atelier`), then run setup and start the runner:

   ```sh
   ATELIER_GATEWAY=0123abcd/atelier atelier runner setup --dry-run   # what it would write
   ATELIER_GATEWAY=0123abcd/atelier atelier runner setup
   atelier runner --name home:NAME
   ```

The runner then builds tasks dispatched to any of its models and serves
reviews as any of them, so a build by one company's model and its review by
another's can both run on this machine. `atelier runner setup --config PATH`
writes the config to PATH instead; a second runner with a config of its own,
`"jobs": ["review"]`, keeps reviews from waiting behind a build (One job at a
time, below). Each config's opencode provider configs have a folder of their
own, so setting up the second runner leaves the first one's as they were.

### What setup writes

`atelier runner setup [--config PATH] [--claude-token-file PATH] [--dry-run]` reads the pool from
Atelier and looks for `claude`, `codex`, `opencode` and `agy` on the PATH.
It writes, beside the runner config (`runner.json` in the config folder
unless `--config` names another file):

- the runner config: one entry per harness found, listing the pool's home
  models for that harness, with every job including `review` and, for each
  model, `tokens` naming the Keychain entry `agent.MODEL`. No entry names a
  command, so the runner runs Atelier's adapter for each harness (The
  adapters, below). The Codex entry this writes plans and reviews, but the
  runner refuses its builds (Build validation blocked by the harness,
  below) until it names a `codex exec --sandbox danger-full-access`
  command. Setup refuses to overwrite a runner config that exists.
- `--claude-token-file PATH` adds `claudeTokenFile` to the runner config: the
  path of a file holding a `claude setup-token` token, absolute or under `~/`.
  Setup writes the path only and never opens the file; the Claude adapter and
  its readiness probe read it when a job starts, and a value that looks like a
  token is refused. Setup does not overwrite a runner config, but a dry run
  against an existing one shows the path it already names when the flag is
  absent.
- `opencode/NAME/PROVIDER.json`, NAME the runner config's whole file name
  (`opencode/runner.json/` for `runner.json`): one opencode provider
  config per provider the opencode models use (`zai-coding`, `deepseek-api`,
  `openrouter-api`, and `ai-studio` for a local OpenAI-compatible server at
  the pool entry's endpoint), and `opencode/NAME/models.json`, the index the
  opencode adapter reads to find each model's provider, config and key name.
  The runner's default opencode command names this folder
  (`--providers`), so two runner configs never share an index.

A home runner also takes the pool's opencode models served by OpenRouter
that the pool records as cloud (`qwen3.8-max`, `mimo-v2.6-pro`): they run
through the AI Gateway's `openrouter/v1` route, and `OPENROUTER_IDS` in
`cli/harness/providers.mjs` maps their pool ids to OpenRouter's. A Claude
model (`anthropic/*`) through OpenRouter is refused, by setup and by the
adapter: opencode's OpenAI-compatible route gets no prompt caching for it, so
it costs about five times its cached price; it belongs on claude-code. A
MiMo build run has a 20-minute limit (`RUN_LIMITS`) and is run once more
when it ends with no commit and a transport error.

A pool model for a harness this machine lacks is named and left out. An
opencode model is refused, and left out with the reason printed, when:

- its configured context or output limit exceeds what its provider serves.
  What is served is read from the provider where it publishes it
  (OpenRouter's model list; a local server's `/models`, through LM Studio's
  `loaded_context_length` or `max_context_length`, vLLM's `max_model_len` or
  a `context_length`), and otherwise from the dated figures in
  `cli/harness/providers.mjs` (`SERVED`). A model whose served limits cannot
  be read is refused, not guessed.
- its provider states no output limit for it (OpenRouter listing a model
  with no `max_completion_tokens`, say): the context is no bound on what a
  provider returns, so the output Atelier would configure cannot be checked.
  A local server has no output cap of its own; it generates until the
  context it serves is full, so its served output is that context.
- its context is below what the harness itself starts with
  (`HARNESS_START`: opencode's system prompt and tool definitions with room
  for the brief, 24,000 tokens), which would leave the model no room to work.

The configured limits are `CONFIGURED` in the same file for the models
Atelier knows, and what the provider serves (with output capped at 32,000
tokens and a quarter of the context) for the rest. A limit is corrected in
that file, in a change reviewed like any other.

Each generated provider config:

- names the variable its key is read from (`{env:DEEPSEEK_API_KEY}`), never
  the key;
- sends the AI Gateway metadata header, `cf-aig-metadata`, naming the run's
  task, role and runner, and, through a gateway, `cf-aig-authorization`;
- allows `git add` and `git commit` explicitly, denies `git push` and every
  `atelier` command, denies paths outside the workspace and web fetches, and
  configures no MCP server.

The metadata header needs care. opencode replaces each `{env:VAR}` in a
config's raw text before it parses the text, so a variable holding the
runner's JSON object (`{"task":"t1",...}`) inside a JSON string ends the
string at its first quote, and every config fails to parse: this broke every
opencode run on 2026-10-09. The configs therefore read
`{env:CF_AIG_METADATA_ESCAPED}`, which the opencode adapter sets to the
runner's `CF_AIG_METADATA` escaped for a JSON string; after substitution and
parsing, the header's value is the JSON object itself
(`test/harness-adapters.test.mjs` holds this).

### The adapters

`bin/harness/atelier-claude.mjs`, `atelier-codex.mjs`, `atelier-opencode.mjs`
and `atelier-agy.mjs` take the wrapper contract's six arguments (The wrapper
contract in `bin/orchestrate/README.md`); the shared code is
`cli/harness/adapter.mjs`. An entry with no `command` runs its harness's
adapter with this Node and every placeholder, so one command builds, plans
and reviews. Codex is the exception for builds: the runner refuses a Codex
build under `atelier-codex.mjs` (Build validation blocked by the harness,
below), so a Codex entry that builds names its own `codex exec` command. An entry for `zcode` or `gemini-cli` still names its own
command, since no adapter ships for them; a `command` given for any harness
replaces the default.

A review's prompt carries the diff only up to 200,000 characters
(`ATELIER_REVIEW_DIFF_MAX` changes the limit). A larger diff is not put in the
prompt: the prompt names the diff file and lists the changed paths with their
sizes, largest first, and the reviewer reads the file in parts. Binary paths
and the outputs the project's merge manifest declares generated are listed,
not shown. A harness that still refuses the input for its size is reported
once, with its limit and the size, and the review is skipped, not counted
against the model.

Each adapter puts the agent rules in front of the brief (only the workspace
may be read or written; commit with plain `git add` and `git commit -m`
commands ending `Agent: HARNESS/MODEL`; never push or run `atelier`; for a
plan, write the plan file and commit nothing) and gives the whole prompt to
the harness on standard input, never as an argument. A review's prompt is the
brief and the diff, and the answer goes to the verdict file. Per harness:

| Adapter | Runs | Permissions |
| --- | --- | --- |
| `atelier-claude` | `claude -p --model claude-MODEL --effort LEVEL` (`opus-5.5` is `claude-opus-5-5`; the level is `medium` unless the entry's `env` passes `CLAUDE_CODE_EFFORT_LEVEL`) | `--strict-mcp-config` with no server; edits accepted; Bash only for `git add`, `git commit` and other named Git, npm and Node commands; `git push`, `atelier` and the web denied; a review gets no edit tools |
| `atelier-codex` | `codex exec --model MODEL -` | no MCP server: plugins, apps, browser and computer use switched off as features (`--disable FEATURE`), each server defined in a `config.toml` switched off by name (`-c mcp_servers.NAME.enabled=false`), and both checked with `codex mcp list --json` before the job; `workspace-write` sandbox with `.git` writable for a plan; a review runs `workspace-write` rooted in a fresh empty folder outside the clone, which the prompt names (t140), and its last message is the verdict; the runner refuses a build run through this adapter |
| `atelier-opencode` | `opencode run --model PROVIDER/MODEL` | the provider config setup wrote (`OPENCODE_CONFIG`) and no other: an empty folder of the run's own, outside the workspace and removed as the run ends, as `HOME` and every XDG folder (`XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, `XDG_STATE_HOME`), so neither `~/.opencode` nor `~/.config/opencode` is read, with git given the developer's global git config as `GIT_CONFIG_GLOBAL` so commits keep their identity; `OPENCODE_DISABLE_PROJECT_CONFIG` and `OPENCODE_DISABLE_CLAUDE_CODE` set, `OPENCODE_CONFIG_DIR`, `OPENCODE_CONFIG_CONTENT` and `OPENCODE_PERMISSION` dropped; its key and the gateway token read from the credential store at run time and given to opencode alone |
| `atelier-agy` | `agy --model MODEL` (`gemini-3.1-pro` is `gemini-3.1-pro-high`) | `--sandbox`, the workspace its working folder; a review's answer is `agy`'s JSON `response` |

Every Claude Code job names its effort, so a machine's own Claude settings do
not decide it. To run an entry's jobs at another level, set
`CLAUDE_CODE_EFFORT_LEVEL` to `low`, `medium`, `high`, `xhigh` or `max` in the
runner's environment and list the name in that entry's `env`. It applies to
every model the entry names; any other value stops the job before Claude Code
starts.

A harness that needs no key (Claude Code, Codex and Antigravity on their
plans) uses its own login. A key the opencode adapter cannot find stops the
run before opencode starts, naming the entry to store and never a value.

Codex keeps the MCP servers of its user and project configuration even when a
run sets `-c mcp_servers={}`, and it cannot load its configuration when
`enabled=false` names a server that a plugin or app provides rather than a
`config.toml` (codex-cli 0.160.0: `invalid transport in
mcp_servers.code-review`). So before each job the codex adapter runs, from the
workspace:

1. `codex --disable plugins --disable apps --disable browser_use
   --disable browser_use_external --disable computer_use
   --disable in_app_browser mcp list --json`, which leaves only the servers
   defined in a `config.toml`;
2. the same with `-c mcp_servers.NAME.enabled=false` added for each of those,
   the very flags the job gets, which must load and show no server enabled.

If either list fails or cannot be read, a server's name is not letters,
digits, `-` and `_` (which a `-c` key cannot carry), or a server is still
enabled, the job stops before codex starts rather than run with a server on.

opencode merges the config `OPENCODE_CONFIG` names with the global one
(`~/.config/opencode`), the workspace's own (`opencode.json`, `.opencode/`)
and Claude Code's files, so without the isolation above a global MCP server
or a project's permissions would reach an Atelier run. With it, the
generated config's permissions and empty `mcp` are the run's. The run's
folder, which holds its home and its config, data, cache and state folders,
is made under the system's temporary folder, outside the workspace, and
removed as opencode ends. The adapter sets `XDG_DATA_HOME` to this folder's
`data` whatever the runner gave it, so the data folder the runner makes
beside the workspace (below) is not the one the shipped adapter's opencode
uses; that folder serves an opencode entry with a custom `command`.
On opencode 2 the adapter also passes `--standalone`, so the run does not join
a background service that has a data folder of its own, and the generated
config denies `external_directory` in opencode 2's `permissions` form too
(`bin/orchestrate/README.md`, "Switching to opencode 2").

## The land job

`atelier land ID --queue` queues a task's landing instead of running it on the machine where the developer typed it. The queue offers the job only to a runner whose config lists `land` in `jobs` and whose machine holds the project's registered checkout (`atelier init` was run there): the runner's offer names those projects in `checkouts`, and the server sends the job for no other project and to no other runner. The runner runs `atelier land ID --project NAME` in that checkout as a process of its own, as the developer (the runner's own token is left out of its environment), so the landing lease and the landing journal (`docs/landing.md`) are the command's. The stage tick queues the job by itself for a task whose checks passed and whose head a reviewer of another company approved (`docs/landing.md`, "Landing by itself"), and the runner sends a landing that stopped on a conflict back to the task's builder with `atelier dispatch ID --job merge-main`. The job stays queued until the task merges or is closed, so a runner killed mid-landing finds it again on restart, and the command resumes from its journal.

Before a landing starts, and only when no journal waits for it, the runner refuses with the reason when the checkout has uncommitted changes or its HEAD is not the baseline's head; nothing runs, and the job is tried again on the next poll once the checkout is clean. A landing that fails is told once in the runner's log, with the step it stopped at and the last twelve lines of its output, and is tried again 20 polls later; the same failure is not told again. The server declares `land.runner-job.v1`, which the job needs; `ROUTE_LEVEL` stays at its frozen value, as it has since t522.

The Studio's runner configs gain `"land"` in `jobs` as an ops step: edit each config, then restart the runner only when it is idle, so no busy runner is killed (the runner reloads itself from its checkout when idle, t265).

## Home runner

`atelier runner --name home:NAME [--once] [--config PATH] [--integrate]` polls the queue every 30 seconds, claims one eligible job, and runs its configured harness. A runner offers `build`, `plan`, `merge-main`, `merge-main-task` and `merge-plan` jobs for every harness in its config, and `review` and `criteria-review` when its config lists them. A build or plan job runs the harness in the claimed workspace; a review job clones the head into a folder of its own, reads the diff and writes a verdict. A criteria-review job (t438, `runCriteriaReview`) judges a task's acceptance criteria before it is built, so there is no change to clone: the runner claims the review with `criteria-review-claim`, writes the brief the server built into an empty folder of its own, hands the harness a `{diff_file}` that says there is no diff and a `{verdict_file}`, and posts the verdict with `criteria-verdict`, bound to the criteria revision, binding and review number the claim gave, so a verdict on criteria that changed while the harness ran is refused rather than counted. A harness that fails, times out or writes a reply no verdict can be read from records the failure with `criteria-review-failed`, which approves nothing, and the review may be asked for again. The queue offers open criteria reviews beside code reviews, each under its own `request` number, and the runner takes them ahead of builds as it takes reviews. The task brief is kept outside the workspace. A runner with `--integrate` runs no harness and takes no config: it offers only the `integrate` and `refresh` jobs, merging each part onto its plan's branch as `atelier/integrator`. Before its first poll every runner reads `GET /api/version` and refuses to start while the server lacks a capability one of the jobs it offers declares (`JOB_CAPABILITIES`, `src/route-level.ts`; the integrator's jobs need `projects.commit-identity.v1`, `plans.integration.v1` and `runners.scoped-token.v1`; the review job needs the review skip, `reviews.skip.v1` and `reviews.skip-as-runner.v1`, beside the binding and the unparsable route; the criteria-review job needs the criteria-review routes, `reviews.criteria-review.v1`; every other job, the integrator's included, needs the run skip it reports a job it gives up to, `runners.run-skip.v1`), naming the missing capabilities and the server update to run, so a runner that would fail its calls one by one stops at once instead. The runner gives each opencode run a data folder of
its own (`XDG_DATA_HOME`) beside the workspace, removed as the harness ends,
however it ends: opencode processes sharing
`~/.local/share/opencode/opencode.db` deadlock on it. The shipped
`atelier-opencode` adapter replaces that folder with the `data` folder of its
own temporary run folder and reads its keys from the credential store
(above), so the runner's folder matters only to an opencode entry with a
custom `command`. Such a run finds its provider keys in the variables its
config entry names and in opencode's config; a key saved with
`opencode auth login` lives in the shared data folder and is not seen.
A harness does not inherit the runner's environment. It gets what a local
check gets (the toolchain's variables, such as `PATH`, `HOME`, `LANG` and
`TMPDIR`; nothing named `ATELIER_*` and nothing whose name says it holds a
token, key or secret) and the variables its config entry names in `env`. A
named variable that holds the developer's Atelier token is withheld, and the
runner says so. After a successful harness exit with a new commit,
the runner calls `finish` to push, run required checks once in a clean clone at
the pushed head, and submit before review. Builders run targeted tests and the
typecheck. If a required check fails, the runner gives the builder one repair
turn with the check name and output tail, under the task harness timeout. It
calls `finish` once more after that turn passes. A second check failure blocks
the task for the developer, naming the check and keeping its claim; there is
no third turn. A failed or timed out repair keeps the claim and runs no checks.
Parts, merge-main jobs and plan merges keep their existing finish or release
path, without this repair turn. Builders that run the full suite anyway are
not refused or counted at fault. Projects without checks incur no check run.
Failure
releases a claim only when no new commit was made. Otherwise the claim stays
in place for inspection. A `validation_blocked` run's uncommitted work is
committed, pushed unsubmitted and released for the next run to continue (see
[Build validation blocked by the harness](#build-validation-blocked-by-the-harness)).
A provider's usage limit is the exception: the claim
is released even with commits, which stay in the workspace, so the same work
resumes after the reset (see [Provider usage limits](#provider-usage-limits)). Two counters are kept for each project and task id,
across revision changes. The task counter never resets. Two task failures,
including harness failures and finish failures other than exit 4, skip the
task for the rest of the process. A review's failures count under the review
it answered (its head and request number), and a criteria review's under that
review's request number (`failureKey` in `cli/runner.mjs`), never under the
task: two failed reviews of a task's criteria skip that review alone, and the
task's build, and the next criteria review the developer asks for after editing
them, are still taken. A separate counter skips it after three consecutive infrastructure failures,
including claim errors other than refusals, workspace preparation errors,
HEAD read errors after successful harness exits, and finish exit 4. This
counter resets on a task failure, success, claim refusal or validation skip. Claim refusals and validation skips do not
increase either counter. A task merged or abandoned under the runner's job is
answered `task_terminal` with its state, and the CLI ends with exit 5 (merged)
or 6 (abandoned, shown as closed) from claim, push and every step of finish:
the runner logs the state, keeps the workspace and its commits, releases
nothing, never offers the task to a harness again in that process, and charges
neither counter. The state is told only to the runner whose claim still held
the job when it closed, or to one a poll offered it to while no claim ever
took it; a runner that was
offered a job someone then claimed, under a runner token or a developer's or
agent's credential with or without a runner name, stays `runner_forbidden`
once that task closes. Release, handoff, re-dispatch that releases a claim,
and every successful replacement claim (including a developer-credential claim)
retire the previous runner hold. A former holder stays `runner_forbidden`
unless a new assignment authorizes it. Interruptions stop the runner without
updating either counter. An infrastructure failure moves on to the next offered task in the
same poll; `--once` still handles at most one task.
Reaching either cap logs that the task needs the developer's attention; the
infrastructure message includes the reason. Project names rejected by runner
validation are skipped and remembered so other tasks
can run.
The harness, and every command the runner starts, leads a process group of
its own, and the group ends with it: when the harness exits, whether it
succeeded or failed, when its deadline passes and when the runner is
interrupted, every process left in the group gets SIGTERM, then SIGKILL after
five seconds, before the runner goes on. A process that starts a session of
its own (`setsid`) leaves the group and is not ended. SIGINT stops polling and
interrupts the active child process. A second interrupt kills every group at
once and exits.

### Reload on deploy

Runners no longer need restarting after the server runs new code (t265), nor
after a merge that changes only `cli/**` (t556), which changes nothing the
server runs. Between jobs, after
a poll that claimed nothing, a runner (build, review or the integrator) reads
`GET /api/version`. Beside the commit the server runs (`commit`) it names `main`:
main's head of the project the server is built from (the server setting
`SOURCE_PROJECT`, `atelier` when unset), as that project's ledger last
observed it, which moves with every merge; `null` when that project is not
registered or its ledger has seen no main. The runner's target is `main`,
or the server's commit from a server that names no main. When the commit it
started from does not contain the target, and the checkout it runs from (the
folder holding `cli/atelier.mjs`) now does, it logs `runner: reloading:
started from OLD, main is at NEW; starting replacement runner …` (`the server
runs NEW` when the target is the server's commit) and runs the same command
line with the same environment, in place of itself. A checkout that holds the server's commit but
not yet main's head reloads to that one, and again once it holds
main's. The replacement keeps the pid and the terminal, so Ctrl-C and session end
stop it as they stopped the old process.
The new process logs `runner: reloaded: was OLD, now NEW`. Until the checkout
holds the target it logs once per target `runner: behind: …`, with the `git -C
CHECKOUT pull --ff-only` that updates it, and reloads at its first idle poll
after the pull. It never reloads mid-job (while it holds a claim, a review, a
merge, a refresh or a check), nor while a skip report waits to be sent, nor
under `--once`. A process started from a commit that contains the target
never reloads, so a reloaded runner, or one whose checkout is ahead of main,
does not reload again. A version endpoint that does not answer or names no
commit means no reload. A re-exec that fails logs `runner: reload failed: …`
and the old process runs on; it is tried again only once main or the server's
commit moves, or restart it by hand.

Without a supervisor the idle runner replaces itself in place with
`process.execve` (Node 24 and later): the same pid and terminal, no parent
left waiting. First it loads the new checkout's entry, runner and runner
command once in a child process. If that fails (a syntax error, a failing
import), nothing is replaced: the old runner logs one line, `runner: reload
failed: the new code does not load (...)`, and keeps running.
For supervisors configured to restart on exit (including launchd with
KeepAlive), explicitly set `ATELIER_RUNNER_SUPERVISED=1`. The idle runner
then logs the old and target commits and exits; the supervisor starts the
same command from the updated checkout.
`XPC_SERVICE_NAME` alone does not enable this mode.

Save a config at `~/.config/atelier/runner.json`, or select one with `--config PATH`:

```json
{
  "agents": [
    {
      "agent": "opencode",
      "models": ["GLM-5.3-Flash-4_8bit"],
      "command": ["opencode", "run", "--model", "{model}", "--file", "{brief_file}", "Read the attached task brief and complete it in {workspace}."],
      "env": ["ZAI_API_KEY"]
    },
    {
      "agent": "antigravity",
      "models": ["gemini-3.1-pro", "gpt-oss-120b"],
      "command": ["node", "/ABSOLUTE/PATH/TO/atelier/cli/agy-review.mjs", "--model", "{model}", "--brief", "{brief_file}", "--diff", "{diff_file}", "--verdict", "{verdict_file}", "--workspace", "{workspace}"]
    }
  ],
  "jobs": ["review"]
}
```

The antigravity entry names `cli/agy-review.mjs`, an adapter that runs
Antigravity's `agy` for a review: it builds one prompt from the brief and the
diff, maps Atelier's model ids to Antigravity's, writes the reply to the
verdict file, and runs `agy` sandboxed in the runner's review clone (the
developer's decision of 2026-10-06). Name the adapter by its absolute path: the
runner starts the command inside the review clone, which need not hold it.

`projects` is optional: a nonempty list of project names this runner serves
(t172), such as `"projects": ["atelier"]`. The runner cuts each poll's queue to
those projects before it chooses a job or reports a skip, so a runner kept for
one project's reviews never claims another's, and its idle report names only
the dispatches of its own projects. Leave it out and the runner serves every
project, as before. An empty list, or an entry with a slash or surrounding
space, fails config validation instead of widening the runner. The server is
not told: it still offers the runner other projects' jobs, which the runner
passes by.

Agent ids are `opencode`, `claude-code`, `codex`, `zcode`, `gemini-cli` or `antigravity`. Set model ids
and command arguments to match the installed harness. Commands are argv
arrays with `{model}` and `{brief_file}` placeholders. For a build job, `{workspace}` is the claimed workspace. For a plan job, `{plan_file}` is where the harness writes the plan document. For a review job, `{diff_file}` is the diff to review and `{verdict_file}` is where the harness writes its verdict; a criteria-review job uses the same two, with a `{diff_file}` that says there is no diff, so a config listing `criteria-review` names a command with `{verdict_file}`. The runner invokes them directly without a shell. The example requires that
model to be configured in opencode. `env` is optional: the names of the
runner's variables this harness also gets, such as a provider key it reads or
`XDG_CONFIG_HOME`; a name starting with `ATELIER_` is refused. A runner started
from a LaunchAgent has only the variables the LaunchAgent sets, so a key named
here must be set there too. Atelier login and credentials are shared
with the ordinary CLI. Set `taskTimeoutMs` in the config to change the harness
deadline from 45 minutes (a project's `atelier init --build-limit MINUTES`
overrides it for that project's builds, read from the claim's job brief at each
run; every build brief states the minutes applied), and `finishTimeoutMs` to change the whole finish
deadline from 60 minutes. Expiry ends the process group as above. A finish
timeout leaves the claim held.

A build runner takes no build while its host's 1-minute load average divided by
its core count is at or above `loadLimit` (a positive number in the runner
config, default 1.0); it logs why once, until that changes. Config load refuses a
`loadLimit` that is zero, negative or not a number. Review, criteria-review and
land jobs are not gated. A build that times out reports the load average and
core count read at the moment the harness timed out. Individual test commands share
[the host test-slot pool](test-slots.md), including commands an agent runs
through the documented wrapper. Review harnesses inherit review priority;
build and plan harnesses inherit ordinary priority. The runner includes the
wrapper's absolute path in build, plan and review briefs. The pool at `/tmp/atelier-test-slots-v2/pool.sqlite` and its
journals are world writable in a non-sticky shared directory, including after
reboot; cleanup checks the caller’s launch nonce in live processes before signalling, never trusting stored PIDs.

```sh
atelier runner --name home:studio
```

Add `--once` to handle at most one task and exit, including when the queue
is empty.

### Reviewers post under their own agent token

A runner's builds run under the developer token the machine holds (`atelier
login`). Its reviews do not: each review job claims the request, reads the
task's branch and records its verdict with the reviewing model's own agent token, so
the ledger, the task page and `atelier receipt` show the reviewer itself as
the recorder ("recorded by codex/gpt-6-astra with its own token") and the
gate counts the review as proved. A verdict the developer token recorded in a
model's name says so on the page ("recorded by the project owner with the
owner token"), which undercuts the claim that another company's model
reviewed the change independently; since 2026-10-08 (t346) a runner never
records one.

A reply the verdict parser refuses is kept, not discarded (t407): the runner
posts `review-unparsable`, which keeps the reply on the task, its last
100 KB with the reviewer and the head, and lets the request go for another
reviewer. `atelier show ID --reviews` prints the kept replies, and the
Models page counts each against the reviewer as a review that never reached
a verdict.

Astra's reviews on miqra on 2026-10-25 (t299) were 51 requests: 25 approved,
11 unparsable and 14 released without a verdict. The 11 were prose replies
with no VERDICT line, which the adapter now asks for once more (codex as well
as opencode). The 14 are not diagnosed: the runner releases a timed-out or
nonzero-exit harness before it parses anything (`harness timed out`,
`harness exited N`), so the cause is in those runs' records (`atelier events`,
t269), which the t299 workspace could not read. What is missing is the
release reason, exit code and stderr tail of each of the 14 runs. Until they
are read, criterion 1 of t299 is met for the 11 prose replies only.

`tokens` in the runner config says, per model, where that model's token is
stored, never the token itself: the name of a Keychain entry (read as
`atelier.NAME`, the way `keychain` reads a model's key, through the store
`atelier login --store` names on other systems), or the path of a file under
`~/.config/atelier/` (a value with a `/`, written relative to that directory
or as `~/.config/atelier/...`), which must be readable by the user alone
(mode 0600):

```json
"tokens": {
  "gpt-6-astra": "agent.gpt-6-astra",
  "gemini-3.1-pro": "tokens/gemini-3.1-pro"
}
```

The lead developer registers each reviewer, then issues and stores its token
on the machine that runs the reviews. `token issue --as H/M` also sends H/M
as the acting model, overriding `ATELIER_ACTING`:

```sh
# Issue: bound to one actor and, here, one project; shown once.
ATELIER_ACTING=claude-code/opus-5.5 atelier models add gpt-6-astra --harness codex --where home
atelier token issue --as codex/gpt-6-astra --project atelier --days 90 --label "home:studio reviews"

# Store the value it printed, by the name the config gives. In the macOS
# Keychain, typed without echo (the value never goes on a command line):
security add-generic-password -U -T /usr/bin/security -s atelier.agent.gpt-6-astra -a "$USER" -w
# Or as a file the user alone can read:
mkdir -p -m 700 ~/.config/atelier/tokens && (umask 077; cat > ~/.config/atelier/tokens/gemini-3.1-pro)
```

`atelier token ls` shows what is issued and when each expires; `atelier
token revoke ID` ends one, and the runner's next review as that model is
refused until a new token is stored. A config that carries something shaped
like a token in `tokens` is refused, and so is one that names the developer's
own credential there (`API_TOKEN`, the entry `atelier login --server URL` stores to, or
any name the store reads from `ATELIER_TOKEN`); an entry or file of another
name that turns out to hold the developer's token is refused when the job
starts, before anything is claimed, with a message naming the entry and
never the value.

The runner reads a token only when it starts a review job for that model,
by that exact name, and hands it to the CLI calls of that job alone, through
the child's environment (`ATELIER_TOKEN`), never as an argument; the harness
does not get it, and nothing the runner prints or reports carries it. An
agent token keeps its limits: it reviews only as the actor it was issued to,
so a token stored under the wrong model is refused by the server.

A model `tokens` leaves out has its review jobs refused: the runner logs
which token is missing (`no agent token for codex/gpt-6-astra: the runner
config names none under tokens["gpt-6-astra"]`, or the entry or file that
holds none) and takes no other review of that model in this process. Builds
are not affected. There is no developer-recorded fallback: a review is recorded
only by the reviewer's own token, never the developer token the runner builds
with, so a config that still carries the former `ownerRecordsReviews` option
is refused with a message saying so; take the option out and store the
missing tokens.

`atelier runner --discover` reports what each home model's harness actually
serves, which can differ from the model the pool registers. It reads the pool
from Atelier and, for each home model, the record its harness keeps (Codex's
session logs, zcode's `model_usage` table, opencode's `message` table), which
it only reads and which needs no request. It prints a table and reports each
model through the status route under the runner's name (`--name home:NAME`,
which defaults to this machine's). `--probe` also sends one short prompt per
model that can be probed (a Claude Code, zcode or Gemini API model; never a
Codex or an AI Studio model). `--dry-run` prints the table and reports
nothing. A harness that answers with a different model from the one
registered is reported as refused, with the model it served, and listed under
Mismatch. For zcode, whose record names the model the harness chose, any other
model answering after the registered one last did counts, whether or not the
pool registers it too; Codex and opencode are not judged this way, since their
records name the model each call asked for (Codex runs the model its command
line names, so another model in its log is that call's model, not a
substitution). The runner's own opencode
runs keep their record in their own data folders, which are removed, so the
opencode record shows only opencode used outside the runner. A model with no recent
record is shown as "no recent record" and nothing is reported for it, so its
earlier status stands.

A probe of a model that needs an API key finds it by a `keychain` map in the
runner config, from the model's id to the name of its Keychain entry:

```json
"keychain": { "gemini-3.1-pro": "gemini.API_KEY" }
```

A name is looked up as `atelier.NAME` in the macOS Keychain, so this one is
the item `atelier.gemini.API_KEY` (other systems use the store `atelier login
--store` names). The map holds a name, never a key: a config that carries
something shaped like a key is refused. A key is read only by that exact name,
only for a model that is probed, and goes only into the environment of the
process that needs it. It is never printed, reported or put in a URL, and no
other Keychain entry is listed or read.

`atelier runner --usage` reports how much of each tool's allowance this
machine has used: Codex's 5-hour and weekly windows from its session logs
(percent used and when each resets), the requests and tokens zcode's
`model_usage` table records by served model, the requests, tokens and cost
opencode's `message` table records by served model, the tokens Claude Code's
session logs record by model (counts only, printed per day as well), each over
the last 5 hours, 24 hours and 7 days, and the DeepSeek account's balance. Each tool
goes to `POST /api/usage/TOOL` under the runner's name, the Usage page
shows them, and the server alerts at the developer's thresholds (see [Usage, limits and balances](models-and-usage.md#usage-limits-and-balances)). It is a one-shot command, not a step in the runner
loop: the loop polls every 30 seconds and must stay cheap, while this reads
logs that can be gigabytes and asks DeepSeek for a balance, and it is just
as useful on a machine that runs the tools but no runner. Schedule it
hourly, for example from a LaunchAgent, with `--dry-run` to see what it
would report first. Claude's plan percent, Antigravity and Gemini's spend
have no readable record on the machine, so each is listed under Not reported
with the reason and the best figure there is, and the server and
`atelier status` warn when a window is at 80 percent used or, at its pace so
far, will run out before it resets.

The DeepSeek balance needs its API key. The runner config names the
Keychain entry that holds it, as `keychain` names a model's:

```json
"balances": { "deepseek": "deepseek.API_KEY" }
```

Without the entry no balance is asked for. The key is read by that name
only and goes only into the environment of the child process that makes
the one balance call; the child prints currencies and amounts, and any key
a tool echoes back is removed from what the command prints. The report
carries counts, windows, model names, costs and balances, never a prompt,
a file name, a session id, a key or a header. Each window, model and
provider name a tool's record gives is cleaned before it is printed or
reported, as the server cleans it: that key, control characters and
anything shaped like a key are removed, and it is cut to the server's
length.

The CLI's exit codes let the runner tell a task's own failure from the
server's: 0 success, 1 a refusal or failure of the command, 2 a required
check that failed, 3 a claim the server refused, 4 the server unavailable or
a request that failed in transit (retry later). `atelier ops` has exit codes
of its own (see [Operations](owner.md#operations)).


The developer can request an audit after a task has merged, including one landed
with an override: `atelier review-request ID --reviewer H/M --project NAME`.
A review runner reads the recorded merge from the baseline (a merged plan
part from its integration branch), compares it with its original first parent,
and judges it against the task's criteria. A fast-forward is compared with the
fork point. Today's main is never the comparison base. The verdict and findings
stay on the merged task and count on Models. The server files no fix task for
a blocking finding: the finding is recorded, and a fix is filed by command
(`atelier file-fix ID --from-note N`). The original task and
its override remain as historical records. Reposting an answered request's
verdict is refused, so retries do not file duplicate defects.

### Build validation blocked by the harness

Codex build commands must explicitly establish unrestricted check execution:
`codex exec --sandbox danger-full-access` (or the explicit sandbox bypass).
Before claiming a build, a merge-main job or a fast-mode build, the runner
(`codexBuildRefusal` in `cli/runner.mjs`) refuses any other Codex command:
restricted defaults, `--full-auto`, `workspace-write`, `read-only`, and
wrappers, the shipped `atelier-codex.mjs` among them, naming localhost
listening, the npm cache and network access as the unavailable check
capabilities. So a Codex entry with no `command`, as `atelier runner setup`
writes it, plans and reviews under the adapter and builds nothing. This is a
refusal, not a request to silently weaken an adapter's confinement.

Build stdout is captured while it streams. A final report that required checks
could not run records `validation_blocked` rather than a model test failure.
The build brief tells a builder to run the tests for the files it changes and
the typecheck, not the full suite, which the clean-clone checks after the push
run; to commit when those pass; and to report `validation_blocked: why` only for
a failure in its own change's tests that it cannot fix (t552). A builder that
ran the full suite on a loaded host saw it time out and ended
`validation_blocked` with nothing committed, losing the work. A report that
says it unasked counts only when it names the checks beside the failure to run
them ("could not run npm test", "the tests could not be run") or an environment
error beside a failed check ("npm test failed: listen EPERM"). "Did not run"
counts only beside such an error, since not running the full suite is what the
brief asks. Mentioning `validation_blocked` or "did not run any atelier
command" in passing does not.
This outcome is excluded from the model reliability penalty.
The runner does not call `finish`, so it does not submit that build. The task page
shows the report above clean-clone results, with the actor, runner and reason.
Structured Codex transcripts use the final agent message, excluding tool logs.

Work the builder left uncommitted is kept (t557). Releasing such a run as
"no new commit" let the next run start from the old head without it, so the
work was lost. When the build harness ends
`validation_blocked` with the head unchanged and files changed, the runner
commits them in the harness's own environment, so Git resolves the builder's
commit identity, with hooks skipped and a message ending in the builder's
`Agent:` line and the trailer `Atelier-Work-In-Progress: validation_blocked`.
It pushes that commit with `atelier push`, which records it unsubmitted, and
releases the claim with a note naming it. The next run of the task, on any
machine, finds the trailer on its head and is briefed to continue from that
commit, to commit on top of it, and to say with an empty commit that it is
complete when its tests pass. A head of work in progress is never finished as
a dead run's commit or as an already complete task: a harness that adds no
commit to it is a stall. Nor is a clean merge of main onto it the job done:
the harness still runs, from the merge, and must commit on top of it. A run
with nothing uncommitted is released as before; so is the resolution of a
merge in progress, which is not committed for the builder. A harness that
failed, or a run that still owes the harness an earlier failure, keeps its failure
marker and commits nothing here. The head counts as work in progress when the first non-merge commit on its
first-parent history carries the trailer, so merges of main onto it change
nothing. Work that cannot be fully staged (a file or directory Git cannot read)
is not committed: the runner logs the file, keeps the claim and leaves the
workspace as it is. A work-in-progress
commit whose push fails stays in the workspace under the claim, as any other
commit does.

A task sent back after a rejection is not already complete at the head the
latest review rejected (t548). The server's job brief carries that verdict as
`latestVerdict`, so a rejection a later approval superseded does not count.
An unchanged head after a rejection is a failed round. This holds on every path, including a rerun with a failure marker. A build whose harness exits 0 and leaves that head
unchanged is a failed round, never "already complete": the run is not
submitted, its log names the rejected head and says no commit was added, and
it counts as a task failure. An unchanged pushed head that no review rejected
(not yet reviewed, or approved) is submitted as before (t453).

A build is not started when the fork already holds its committed result
(t335). The mining of 2026-10-26 reported that of 770 Studio claims that
started a model, 178 ended "already complete: the harness changed nothing", each after a
whole model session. A build run that exits 0 with a moved head writes the
marker `.git/atelier-run-result` before it calls `finish`: the actor, the head
and a run key. The key is the sha256 of the task revision key (criteria, scope
and brief), the dispatch's `at` and `note`, and the number of criteria reviews
with a verdict. A later run of the same actor skips the builder when all of
these hold: the workspace head is the task's pushed head, ahead of its base;
the marker names this actor, this head and the key the task has now; and the
server's job brief says `build`. It then prepares the workspace, logs one line
beginning `skipped the builder:` that names the head and the key, and goes to
`finish` with that head. That goes through the usual submission, so main is
merged cleanly, or a conflict starts the merge resolver. A skipped run is not
a stall and not a failure. The builder starts as before when there is no
marker, or it names another actor, head or key or cannot be read; when the
job brief says `rework` (a rejecting review, a pre-review or a scope gap at
that head) or is anything but `build`; when the task's criteria, scope, brief,
dispatch time or note, or its count of criteria reviews, changed; when a
harness failure is owed, a validation block stands for the task revision, or
the head is work in progress; and for a merge-main job, a plan merge and a
part. A run that exits 0 and moves nothing writes no marker, so the run key of
a redispatched task is only recorded by a run that commits.

Committed work remains local. The server's `validationBlockedAt` and
`unblockedAt` decide whether a validation block remains unanswered (G5).
The local `.git/atelier-validation-blocked` marker only keeps the actor,
head and task revision for that report. With no unanswered server block,
the runner ignores and clears the marker and runs the builder. The marker
alone cannot block another actor, head or task revision. Fix the cause and
use `atelier unblock tN` to answer a server block; deleting the marker or
changing the command configuration alone does not clear that record.

### Harnesses that are not signed in

Before each poll, and at most once a minute, the runner asks Claude Code
(`claude auth status`, in the environment the job's harness gets, plus the
token in `~/.config/api-keys/claude-code-auth.key` when the entry's command is a
wrapper script that loads that file) whether it is signed in. If it is not, if the check cannot
run, or if it takes more than 15 seconds, the runner leaves `claude-code` out of
its offer and logs one line naming the fix. It offers the harness again, with
one line, once the check passes. Only an entry whose command is an `atelier-NAME`
adapter or wrapper is checked; a command of your own is not.

### Provider usage limits

The shipped adapters (`bin/harness/atelier-*.mjs`) read a provider's usage
limit from the harness's captured output and end with exit status **75** and,
as the last line of standard error, `ATELIER_PROVIDER_LIMIT {json}` naming the
harness, the reason and the reset instant. A runner config's own command is
judged by its exit status alone; only these adapters emit it.

Only a nonzero exit can report a limit. The adapters request structured output
and inspect Claude's `result` with `is_error: true`, Codex's `error` event,
opencode's `error` event with an `APIError`, or antigravity's provider error
with code 429 or status `RESOURCE_EXHAUSTED`. Answer text, generic JSON error
examples, plain diagnostics, authentication errors and timeouts are not limits.
A zero exit never pauses the runner, regardless of its output.

For build, merge-main, plan and review jobs the runner records an infrastructure
event, changes no model reliability and neither failure counter, keeps the
commits and the dispatch and request details, and releases the claim (a plan
part's release is not an attempt). It pauses every model of that harness in the
runner process and leaves them out of queue offers until the reset; other
harnesses continue, and the harness resumes by itself with no redispatch. The
pause is kept across runner restarts; the log and runner status show the
harness, the reason and the reset instant. Other runner processes and shared
accounts are not coordinated.

The reset is read from an epoch, an explicit offset, or a relative duration
("in 2 hours", "retry after 120"); an unzoned date or time is read in the
message's named zone or the runner's (`TZ`), and a time alone means its next
occurrence. A message with no reset, one that cannot be read (an unknown zone,
February 31st), a dated reset already past, or one more than eight days
away (`MAX_PAUSE_DAYS`) pauses the harness for the **60-minute fallback**,
counted from when the runner saw the limit.

To tell a limit from an answer, the adapter reads the harness's whole output:
a build, plan or review run under it is piped rather than inherited, so what
the harness printed reaches the runner's log once the harness ends, not as it
is written.

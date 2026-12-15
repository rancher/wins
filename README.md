# Rancher Wins

`wins` embeds Rancher system-agent and manages CSI Proxy service lifecycle on Windows nodes.

## Branching and Versioning

* `main` is the primary development branch and contains the latest changes for the next Rancher minor release.
  * For example, when the Rancher `v2.16` release branch is created, a corresponding `release/v2.16` branch is created in `wins`, and `main` moves on to development for the next minor release (`v2.17`).
* Each Rancher release line has a corresponding `release/vX.Y` branch created from `main`.
* Release branches only receive bug fixes and security patches.
* Release branch tags increment only the patch suffix (`.x`).
* Release candidates (RCs) may be created from release branches before a stable release.
* Release candidates (RCs) tags use the format `vX.Y.Z-rc.M`, where `M` increments for each new RC.

| Wins Branch     | Rancher Release Line | Tag Format |
|-----------------|----------------------|------------|
| `main`          | `main`               | `v0.17.x`  |
| `release/v2.16` | `v2.16`              | `v0.16.x`  |
| `release/v2.15` | `v2.15`              | `v0.15.x`  |
| `release/v2.14` | `v2.14`              | `v0.14.x`  |
| `release/v2.13` | `v2.13`              | `v0.13.x`  |
| `release/v2.12` | `v2.12`              | `v0.12.x`  |
| `release/v2.11` | `v2.11`              | `v0.11.x`  |

Release candidates are created daily for each supported branch when the branch has changed since
its latest valid tag. Each tag series requires a manually published stable baseline tag before the
automation can begin; stable tags continue to be published manually. Once a recognized Wins tag is
published, the release workflow dispatches Rancher's Wins upgrade workflow for the corresponding
Rancher branch.

## How to use

Wins now focuses on two runtime capabilities:

- Embedding Rancher system-agent plan execution on Windows.
- Enabling and maintaining the CSI Proxy Windows service when configured.

### Modules

```
> wins.exe -h
NAME:
   rancher-wins - Embedded system-agent and CSI proxy manager for Windows nodes

USAGE:
   wins.exe [global options] command [command options] [arguments...]

VERSION:
   ...

DESCRIPTION:
   Rancher Wins component for embedded system-agent and CSI proxy service management

COMMANDS:
   srv, server
   stackdump
   help, h      Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --debug        Turn on verbose debug logging
   --quiet        Turn on off all logging
   --help, -h     show help
   --version, -v  print the version

```

#### Server (run on Windows host)

```
> wins.exe srv -h
NAME:
   rancher-wins srv - The server side commands of Rancher Wins

USAGE:
   rancher-wins srv command [command options] [arguments...]

COMMANDS:
     app, application  Manage Rancher Wins Application

OPTIONS:
   --help, -h  show help
```

### Examples

``` powershell
# [host] start the wins server
> wins.exe --debug srv app run
```

### Developer Documentation
```powershell
# [host] build local wins and run it as a service for testing/debugging
git clone https://github.com/rancher/wins.git
Set-Location wins
Set-Location $(Get-Location).path

# build the project using the magefile
go run mage.go build

copy-item bin/wins.exe .
$WINS_PATH = $(Get-Location).Path

New-Service -Name rancher-wins -BinaryPathName "$WINS_PATH\wins.exe --debug srv app run" -DisplayName "Rancher Wins" -StartupType Manual
Set-Service -Name "rancher-wins" -Status Running -PassThru # start the rancher-wins service and output servicecontroller[]
$(Get-Service -name "rancher-wins").Status # verify that the new rancher-wins service is running

# [host] how to replace the wins.exe binary the service uses during active development
Set-Service -Name "rancher-wins" -Status Stopped
$(Get-Service -name "rancher-wins").Status # verify the service stopped
Set-Service -Name "rancher-wins" -Status Running -PassThru # restart the service with the freshly built wins binary

# change the startup type of rancher-wins from automatic to manual
Set-Service -Name "rancher-wins" -StartupType Manual
```

#### Enabling System Agent functionality

System-agent functionality is enabled only when the `systemagent` configuration section is present.
To enable it, provide the following configuration section with the required settings. If *remoteEnabled* is
set to `true`, then `connectionInfoFile` must be configured.

```YAML
systemagent:
  appliedPlanDirectory: <agent dir>/applied
  connectionInfoFile: <agent dir>/connection.yaml
  localEnabled: <bool>
  localPlanDirectory: <agent dir>/plans
  preserveWorkDirectory: <bool>
  remoteEnabled: <bool>
  workDirectory: <agent dir>/work
```

#### Enabling CSI Proxy functionality

The [CSI Proxy](https://github.com/kubernetes-csi/csi-proxy) is enabled only when the `csi-proxy` configuration section is present.
To enable it, provide the following configuration section with the required settings. The `url`
setting is expected to be formatted for Go `sprintf`. An example is provided below.
Once enabled, Wins downloads CSI Proxy, creates the Windows service, and ensures it is running.

```YAML
csi-proxy:
  url: <url to download the CSI Proxy binary>
  version: <version to download>
  kubeletPath: <path to kubelet>
```

Example:

```YAML
csi-proxy:
  url: https://acs-mirror.azureedge.net/csi-proxy/%[1]s/binaries/csi-proxy-%[1]s.tar.gz
  version: v1.1.1
  kubeletPath: c:/etc/kubelet.exe
```

#### Enabling Certificate Support for Wins

Wins now supports consuming a certificate when it is required for pulling the CSI proxy tarball from a Rancher Server. 
Common situations where this is required are airgapped Rancher environments and self-signed Rancher installations. 

```yml
tls-config:
  insecure: <true/false>
  certFilePath: <path to local certificate>
```

Example:

```yml
tls-config:
  insecure: false
  certFilePath: c:/etc/rancher/agent/ranchercert
```

## Build

This project uses magefile to build. The default target is build.

``` powershell
> go run mage.go <target>
```

## Updating the embedded system-agent

The `System Agent Upgrade` workflow updates `github.com/rancher/system-agent`
to a published stable or release-candidate tag, runs `go mod tidy`, and opens a
pull request containing any `go.mod` and `go.sum` changes. Dispatch the workflow
from `main` and set `target_branch` to the Wins branch that should receive the
pull request. The workflow must be present on the default branch before it can
be dispatched. If the dependency files do not change, no branch or pull request
is created.

For example, a release workflow in another repository can invoke it with:

```sh
gh workflow run system-agent-upgrade.yml \
  --repo rancher/wins \
  --ref main \
  -f target_branch=release/v2.16 \
  -f system_agent_version=v0.16.0 \
  -f source_url=https://github.com/rancher/system-agent/releases/tag/v0.16.0
```

`system_agent_version` is required and must be a `vX.Y.Z` or `vX.Y.Z-rc.N`
tag. `target_branch` defaults to `main` and must name an existing Wins branch.
`source_url` and `source_author` are optional and are included in the PR for
provenance. Downgrades are allowed, and each dispatch creates a separate PR
when dependency files change, even if another PR for that version is already
open. The calling workflow must authenticate with `actions: write` permission
on `rancher/wins` to dispatch workflows. The target repository must have
GitHub auto-merge enabled; the workflow enables squash auto-merge on each new
pull request, which merges once required checks and reviews pass.

The receiving workflow uses OIDC to read the GitHub App ID and private key at
`secret/data/github/repo/${{ github.repository }}/github/app-credentials`. The
App must be installed on the repository and have contents and pull-request
write permissions. These Vault and App settings are prerequisites; they are not
provisioned by this repository workflow.

## Testing

There are not any Docker-in-Docker supported Windows images for now, `rancher/wins` has to separate the validation test
and integration test.

For validation test, which could be embedded into a containerized CI flow, please run the below command in `PowerShell`:

``` powershell
> go run mage.go validate
```

For integration test, please run the below command in `PowerShell`:

``` powershell
> go run mage.go integration
```

> Note: Don't use `bin/wins.exe` after integration testing. Please `go run mage.go build` again.

If want both of them, please run the below command in `PowerShell`:

``` powershell
> go run mage.go TestAll
```

### Windows plan e2e suite

`tests/plan/` is a separate Pester-based e2e suite that exercises `rancher-system-agent`'s
plan-execution behavior end to end on a regular Windows machine: cancellation and process-tree
kill, pause and resume from a checkpoint, failure/success bookkeeping, instruction execution,
periodic instructions and probes, and plan file operations. It runs against an external
Kubernetes cluster (only used to host the plan Secret) and is not part of CI. See
[`tests/plan/README.md`](tests/plan/README.md) for prerequisites and how to run it.

## License

Copyright (c) 2014-2026 [Rancher Labs, Inc.](http://rancher.com)

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the
License. You may obtain a copy of the License at

[http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "
AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific
language governing permissions and limitations under the License.

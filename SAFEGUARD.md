---
safeguard: 1
stack: [jelastic, jps, javascript, minio, docker]
review: on
triggers: [push, pr]
ask: high
out_of_scope:
  - images/**
---

# Safeguard

## Context

A public fork of jelastic-jps/minio: the Jelastic JPS package HostPapa used to install its
MinIO object storage cluster on Virtuozzo Application Platform (the Jelastic successor).
Nothing runs here; the Jelastic installer reads manifest.jps from a URL and executes it on
the platform. The main manifest creates 1, 4, 8 or 16 cp nodes from the Docker image
jelastic/minio:RELEASE.2024-08-29T01-40-52Z-almalinux-9, generates an access key and a secret key with
${fn.password} (the secret key is also the nodes' password, with skipNodeEmails on), and
its onInstall runs, as root on every cp node, jem passwd set with both keys, jem service
stop and rm -rf /${globals.exportPath}/.minio.sys, then build-cluster.js and
restartContainers [cp]. build-cluster.js collects the node addresses from GetEnvInfo and
rewrites MINIO_VOLUMES in /etc/default/minio on each node with the http:// peer list, port
443 and console port 8443. text/success.md is the install page and email and prints both
keys. The older nfs-volume-based/ variant (untagged minio/minio, the AWS example keys as
default credentials, upstream mount-volumes.js) was unused and was removed (DEVOPS-455).

Where the code actually comes from: manifest.jps sets baseUrl to
https://raw.githubusercontent.com/hostpapa/minio/<commit sha>, so the installer fetches
build-cluster.js and text/success.md from this fork at that fixed commit (DEVOPS-454).
Changing those files takes a new commit and a baseUrl update in a reviewed change.

How a change reaches anything: there is no CI, no workflow, no release and no tag. master
is unprotected (no ruleset, no branch protection) and eng-enablement is the only team,
with admin; the repository is public. A push to master changes what the next install does,
if the installer is pointed at this fork. One open PR (#1, Update Minio Instance,
September 2024) adds scripts/build-cluster.js and scripts/deployHook.js. Last push was
September 2024. The running cluster is operated outside this repository.

Secrets: none. The credentials are generated at install time by the platform.

The attacker this repo must hold against is whoever controls jelastic-jps/minio or
raw.githubusercontent.com in its path, since the manifests execute scripts from there, and
a compromised eng-enablement member pushing to the unprotected master. The reviewer should
look for any URL that loads a script, manifest or text from outside this repository, a
credential or default key in a manifest, a changed image reference or tag, a change to the
ports, volume path or MINIO_VOLUMES construction, and any onInstall command that runs
something beyond the documented steps.

## Invariants

- Every script, text and image the manifests reference is served from this repository:
  baseUrl and each script URL point at hostpapa/minio, never at jelastic-jps or another
  host, and baseUrl is pinned to a commit SHA, not a branch.
- No credentials in the manifests. The access key and secret key come only from
  ${fn.password}; no literal, default or example key appears in any manifest or script,
  and the keys are shown only in the platform's success page and email.
- The node image is a pinned MinIO release tag (jelastic/minio or minio/minio at a
  RELEASE.* tag), never a floating tag or an untagged image.
- build-cluster.js builds MINIO_VOLUMES only from the cp nodes returned by GetEnvInfo, the
  configured volume path and the configured ports; no script adds a listener, a mount
  outside /export, or a command beyond the documented install steps.

## Accepted risks


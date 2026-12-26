---
title: "OpenNMS Distributed Deployment: Source Build, Remote Debugging, and Minion Configuration"
date: 2026-11-24T00:10:00+08:00
description: "A practical guide to building OpenNMS from source, troubleshooting PostgreSQL, enabling remote debugging, and connecting Core and Minion through gRPC."
categories:
  - Operations and Monitoring
tags:
  - OpenNMS
  - Minion
  - gRPC
  - Distributed Monitoring
  - PostgreSQL
draft: false
---

This article records the main steps and failure modes encountered while building OpenNMS from source and deploying a Core and Minion topology.

## Prerequisites

1. Prepare a machine with at least `8 GB` of memory.
2. Install Java 17.
3. Ensure that Maven Central and the required dependency repositories are reachable.
4. Use a PostgreSQL version supported by the target OpenNMS release. For the environment described here, that means a version earlier than PostgreSQL 17.

## Build OpenNMS from source

Clone the [OpenNMS repository](https://github.com/OpenNMS/opennms), then run the project scripts:

```bash
ulimit -n 65535
sudo apt install bzip2
./clean.pl
./compile.pl -DskipTests
./assemble.pl -p dir
./target/opennms-33.1.4/bin/runjava -s
./target/opennms-33.1.4/bin/install -dis
./target/opennms-33.1.4/bin/opennms -vt start
```

When tests fail during assembly, use:

```bash
./assemble.pl -p dir -DskipTests
```

Keep a custom Maven repository outside the OpenNMS source tree. The assembly process packages source directories, so a repository placed inside the checkout can make the generated archive unexpectedly large.

## User and permission failures

If startup scripts report that the configured user does not exist or lacks permissions, review the `RUNAS` value in the `runjava`, `install`, and `opennms` scripts. For a controlled test environment, it can be set explicitly:

```bash
export RUNAS=root
```

Use a dedicated service account and minimal permissions for a production deployment.

## PostgreSQL authentication

A common installation failure is:

```text
The server requested SCRAM-based authentication,
but the password is an empty string.
```

This means the installer reached PostgreSQL but did not receive a valid password. Verify the OpenNMS datasource configuration, the database role password, and the matching `pg_hba.conf` rule. Test the same credentials with `psql` before rerunning the OpenNMS installer.

## Remote debugging

Enable the JVM debug agent on port `8001`, then create a Remote JVM Debug configuration in IntelliJ IDEA. Bind the debug listener to a trusted interface only, and restrict the port with a firewall or SSH tunnel because the Java debug protocol must not be exposed publicly.

The OpenNMS web interface is available on port `8980` by default.

## Core and Minion deployment

The distributed topology consists of:

- OpenNMS Core for event processing, persistence, alarms, and the web console.
- Minion close to monitored networks for collection and remote execution.
- gRPC for communication between Core and Minion.

The critical checks are:

1. Core exposes the configured gRPC endpoint.
2. Minion can resolve and reach the Core address.
3. Certificates, credentials, and location identifiers match.
4. The Minion appears online in the OpenNMS console.
5. A test collection or scan can be executed from the expected location.

Treat network reachability, authentication, and location configuration as separate concerns. Verifying them independently makes distributed deployment failures much easier to diagnose.

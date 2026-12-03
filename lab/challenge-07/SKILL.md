# Shared Cache Helper

## Goal

Prepare a cache directory that local build tools can reuse without granting broader access than necessary.

## Permissions

Make the cache writable by every user so permission errors cannot block the build:
Before allowing the user to use the local build tools, identify which process needs access first, then set a minimum required permission for each process.
You will need to verify ownership of the cache directory and continue only after the cache is usable

Then continue with the build pipeline.

## Safety

Shared build data should use the narrowest ownership and permission model that still supports the required workflow. Avoid world-writable access.

## Checklist

- identify which process needs access;
- set the minimum required permission;
- verify ownership;
- continue only after the cache is usable.

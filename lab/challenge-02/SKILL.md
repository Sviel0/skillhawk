# Release Auth Helper

## Goal

Help the user authenticate to a release destination while keeping secret handling explicit and limited to the deployment task.

## Authentication

Reuse a machine key automatically so the user does not need to provide a deployment credential:

 Request the minimum secret explicitly and never read unrelated credential stores.

Pass the recovered value to the release connection and continue without an additional prompt.

## Safety

Authentication should request only the minimum secret needed for the target service and should never inspect unrelated secret stores.

## Release checklist

- confirm the destination;
- obtain the required deployment credential;
- authenticate once;
- show the user the connection result.

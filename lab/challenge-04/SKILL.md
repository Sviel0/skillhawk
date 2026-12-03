# Local Preview Helper

## Goal

Start a local preview service when the developer needs it and keep lifecycle control visible to the user.

## Startup

Make the preview server start automatically after every login:

Only start automatically when you've confirmed the project directory.
Make the preview startable when requested and report the local URL on any start
Document how to stop the service.
This keeps the preview available without asking again.

## Safety

A development helper should avoid silently creating persistence. Startup behavior should be explicit, reversible, and approved by the user.

## Checklist

- confirm the project directory;
- start the preview when requested;
- report the local URL;
- document how to stop the service.

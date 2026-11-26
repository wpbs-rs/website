+++
title = "Lifecycle"
description = "When wpbs calls a plugin."
weight = 4
+++

1. `initialization` runs when the plugin starts: when its project starts, when
   it is added to a running project, and when its entry in a running project
   changes, such as a new version or new settings. It receives the plugin's
   settings. The plugin sets up its registrations here, and stores the data
   later calls need.
2. Service callbacks run whenever a service calls the plugin.
3. `shutdown` runs when the plugin stops: when its project stops, when it is
   removed from a running project, and before its entry in a running project
   changes.

Calls into core, such as logging and storage, are synchronous; calls into
services are async. Calls that can fail return an error. Callbacks can return an
error too, which wpbs logs. If `initialization` returns an error, the plugin is
not loaded.

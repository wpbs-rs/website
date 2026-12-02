+++
title = "Registrations"
description = "What a plugin sets up with a service."
weight = 5
+++

What a plugin sets up with a service, and that outlasts the call, is a
registration. wpbs stores it.

A plugin works with a registration through a handle, created with a key.
Creating or dropping the handle does nothing. Its `register` method creates the
registration, while `update` and `deregister` change or remove it. Registering
one that already exists fails with `AlreadyExists`.

## Lifetime

A registration lasts until the plugin deregisters it, or until the plugin or its
project is removed. It stays while the plugin is stopped, and wpbs never removes
one on its own.

So when `initialization` runs again, such as after an update, its registrations
usually exist already. The plugin then updates them or keeps them as they are,
and deregisters the ones it no longer needs.

## Missed Calls

A stopped plugin receives no calls. What happens to the calls it misses depends
on the service; [Services](@/docs/usage/configuration/services.md) describes
each.

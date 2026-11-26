+++
title = "Services"
description = "Enable and configure services."
weight = 1
+++

Services are off by default. Plugins that use a disabled service still
initialize, but their calls to it fail. Some services also need settings or
secrets.

{% <collapsible title="Discord"> %}
Connects to Discord. Create an application as described in Discord's
[getting started guide](https://docs.discord.com/developers/quick-start/getting-started),
and give the project its bot token from the project's directory. The CLI asks
for it, or reads it from stdin:

```sh
wpbs secret set discord.bot-token
```

The daemon stores it encrypted and never shows it again. The project does not
start without it while the service is enabled.

Enable the service with the
[gateway intents](https://docs.discord.com/developers/events/gateway#gateway-intents)
your plugins need. Their documentation lists them.

```yaml,name=project.yaml
services:
  discord:
    enabled: true
    settings:
      intents:
        - Guilds
        - GuildMessages
```

Intents use Discord's names in PascalCase, and `All` and `AllNonPrivileged`
select several at once. Without intents, plugins only receive interactions.
Privileged intents, such as `MessageContent`, must also be enabled for the bot
in Discord's developer portal.

### Interactions

Commands, message components, and modals stay registered until the plugin
removes them, or its entry is removed or renamed, also while the project is
stopped. Events and interactions that arrive while it is stopped are lost.

A command whose name is taken gets a number, such as `/hello-2` next to
`/hello`. Names never change afterwards.
{% </collapsible> %}

{% <collapsible title="Scheduler"> %}
Runs plugin jobs on cron schedules, and one-shots at a point in time. While the
project is stopped, crons skip the times they miss, and one-shots that come due
run once it starts again. Schedules use the daemon's time zone.

```yaml,name=project.yaml
services:
  scheduler:
    enabled: true
```
{% </collapsible> %}

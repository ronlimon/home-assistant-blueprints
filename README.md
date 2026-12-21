# Home Assistant blueprints

Blueprints I use in my own house. Built with Claude Code, tested by me.

## Notify when an automation or script fails

You get one notification when any automation or script throws an error. One automation covers all of them.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fronlimon%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Fautomation_error_notifier.yaml)

You need this in your `configuration.yaml`, and then restart. Without it nothing happens:

```yaml
system_log:
  fire_event: true
```

It only sees errors, not warnings, so most condition errors won't show up.

[File](automation/automation_error_notifier.yaml) · [Forum topic, feedback welcome](https://community.home-assistant.io/t/get-a-notification-when-any-automation-or-script-fails/1040649)

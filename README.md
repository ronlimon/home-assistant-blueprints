# Home Assistant blueprints

## Hi!

I've been happily "stealing" (ok, borrowing) ideas from the Home Assistant community for years. It's almost Christmas, so I figured it's time to give something back 😉

A bit about my setup:

- Running Home Assistant since 2022
- Home Assistant Yellow, with around 220 automations and 40 scenes
- Philips Hue for almost all lights, Zigbee2MQTT for most other Zigbee stuff, and some ESPHome
- Solar panels, dynamic energy prices and an EV that charges when power is cheap
- Heat pump, floor heating and ventilation
- Outdoor screens that follow the season, and watering for the garden and a small greenhouse
- Notifications go through Telegram, some of them written by AI

My main rule: if the people I live with need a manual, I did it wrong. And working 99% of the time is still 1% too unreliable.

## How I build

I build a lot for my own house with Claude Code. When something has run well for about a month and survived real life at home, it might end up here as a blueprint.

I try to make them as generic as I can, but they always come from my own situation. So feedback from other setups is always welcome, on the forum topic of the blueprint or as an [issue](https://github.com/ronlimon/home-assistant-blueprints/issues) here.

How it goes from my house to here:

1. It starts as a normal automation at home, for a problem we really have.
2. It has to hold up for about a month.
3. Claude Code helps me turn it into a blueprint, with everything specific to my house taken out or made an option.
4. My own house switches to the blueprint, and we test it by making things go wrong on purpose.
5. It goes online here and on the [Blueprints Exchange](https://community.home-assistant.io/c/blueprints-exchange/53).

Updates never remove or rename an option, so you can re-import without breaking your automation.

## Notify when an automation or script fails

You get one notification when any automation or script throws an error. One automation covers all of them.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fronlimon%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Fautomation_error_notifier.yaml)

You need this in your `configuration.yaml`, and then restart. Without it nothing happens:

```yaml
system_log:
  fire_event: true
```

It only sees errors, not warnings, so most condition errors won't show up.

Don't want to hear about some of them? Give those automations or scripts a label and pick it in the blueprint.

[File](automation/automation_error_notifier.yaml) · [Forum topic, feedback welcome](https://community.home-assistant.io/t/get-a-notification-when-any-automation-or-script-fails/1040649)

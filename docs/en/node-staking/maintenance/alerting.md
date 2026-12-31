# Monitoring your Smart Node Stack with Alert Notifications

The Smart Node alert notification functionality allows you to receive notifications about the health and important events of your Rocket Pool Smart Node.

## Alerting System Overview

The notification functionality utilizes [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) to deliver alerts. Alerting requires that you have already followed the [Setting up the Grafana Dashboard](../grafana.mdx) which walks through setting up the Smart Node stack's metrics tracker. The alerts are triggered when important metrics from your Smart Node exceed certain thresholds or when particular events occur like when your node's fee recipient is changed.

## Setting up Discord Notifications

Currently, notifications can be sent to Discord channels and Telegram chats. You can configure one or both destinations within the Rocket Pool Text User Interface (TUI) on the "Monitoring / Alerting" page.

### Adding a Discord Webhook URL:

1. Navigate to your desired Discord channel and open its settings.
2. Under "Integrations," locate and click on "Webhooks."
3. Click "Create Webhook."
4. Give your webhook a name and choose a channel to send the alerts to.
5. Copy the provided Webhook URL.
6. Within the Rocket Pool TUI, navigate to the "Monitoring / Alerting" page.
7. Paste the copied Webhook URL into the designated field and save the configuration.

## Setting up Telegram Notifications

You can configure Telegram notifications within the Rocket Pool Text User Interface (TUI) on the "Monitoring / Alerting" page. Telegram notifications are sent via the Telegram Bot API. Both a bot token and a numeric chat ID are required; filling only one does nothing.

### Adding a Telegram Bot Token and Chat ID:

1. Open [@BotFather](https://t.me/BotFather) in Telegram and create a new bot.
2. Copy the bot token BotFather provides (the token only — do not include a `bot` prefix).
3. Decide whether alerts should go to a private chat (DM) with you, a group, or a channel.
4. If you want alerts in a DM, send `/start` to your bot first. Then open `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates` in a browser (replace `<YOUR_BOT_TOKEN>` with the token from step 2) and look for the `"chat"` object:

```json
"chat": {
  "id": 123456789,
  "type": "private"
}
```

The `"id"` value is the chat ID you should set in the Telegram Chat ID field.

5. If you want alerts in a group or channel, add the bot as a member (the bot must be an admin for channels). Group and channel IDs are negative (typically starting with `-100`). After the bot can see the chat, use the same `getUpdates` URL to find the numeric chat ID. Usernames such as `@mychannel` will not work.
6. Within the Rocket Pool TUI, navigate to the "Monitoring / Alerting" page.
7. Paste the bot token and the numeric chat ID into the designated fields and save the configuration.

::: tip TIP
Is your favorite notification missing? The Rocket Pool team is actively looking for feedback from the community regarding additional notification destinations. Feel free to suggest new notification destinations at https://github.com/rocket-pool/smartnode/issues.
:::

## Disabling and Enabling Alerts

The Rocket Pool TUI provides a user-friendly interface for managing your alerts. You can access this functionality through the "Monitoring / Alerting" page. This interface allows you to View a list of all configured alerts and Enable or disable individual alerts based on your preference.

## Clock Drift Alert

An inaccurate system clock can cause missed attestations and proposals. To help you catch this, the Smart Node measures how far your system clock is from the time reported by a set of NTP servers and exports the result as the `rocketpool_node_clock_diff_ms` metric. A positive value means your clock is behind the NTP server. It also exports `rocketpool_node_clock_diff_rtt_ms`, the round-trip time of each NTP query.

The `ClockDrift` alert fires when your clock has been off by more than 200 ms for 15 minutes, compared to every configured NTP server. For each server, the check subtracts half of the round-trip time from the measured offset, and it then takes the smallest result across all servers, so a single bad server or a slow network path cannot trigger the alert on its own. Like the other alerts, `ClockDrift` is enabled by default and can be turned off on the "Monitoring / Alerting" page. The measurement and the alert require the metrics system to be enabled.

You can choose which NTP servers are used with the **Clock Diff NTP Servers** setting, in the **Smart Node and TX Fees** category of `rocketpool service config`. Enter a comma-separated list of servers, each as a host or `host:port`. The default is `time.cloudflare.com,time.google.com,pool.ntp.org`. Leave the setting blank to disable the measurement.

::: tip NOTE
This measurement does not change your system clock. If you receive a `ClockDrift` alert, check that your system's time synchronization service (such as chrony, ntpd, or systemd-timesyncd) is running and can reach its time servers, for example with `timedatectl status` or `chronyc tracking`.
:::

## Advanced Configuration

::: warning NOTE
This section is for advanced users who are experienced with Prometheus and modifying YAML files.
:::

For more advanced configuration of alerts you can add your own based on any metric that is available in the Prometheus container managed by the Smart Node Stack. Add your own yaml file containing [Prometheus Alerting Rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) into the `~/.rocketpool/alerting/rules/` directory and those rules and restart the Prometheus container with `docker stop rocketpool_prometheus` followed by `docker start rocketpool_prometheus`. Then run `docker logs rocketpool_prometheus` to confirm that Prometheus loaded your configuration file successfully (you want to see a line with _msg="Completed loading of configuration file" filename=/etc/prometheus/prometheus.yml_ and not _err="error loading config from \"/etc/prometheus/prometheus.yml\"..._)

# upsmon2telegram

Send [NUT (Network UPS Tools)](https://networkupstools.org/) `upsmon` notifications to a Telegram channel or group.

When your UPS switches to battery, runs low, loses communication or triggers a shutdown, you get a message like this on your phone:

```
⚠️ ups Notification
Mon Dec 21 19:30:12 CET 2026
Notify type: ONBATT
Notify message: UPS ups@localhost on battery
```

Each event type gets its own emoji:

| Emoji | Events |
|---|---|
| ✔️ | `ONLINE`, `COMMOK` |
| ⚠️ | `ONBATT`, `COMMBAD`, `REPLBATT` |
| 🆘 | `LOWBATT`, `FSD`, `NOCOMM`, `SHUTDOWN` |
| 🔄 | `NOPARENT` |
| 🌀 | anything else |

## Requirements

- A working NUT setup with `upsmon` running
  (good introduction: [Network UPS Tools (NUT Server) Ultimate Guide](https://www.youtube.com/watch?v=vyBP7wpN72c))
- `bash` and `curl`
- A Telegram account

## 1. Create a Telegram bot

1. Open Telegram, search for **@BotFather** and send `/start`.
2. Send `/newbot` and follow the instructions.
3. Copy the **bot token** you receive (looks like `123456789:AAH...`).

## 2. Create a channel and get its ID

1. Create a new Telegram channel (or group) and add your bot as a **member/administrator**.
2. Post any message in the channel.
3. Open this URL in a browser (replace `<YourBOTToken>`):

   ```
   https://api.telegram.org/bot<YourBOTToken>/getUpdates
   ```

4. In the response, look for `"chat": { "id": ... }` – that number (usually negative, e.g. `-1001231231234`) is your **channel ID**.

```json
{
  "ok": true,
  "result": [
    {
      "update_id": 123,
      "channel_post": {
        "message_id": 48,
        "chat": {
          "id": -123123123,
          "title": "Notifications",
          "type": "channel"
        },
        "date": 1574485277,
        "text": "test"
      }
    }
  ]
}
```

## 3. Install the script

Copy `upsmon2telegram.sh` from this repository and enter your values at the top:

```bash
GROUP_ID=-123123123
BOT_TOKEN=123456789:AAH...
```

Install it and protect the token – only root and the `nut` group may read it:

```bash
sudo cp upsmon2telegram.sh /usr/local/bin/
sudo chown root:nut /usr/local/bin/upsmon2telegram.sh
sudo chmod 750 /usr/local/bin/upsmon2telegram.sh
```

Test it:

```bash
sudo NOTIFYTYPE=ONBATT UPSNAME=test /usr/local/bin/upsmon2telegram.sh Test message
```

A message should appear in your Telegram channel.

## 4. Configure upsmon

Edit `/etc/nut/upsmon.conf`:

```bash
sudo nano /etc/nut/upsmon.conf
```

Add or adjust these lines (`MONITOR` must match your existing UPS definition and credentials):

```
MONITOR ups@localhost 1 upsmon_user upsmon_password primary

NOTIFYCMD "/usr/local/bin/upsmon2telegram.sh"

NOTIFYMSG ONLINE      "UPS %s on line power"
NOTIFYMSG ONBATT      "UPS %s on battery"
NOTIFYMSG LOWBATT     "UPS %s battery is low"
NOTIFYMSG FSD         "UPS %s: forced shutdown in progress"
NOTIFYMSG COMMOK      "Communications with UPS %s established"
NOTIFYMSG COMMBAD     "Communications with UPS %s lost"
NOTIFYMSG SHUTDOWN    "Auto logout and shutdown proceeding"
NOTIFYMSG REPLBATT    "UPS %s battery needs to be replaced"
NOTIFYMSG NOCOMM      "UPS %s is unavailable"
NOTIFYMSG NOPARENT    "upsmon parent process died - shutdown impossible"

NOTIFYFLAG ONLINE     SYSLOG+WALL+EXEC
NOTIFYFLAG ONBATT     SYSLOG+WALL+EXEC
NOTIFYFLAG LOWBATT    SYSLOG+WALL+EXEC
NOTIFYFLAG FSD        SYSLOG+WALL+EXEC
NOTIFYFLAG COMMOK     SYSLOG+WALL+EXEC
NOTIFYFLAG COMMBAD    SYSLOG+WALL+EXEC
NOTIFYFLAG SHUTDOWN   SYSLOG+WALL+EXEC
NOTIFYFLAG REPLBATT   SYSLOG+WALL+EXEC
NOTIFYFLAG NOCOMM     SYSLOG+WALL+EXEC
NOTIFYFLAG NOPARENT   SYSLOG+WALL+EXEC
```

> Older NUT versions use `master` instead of `primary` in the `MONITOR` line.
> `EXEC` in `NOTIFYFLAG` is what makes upsmon call the script.

Restart the monitor:

```bash
sudo systemctl restart nut-monitor
```

## 5. Test

Pull the UPS power plug for a few seconds – you should receive an `ONBATT` message, followed by `ONLINE` when you plug it back in.

## How it works

For every event with the `EXEC` flag, `upsmon` calls the script with the message text as arguments and sets the environment variables `NOTIFYTYPE` (e.g. `ONBATT`) and `UPSNAME`. The script picks an emoji, builds an HTML-formatted message and sends it via the Telegram Bot API (`sendMessage`) using `curl`.

## License

MIT – see [LICENSE](LICENSE).

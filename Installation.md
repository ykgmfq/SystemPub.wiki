# Installation

SystemPub is distributed as a [systemd system extension](https://www.freedesktop.org/software/systemd/man/systemd-sysext.html) (sysext) and installed via `systemd-sysupdate`.
You will need a running MQTT broker reachable from the host, and [sanoid](https://github.com/jimsalterjrs/sanoid) installed if you want ZFS snapshot monitoring.

## Download

Download the latest release from the [Releases page](https://github.com/ykgmfq/SystemPub/releases/latest).
Pick the asset matching your host architecture: `systempub-amd64-VERSION.tar.xz` or `systempub-arm64-VERSION.tar.xz`.

Place it in `/var/lib/extensions/` and rename it to `systempub.tar.xz` so systemd-sysext can find it:

```sh
cp systempub-amd64-VERSION.tar.xz /var/lib/extensions/systempub.tar.xz
systemd-sysext merge
```

Then enable and start the service:

```sh
systemctl enable --now systempub
systemctl status systempub
```

For keeping SystemPub up to date, see [[Automatic-updates]].

## Configuration

SystemPub reads its configuration from `/etc/systempub.yaml` by default.
Use the `-config` flag to specify a different path.

```yaml
mqttserver:
  host: mqtt://192.168.0.3:1883
loglevel: warn
```

For remote backup machines, you can connect to your broker over WebSocket if it is exposed that way:

```yaml
mqttserver:
  host: wss://mqtt.yourdomain.net
  username: backup1
```

The MQTT password is read from `/etc/mqtt_pw.txt`, which systemd loads as a [service credential](https://systemd.io/CREDENTIALS) named `mqtt`:

```sh
echo -n 'your_password' > /etc/mqtt_pw.txt
chmod 600 /etc/mqtt_pw.txt
```

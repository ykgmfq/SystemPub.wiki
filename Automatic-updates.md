## Automatic updates with systemd-sysupdate

`systemd-sysupdate` can pull new sysext images from GitHub Releases and apply them atomically.

### Transfer file

Create `/etc/sysupdate.d/systempub.transfer` with the following content, replacing `ARCH` with your host architecture (`amd64` or `arm64`):

```ini
[Transfer]
Verify=yes

[Source]
Type=url-file
Path=https://github.com/ykgmfq/SystemPub/releases/download/v@v/
MatchPattern=systempub-ARCH-@v.raw

[Target]
Type=regular-file
Path=/var/lib/extensions/
MatchPattern=systempub-ARCH-@v.raw
CurrentSymlink=/var/lib/extensions/systempub.raw
```

`@v` is the version placeholder systemd-sysupdate uses to compare installed vs available versions.
`Verify=yes` requires the release to include a `SHA256SUMS` file — see [Releases](../../releases).

### Checking for updates

```sh
sudo systemd-sysupdate list
```

### Applying an update

```sh
sudo systemd-sysupdate update
sudo systemd-sysext refresh
sudo systemctl restart systempub.service
```

### Automatic updates

Enable the built-in timer to check and apply updates on a schedule:

```sh
sudo systemctl enable --now systemd-sysupdate.timer
```

After an update is applied, restart the service to pick up the new binary:

```sh
sudo systemctl restart systempub.service
```

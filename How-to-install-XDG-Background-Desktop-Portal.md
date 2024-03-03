This guide contains a description on how to create a local install this application from source.

# Clone Git Repository and Install Binary

```sh
git clone https://github.com/robert-oleynik/xdg-desktop-portal-background.git
cd xdg-desktop-portal-background
cargo install --path .
```

You will find the `xdg-desktop-portal-background` binary inside `$HOME/.cargo/bin`.

# Register Background Portal

1. Create background portal at `$HOME/.config/xdg-desktop-portal/portals/background.portal`

  ```ini
  [portal]
  DBusName = org.freedesktop.impl.portal.desktop.background
  Interfaces = org.freedesktop.impl.portal.Background
  ```

2. Create D-Bus service at `$HOME/.local/share/dbus-1/services/org.freedesktop.impl.portal.desktop.background.service`:

  ```ini
  [D-BUS Service]
  Name = org.freedesktop.impl.portal.desktop.background
  Exec = $HOME/.cargo/bin/xdg-desktop-portal-background
  SystemdService = xdg-desktop-portal-background.service
  ```

3. Create Systemd service at `$HOME/.config/systemd/user/xdg-desktop-portal-background.service`:

  ```ini
  [Unit]
  Description = Portal Service (Background Implementation)
  After = graphical-session.target
  Requisite = graphical-session.target
  PartOf = graphical-session.target

  [Service]
  Type = dbus
  BusName = org.freedesktop.impl.portal.desktop.background
  ExecStart = $HOME/.cargo/bin/xdg-desktop-portal-background
  ```

# Add Background Portal to Existing Portals

To use this implementation of the background portal `org.freedesktop.impl.portal.Background=background`:

```ini
# $HOME/.config/xdg-desktop-portal/<de>-portals.conf
[preferred]
default = <de>
org.freedesktop.impl.portal.Backrgound = background
```
# Home Assistant

Home Assistant Container on the host network, so discovery (mDNS, SSDP) and
local push from Shelly, ESPHome and similar devices work. Bluetooth works
through the host's BlueZ over D-Bus.

```console
sudo cp homeassistant.container homeassistant.volume /etc/containers/systemd/
sudo systemctl daemon-reload
sudo systemctl start homeassistant
```

Then open `http://<host>:8123`, create the owner account and turn on
two-factor authentication. Restrict port 8123 with the host firewall.

The container install has no add-on store: run things like the ESPHome
dashboard or a Matter server as their own quadlets.

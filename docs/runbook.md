# Runbook

## A bin shows offline on the dashboard

1. Open the dashboard. If the page does not load, go to step 2. If it loads, go to step 4.
2. Log in to the VM and check the server:
   ```bash
   cd smartpin-cs247p/deploy
   sudo docker compose ps
   sudo docker compose logs --tail=100
   sudo docker compose up -d
   ```
3. If the logs show certificate errors, check that the DuckDNS domain still points to the VM's IP, then run `sudo docker compose restart caddy`.
4. If the logs show `bad signature` or `unknown device`, the key on the bin does not match the server. `DEVICE_HMAC_KEY` in `include/secrets.h` must match the bin's entry in `DEVICE_KEYS` in `server/.env`. Fix it and restart the server.
5. If the server gets nothing from the bin, unplug the bin and plug it back in. Open the serial monitor (115200 baud) and read the `Wi-Fi:` and `Server:` lines.
6. When it works again, check that the dashboard updates, and write down when the gap started and why.

## Common tasks

Update the server after a code change:
```bash
cd smartpin-cs247p && git pull
cd deploy && sudo docker compose up -d --build
```

Add a dashboard account:
```bash
sudo docker compose exec app python manage_users.py add <username> <device_id>
```

Add a new bin:
1. Generate a key: `python3 -c "import secrets; print(secrets.token_hex(32))"`
2. Put a new `DEVICE_ID` and the key in the bin's `include/secrets.h`, then upload the firmware.
3. Add `<device_id>=hmac:<key>` to `DEVICE_KEYS` in `server/.env`, then run `sudo docker compose up -d`.
4. Link the bin to an account: `sudo docker compose exec app python manage_users.py devices <username> <device_id>`

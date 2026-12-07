# Test plan

## 1. Server tests (automatic)

```bash
cd server
source .venv/bin/activate
pip install -r requirements-dev.txt
pytest
```

All 28 tests should pass. They check that:
- signed reports are saved, and unsigned, changed or unknown-device reports are rejected
- a report sent twice is only saved once
- the dashboard needs a login, and each user only sees their own bins
- passwords are stored as hashes

## 2. Hardware test (no Wi-Fi)

Upload `tools/servo-and-sensors-only/` with the Arduino IDE and open the Serial Monitor at 115200 baud.

| Test | Expected result |
|---|---|
| Put a hand within 10 cm of the lid sensor | Lid opens, then closes about 3 s after the hand leaves |
| Empty bin, lid closed, type `c` | Calibration saves the empty distance |
| Put trash in the bin | Fill % goes up |

## 3. End-to-end test

With the full firmware (`src/main.cpp`) and the server running:

| Test | Expected result |
|---|---|
| Power on the bin | Dashboard shows it online within 30 s |
| Open the lid by hand | Opening count goes up on the dashboard |
| Fill the bin past the full level | LED turns on, buzzer sounds, and the dashboard shows the full alert |
| Change the full level on the dashboard | Serial monitor prints the new level after the next report |
| Turn off Wi-Fi | Lid still works; dashboard shows offline after 45 s |
| Turn Wi-Fi back on | Bin reconnects by itself and reports again |
| Stop the server, then start it again | Bin starts reporting again without a restart |
| Unplug the bin and plug it back in | Dashboard counts one reboot and data continues |

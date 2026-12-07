# Architecture decision records

## ADR 1: Arduino UNO R4 WiFi instead of the ESP32

**Problem.** The HC-SR04 sensors need 5 V. The ESP32 pins only take 3.3 V, so each echo line would need a level shifter.

**Decision.** Use the Arduino UNO R4 WiFi. It has 5 V pins and built-in Wi-Fi.

**Trade-off.** It costs more than an ESP32 and draws more current, because it has two chips (the main MCU and a separate Wi-Fi module).

## ADR 2: Wi-Fi with HTTPS

**Problem.** The bin is used indoors and needs to send small reports to a server.

**Decision.** Use the board's Wi-Fi and send JSON over HTTPS every 10 seconds.

**Trade-off.** Wi-Fi uses more power than BLE or LoRa, but the bin runs on USB power, so this is fine. LoRa would need a gateway, and BLE would need a phone or hub nearby.

## ADR 3: Cloud server instead of a laptop

**Problem.** A laptop server can sleep or leave the network, which would break the 72-hour test.

**Decision.** Run the server on a small cloud VM with Docker. Caddy gets a free HTTPS certificate from Let's Encrypt, and DuckDNS gives us a free domain.

**Trade-off.** More setup than running `python app.py` on a laptop. The laptop setup still works for local testing.

## ADR 4: HMAC signatures instead of the ATECC608A

**Problem.** The server must only accept reports from our own bin.

**Decision.** The bin signs each report with HMAC-SHA256 using a secret key that only the bin and the server know. The server rejects reports with a missing or wrong signature.

**Trade-off.** The key is stored in the board's flash, so someone who steals the board could read it. The ATECC608A would keep the key inside the chip. The server can already check ATECC608A (ECDSA) signatures, so switching later only needs firmware changes.

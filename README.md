# GBA Wireless

I’m working on a way to control Bluetooth Low Energy (BLE) peripherals from a Game Boy Advance while keeping the handheld and Nintendo Wireless Adapter stock. The GBA runs the controls, the original adapter carries button events over Nintendo’s RFU link, and a separate bridge handles Bluetooth.

## Link port and radio

```mermaid
flowchart LR
    A["GBA A"] <-->|"Link port · serial"| B["Wireless Adapter A"]
    B <-->|"Nintendo RFU · radio"| C["Wireless Adapter B"]
    C <-->|"Link port · serial"| D["GBA B"]
```

- **At the port.** The six pins carry power, ground, clock, serial data in and out, and the SD control line. The GBA exchanges a fixed `NINTENDO` handshake with its own adapter at startup. The library calls this state `AUTHENTICATED`.
- **Over the air.** One adapter advertises a session and the other joins it. The higher-level `LinkWireless` library adds packet IDs, checksums, and retransmission for delivery. The documented handshake and delivery checks provide no cryptographic proof of sender identity.

## Bench milestones

1. **Establish the RFU baseline.** Send a numbered button event between two stock GBAs and have the receiving program echo the sequence number. Measure round-trip latency and check how the session recovers after a disconnect.
2. **Bring up the bridge.** Replace the receiving GBA with a bridge that can join the RFU session and acknowledge the same event.
3. **Verify the full path.** Press **A** on the GBA and have the bridge write to a BLE characteristic that switches an LED.

## References

- [gba-link-connection](https://github.com/afska/gba-link-connection/tree/master) and its [wireless adapter protocol notes](https://github.com/afska/gba-link-connection/blob/master/docs/wireless_adapter.md)
- [LinkRawWireless.hpp](https://github.com/afska/gba-link-connection/blob/master/lib/LinkRawWireless.hpp) for RFU session and packet handling
- [LinkWirelessMultiboot.hpp](https://github.com/afska/gba-link-connection/blob/master/lib/LinkWirelessMultiboot.hpp) for loading a test ROM onto a second GBA over the wireless link

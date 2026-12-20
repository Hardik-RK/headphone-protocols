# Sony ULT Wear (WH-ULT900N) ANC and ambient sound commands

Message layout as documented by [Gadgetbridge](https://gadgetbridge.org) for Sony headphones.

## Channel

Look up the RFCOMM channel in the SDP record for this service:

```
956C7B26-D49A-4BA8-B03F-B17D393CB6E2
```

## Frame

```
3E | type | seq | length (4 bytes, big-endian) | payload | checksum | 3C
```

- `type`: `0C` for a command, `01` for an acknowledgement.
- `checksum`: sum of every byte from `type` to the end of the payload, modulo 256.
- Escaping: between `3E` and `3C`, a byte equal to `3C`, `3D` or `3E` is sent as `3D` followed by the byte AND `EF`. To decode, take the byte after `3D` and OR it with `10`.

## Sequence numbers

- Send one command, then wait for the headphones' acknowledgement. Use the `seq` it carries for your next command. Start at `00`.
- When the headphones send you a message, reply with an empty acknowledgement whose `seq` is `1 - their seq`.

## Payloads

Send the init payload first after opening the channel.

| Action | Payload | Whole frame with `seq` = `00` |
|---|---|---|
| Init | `00 00` | `3E 0C 00 00 00 00 02 00 00 0E 3C` |
| Read mode | `66 17` | `3E 0C 00 00 00 00 02 66 17 8B 3C` |
| Noise cancelling | `68 17 01 01 00 00 14` | `3E 0C 00 00 00 00 07 68 17 01 01 00 00 14 A8 3C` |
| Transparency (ambient) | `68 17 01 01 01 00 14` | `3E 0C 00 00 00 00 07 68 17 01 01 01 00 14 A9 3C` |
| Normal (off) | `68 17 01 00 00 00 14` | `3E 0C 00 00 00 00 07 68 17 01 00 00 00 14 A7 3C` |

In the set command the fourth byte is on/off, the fifth selects ambient sound, and the last is the ambient level (`14` = 20).

A reply starting `67 17` (answer to a read) or `69 17` (changed on the headphones) holds the mode: fourth byte `00` means off; otherwise fifth byte `01` means transparency and `00` means noise cancelling.

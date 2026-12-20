# realme Buds Air7 ANC and transparency commands

From a Bluetooth HCI capture of the realme Link app.

Open RFCOMM channel 12 and write 12 bytes. There is no checksum.

```
AA 0A 00 00 04 04 <seq> 03 00 01 01 <mode>
```

`seq` is any byte; change it for each command.

| Mode | `mode` |
|---|---|
| Normal | `01` |
| Transparency | `02` |
| Noise cancelling, mild | `04` |
| Noise cancelling, max | `08` |
| Noise cancelling, moderate | `10` |
| Noise cancelling, smart | `20` |

The buds reply with the same `seq`:

```
AA 08 00 00 04 84 <seq> 01 00 00
```

I don't know the command for reading the current mode.

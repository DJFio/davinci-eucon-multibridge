# Multibridge

Multibridge is a local hub for color-grading hardware. It takes events from physical controls, routes them through a shared message bus, and drives DaVinci Resolve as a native Mini Panel or Micro Color panel.

The usual setup is an Avid Artist Color (formerly Euphonix MC Color) on the LAN, talking straight to this program. EuControl drivers are not needed. Mapping, screens, and status live in a browser.

![Multibridge widgets page with encoder labels, Mini panel screens, and Resolve panel buttons](screenshot.png)

The Widgets page is convenient to drive from a touch device such as an iPad.

## What it is for

Avid EuControl does not need to be installed. Multibridge talks to Artist Color directly: it finds the panel, reads its buttons, encoders, rings, and trackballs, and sends those events to Resolve. Labels and button lamps come back to the panel OLEDs.

Resolve sees a real Mini or Micro Color panel. The emulation uses the same panel protocol Resolve already speaks.

An Xbox pad on macOS is an experiment: the same hub can map its buttons, sticks, and triggers onto Resolve controls.

## What it can do

- Discover Artist Color with Bonjour, or connect to a manual address
- Keep a TCP session with the panel, draw the six OLEDs, and light the button LEDs
- Advertise a native DaVinci Mini or Micro Color panel and speak Resolve’s panel protocol over UDP
- Remap each physical control to a Resolve control or to another module
- Serve a local web UI: widgets, module pages, live status, config download and upload
- Drive the Widgets page from a touch device such as an iPad
- Experimentally read a wired or Bluetooth Xbox pad on macOS

## Modules

**Eucon** holds the Artist Color session. It finds the panel, reads every control, and writes OLED text and button lamps. Prev Page and Next Page on the panel change the encoder page. Each control can be remapped on the Eucon page. The panel talks to this module over the network; EuControl is not installed.

**BPNP** is the Resolve side. It announces itself as a native Mini or Micro Color panel, opens a UDP session with Resolve, and shows the screens Resolve sends. Presses, encoder steps, and trackballs go to Resolve. Incoming labels and lamps go back through the hub to Artist Color.

**Xbox** is experimental. It reads an Xbox pad on macOS. Buttons go out on press and release. Sticks and triggers go out while a target is set. Stick sign and scale are settings on the Xbox page. macOS needs Input Monitoring for this program. On Linux and Windows the module stays idle.

## Run

Pick the binary for the machine:

| File | Platform |
| --- | --- |
| `multibridge-darwin-arm64` | macOS Apple Silicon |
| `multibridge-darwin-amd64` | macOS Intel |
| `multibridge-linux-amd64` | Linux x86-64 |
| `multibridge-linux-arm64` | Linux ARM64 |
| `multibridge-windows-amd64.exe` | Windows x86-64 |
| `multibridge-windows-arm64.exe` | Windows ARM64 |

On macOS and Linux, mark the file executable and start it:

```sh
chmod +x multibridge-darwin-arm64
./multibridge-darwin-arm64
```

The console prints the page address. The default is [http://127.0.0.1:8421](http://127.0.0.1:8421). To open Widgets from an iPad on the same network, set Listen on the Hub page to an address the iPad can reach.

Settings are stored in `~/.config/multibridge/config.json`. Optional flags: `-http ip:port`, `-config path`, `-v` for the message log.

## License

The binaries are proprietary. You may download and run them. See [LICENSE](LICENSE).

Third-party components keep their own licenses. See [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES).

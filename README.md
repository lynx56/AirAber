# AirAber

A watchOS sample: an iPhone app with an Apple Watch companion that shows flight details, a boarding pass with a QR code, and a watch face complication. Based on the Air Aber app from the raywenderlich.com watchOS tutorials.

## Structure

| Folder | Contents |
|---|---|
| `AirAber` | iPhone app |
| `Watch`, `Watch Extension` | Watch interface, flight screen, complication controller |
| `Shared` | `Flight` model and sample `Flights.json` |
| `Vendor/QRCode` | QR code generation for the boarding pass |

## Running

Open `AirAber.xcodeproj`, choose the Watch scheme and a paired iPhone + Apple Watch simulator.

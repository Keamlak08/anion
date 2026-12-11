# anion journal

#### dec 9, 2026

**time spent:** 5.5h

whole day of planning. nothing in kicad that stuck, just figuring out what this laptop actually is before i draw anything.

the base is anyon_e, byran huang's laptop ([github.com/byrantech/laptop](https://github.com/byrantech/laptop)). i'm treating anion as a fork of it. where his design works i keep it, and where i think i can do better (the module, wifi, cooling) i change it.

**the brain.** i'm using a COM Express module instead of putting the chip on my own board. a snapdragon is a huge bga part with ram right next to it and i'm not routing that on my first laptop. i went with the advantech SOM-6820, snapdragon x elite with soldered ram. soldered ram is fine with me, it's faster and it's one less thing that can come loose. it's COM Express compact type 6, so 95 x 95 mm with two 220 pin connectors underneath. the carrier has to take a snapdragon x2 elite module later with no changes, and since it's the same standard it should.

i dropped the gpu for v1. before this the board was "gpu ready", but nothing about running a gpu on this platform is proven and it was eating space and money. gpu and wireless charging go to v2 once i know a gpu even works with it.

**sizing first.** i decided not to touch schematics until every part had a real size. so i made a table of every part with its dimensions. the big ones:

- display: samsung ATNA40CU06-0. 14", 16:10, 2880x1800, 120hz oled over eDP. i want it to feel like a macbook pro. it's still sold new, about 305 x 196 mm.
- batteries: the exact packs anyon_e uses, 4x batteryspace PL5467100 in 4S1P, 62.8 Wh. i looked at 74 Wh options, but using byran's packs means his power board works unchanged, and that's worth more to me than 11 Wh right now.
- fans: 2x sunon EG50050S1-C711-S9A blowers (66.9 x 65 x 5.6 mm) with pwm and tach. anyon_e has one generic 2 pin fan with no tach, so it can't even tell if the fan is spinning.
- keyboard: anyon_e's 78 key layout, not scaled. the pcb is 262.5 x 109.5 mm and it fits the deck with about 28 mm left on each side.

that put the chassis at 318 x 226 x ~17.5 mm. a macbook pro 14 is 312.6 x 221.2 x 15.5, so i'm a few mm bigger everywhere to leave room for cnc and putting it together.

height was the scary part. by the COM Express spec the top of the module's heatspreader sits 18 mm above the carrier (5 mm connector + 13 mm module). put the keyboard on top of that and the laptop is around 24 mm thick. so the stock heatspreader is gone and a custom copper cold plate sits right on the soc. stacking everything up (bottom shell, carrier, connector, module, soc, ptm7950, cold plate, heat pipe, keyboard pcb, switches) gives 17.5 mm with zero margin. that's tight, and it depends on the soc height, which i don't actually know. advantech's 2d/3d drawing is behind a myadvantech login. for now i'm using the hole and connector positions from antmicro's open COM Express baseboard and guessing the soc height until i get the real drawing.

**charging.** i really wanted all 3 usb-c ports to charge. i went through what that takes (a pd controller on every port and logic to pick the strongest charger) and it's a lot of new circuitry i've never built, sitting right in the power path. if that goes wrong it takes the whole board with it. so i dropped it and went anyon_e's way: one charging port through the HUSB238 on his power board. the one thing i'm adding is data. on anyon_e the charge port's D+/D- only go to the HUSB238, so the port is power only. on anion that port (usb-c 3, rear right) also carries usb data.

layout ended up like this. carrier board across the back. 4 batteries side by side along the front. power board sitting on battery 4 at the front right. the charge port is on the carrier at the rear right like a normal laptop, with a short cable to the power board.

**power budget.** idle is ~7.8 W, heavy load ~74 W (6.6 A from an almost empty 11.2 V pack), worst case ~122 W. worst case never fits on battery because the packs are good for 8 A, so the ec caps it around 89 W on battery. that turned into a short list of power board changes:

- J1 usb-c becomes a 6 pin cable header for the charge port
- a second 10 pin battery connector next to J3 so the link can carry 10 A
- BMS shunt R20 from 15 to 4 mΩ, gauge shunt R9 from 10 to 5 mΩ
- J5 goes from 2 pins to 4 to add PROCHOT_N and CHRG_OK

i also mapped where the fast lanes go. SSD0 gets PCIe 0-3 (gen4), SSD1 gets the PEG lanes 0-3, wifi gets PCIe 4. wifi is the qualcomm QCNCM865 because it has windows on arm drivers. usb-c 1 and 2 get usb3 and displayport through a TPS65988 and two TUSB1046.

i also picked an RP2350 to handle the keyboard, touchpad and webcam mics, and framework parts for the touchpad, webcam and speakers. that changed the next day.

**restarting the repo.** i had a generated kicad carrier project with 14 sheets already laid out. it looked done, but i didn't understand half of it and couldn't have fixed it if something was wrong. so at the end of the night i deleted the old repo. from here i'm rebuilding one step at a time, and every file that goes in is something i actually went through.

#### dec 10, 2026

**time spent:** 6h

first half of today was finishing the plan. second half was the first real schematic work.

**finishing the parts.** i looked at the framework picks again and didn't love them. i want the best stuff out there, and anything that can talk usb is fair game.

- touchpad: the haptic synaptics pad from the surface laptop studio (model 1964), driven by an ESP32-S3 running the open source ESP32-Haptic-Precision-TouchPad firmware. windows sees it as a precision touchpad and it does the haptic click. it's the closest thing to a macbook trackpad i could find. backup is the framework 13 pro piezo haptic pad if parts and a pinout show up.
- webcam: an oem rgb + ir module so windows hello face login works. no fingerprint reader. i still have to probe the pinout.
- speakers: framework 13 pro speakers with 2x TAS2563 smart amps.
- keyboard: exactly anyon_e's. it's wireless (nRF52840), has its own thin lipo on the bottom of the pcb so it adds no thickness, and connects to the laptop over 4 pogo pins. since the keyboard has its own chip, the RP2350 from yesterday isn't needed anymore.

the audio chip and anything else that needs the full SOM-6820 datasheet is on hold because i don't have that datasheet. the power board doesn't care about the module at all, so that's where i started.

**repo.** made a fresh repo, keamlak08/anion, gplv3. structure copies anyon_e: one folder per board (power/, carrier/, keyboard/, touchpad/, lid/, chassis/, docs/) and one shared lib/. kicad 10.

for the power board i forked byran's project as-is in one commit and then did each of my changes as its own commit. that way the history shows exactly what i changed from his design.

- **readme + gitignore**
- **shared lib with anyon_e's power board parts.** only his custom parts: 5 symbols, 6 footprints, 5 step models. stock parts come from kicad's built in libraries. it's sorted by type (lib/symbols, lib/footprints, lib/3dmodels) and the boards point at `${KIPRJMOD}/../lib`.
- **fork anyon_e power board.** his files with only the library names and 3d model paths changed. i opened and saved it in kicad 10 first so it's in the new format.

ERC on the fork came back 0 errors, 119 warnings. almost all of them are lib_symbol_mismatch, which is kicad 10 saying the symbols saved in the file don't match its newer library versions. harmless, but i'll clean them up.

**the changes.** the first one i tried was swapping the ESP32-S2-MINI-1 footprint for the S3-MINI-1. kicad 10 doesn't ship an S3-MINI-1 footprint, and the pads on both modules are identical (only the origin is off by 2.55 mm). so i kept the stock S2 footprint and skipped it.

then the real ones, one commit each:

1. **shunts.** R20 (shunt for the BQ7791501 battery protector) went from 15 to 4 mΩ (RLP25FEER004). R9 (shunt for the LTC2943 gauge) went from 10 to 5 mΩ (FMF25FPJR005-LH). the protector trips on the voltage across its shunt, so a smaller shunt means it trips at a higher current, ~8.75 A now instead of cutting out under load. same idea for the gauge, it can measure up to 10 A now. the note on the sheet went from "5A max" to "10A max".
2. **byran's @fix notes.** he left two notes on his own schematic for things he would fix. VDD (what the carrier runs off) now comes from the BQ25713's VSYS output, and the gauge shunt moved into the battery path. the path is now VDD -> Q8 (battery fet) -> R37 -> BAT_GAUGE -> R9 -> PACK+. before this the gauge wasn't seeing all the battery current, so the percentage would drift.
3. **J5 to a 4 pin JST SH.** pin 1 SDA, 2 SCL, 3 PROCHOT_N, 4 CHRG_OK. the ec on the carrier needs PROCHOT_N to throttle the soc fast when the battery can't keep up, and CHRG_OK to know a charger is plugged in.
4. **second battery out.** J6 "BATTERY OUT 2" is a copy of J3 placed right next to it. PicoBlade 10P, pins 1-5 VDD, 6-10 GND. one PicoBlade can't carry 10 A, two side by side can.
5. **J1 usb-c swapped for a pico-lock charge header.** J1 is now "CHARGE IN", a molex Pico-Lock 504050-0691 6 pin. pins 1-2 VBUS, 3 CC1, 4 CC2, 5-6 GND. the real usb-c port moves to the carrier. R1, the shield resistor for the old port, is gone. the HUSB238's D+/D- are no connect now. the tradeoff is the HUSB238 can't detect old non-pd chargers anymore, but pd chargers work the same and the data lines go to the carrier instead, which was the whole point.

that's every power board change i planned.

![power board schematic after today's changes, orange is what i changed](docs/journal/2026-12-10-power-overview.png)
*the whole power board after today. orange is what i changed: J1, J5, J6 and the two shunts R9 and R20.*

![J1 charge in header wired to the HUSB238](docs/journal/2026-12-10-charge-in.png)
*the new CHARGE IN header. VBUS and CC1/CC2 still go to the HUSB238, its D+/D- are no connect now.*

next: update symbols from library to clear the warnings, check every net against the last commit so nothing broke, then move on to the carrier.

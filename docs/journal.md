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

![power board schematic after today's changes, orange is what i changed](journal/2026-12-10-power-overview.png)
*the whole power board after today. orange is what i changed: J1, J5, J6 and the two shunts R9 and R20.*

![J1 charge in header wired to the HUSB238](journal/2026-12-10-charge-in.png)
*the new CHARGE IN header. VBUS and CC1/CC2 still go to the HUSB238, its D+/D- are no connect now.*

next: update symbols from library to clear the warnings, check every net against the last commit so nothing broke, then move on to the carrier.

#### dec 11, 2026

**time spent:** 6h

went past midnight both ends of this one. started by finishing the power board, then forked the keyboard, changed my mind on the touchpad, and started the carrier.

**finishing the power board.** the 119 lib_symbol_mismatch warnings from yesterday went away with tools > update symbols from library in kicad. updating symbols can quietly move pins around if a library symbol changed, so before committing i checked every net in the schematic against the last commit. 0 pins changed nets, so the update was clean. committed it as "erc fix". the power board schematic is done for now. the pcb comes later.

**keyboard.** i had a few options for what to do next: carrier power rails, the touchpad, the keyboard, or the power board pcb. i went with the keyboard because i'm using byran's keyboard exactly, so it's the same move as the power board. fork it as-is, nothing to design yet.

it went in two commits. first the lib parts. his BQ21040 (the charger for the keyboard's own lipo) and ESDR0502N (usb esd) symbols came out of the nRF52840 sheet's cache since he didn't have them in a library. footprints for the cherry ulp switches, the 2.4 GHz meander antenna, M2 holes, a tiny net tie and a couple of packages. 3d models for the switch and keycaps. the keycap files had a `#` in the name, which kicad doesn't like in paths, so i renamed them.

then keyboard/ itself: the root sheet, key_matrix and nRF52840 sheets, the pcb, protector/ (byran's separate little battery protector board for the keyboard, its own project) and plate/ with his plate dxf and ai files. i left out an orphan battery_protector sheet that nothing referenced, his exports, the xlsx and an _old folder. same as the power board, only library nicknames and 3d paths changed.

i also never committed the lib readme and license file from the first lib commit, so byran's MIT notice had no home in the repo. it's LICENSE-anyon_e at the root now. it says power/, keyboard/ and parts of lib/ are forked from anyon_e and then has his license word for word.

**touchpad, round two.** the plan was the surface laptop studio haptic pad with barryblueice's ESP32 project (ESP32-S3 + the synaptics pad + a CS40L25 haptic driver). the firmware is on github but the hardware is only an easyeda pro project on oshwhub, so i'd have to import that into kicad first. the more i looked the less i liked it. it's someone else's reverse engineering of a surface part, the haptics are a whole extra driver, and if the pad stops being available i'm stuck. too much risk for the part you touch the most.

anyon_e used an azoteq PXM0057-401. glass, usb precision touchpad, mechanical click, and it just shows up in windows. it's end of life now, but azoteq still makes touchpads, so i wrote them. one email to info@azoteq.com and a more personal one to john todd, who runs their pc touchpad business. i'm asking if they have any PXM0057 left or could do a small run of something close: around 120 x 75 mm glass, usb ptp, click anywhere, 5 V, fpc, thin, 1-3 units. they're drafts, i still need to send them. if azoteq says no there's the cirque TM105065 (usb ptp, 105 x 65 mm, they do samples) or a framework 13 pad with an RP2040 bridging it to usb.

**carrier power.** this was most of the night. the SOM-6820 datasheet says the module wants a fixed 12 V main input and a 5 V standby input (4.75-5.25 V). everything on the carrier comes from VDD off the power board, which swings from 11.2 V (empty) to 17.6 V (full charger). so 12 V has to be a buck-boost, since VDD can be below and above it.

the rail tree i locked in, all from VDD:

- VCC_12V, ~6 A. module main power.
- 5V_ALW, ~3 A, always on. module standby and the ec.
- 3V3_ALW, off 5V_ALW. the ec and pullups.
- 5V_SW, ~6 A, only on when the laptop is running. usb-c 1-2 5 V out, fans, webcam, touchpad, amps.
- 3V3_SW, ~8 A, only on when running. both ssds, wifi and panel logic, each behind its own load switch so the ec can power cycle one without the others.

picking the 12 V chip took the longest and i went in a circle. started at the TPS552892. moved to the TPS55288 because it has a 16 A switch and can do ~100 W, but it needs two external fets on the buck side, so i moved to the TPS55289, which is fully integrated with 8 A. then i read the datasheet properly. the TPS55289's output stays off until you set it over i2c, and its default is ~20 V. if the ec firmware ever messes that up, the module gets 20 V on a 12 V input. so i went back to the TPS552892. its output is set by two resistors, it comes up at 12 V every time, and the ec only has to flip EN. no firmware in the path of the most expensive part in the laptop.

the rest:

- 5V_ALW: TPS62933P, 500 kHz. it idles at about 12 uA, which matters because this rail is on even when the laptop is off.
- 3V3_ALW: TLV62569, small 2 A buck off 5V_ALW.
- 5V_SW: LM61460, 6 A, 400 kHz.
- 3V3_SW: TPS56A37, 10 A, 500 kHz.
- 2x TPS22976 dual load switches for 3V3_SSD0, 3V3_SSD1, 3V3_WLAN and 3V3_PANEL, 1 nF on CT for a ~1.8 ms ramp so they don't slam the rail.

every EN_ line has a 100k pulldown so no rail comes up until the ec boots and says so. every PG_ line is pulled up to 3V3_ALW so the ec can read them.

for structure i made the carrier a fresh project in the style of byran's motherboard. subsheets connect up to the root through hierarchical pins, and the root wires them into the module connector. he didn't have a power sheet, the regulators sat on the root, so i did the same. the root is A2 now so it all fits. the 12 V divider is 100k/11k, which gives 12.1 V. the TI parts that kicad doesn't have got custom symbols in lib/symbols/anion_carrier.kicad_sym.

the first version of the sheet was all net labels. every cap and resistor sat by itself with a label on it. it technically works but it's unreadable and looks nothing like byran's. so i redid it with real wires: input caps on a VDD bus with a GND bus under them, dividers and boot caps wired straight to their pins, and labels only for signals that actually leave the area (EN_ and PG_). rails are power symbols. i gave the custom symbols some empty pin rows so the parts fit between pins. i also left the TPS552892's EXTVCC open so it runs off its internal ldo.

commits: "carrier project + vdd inputs" (the project, two PicoBlade 10P VDD inputs that match J3 and J6 on the power board, and a VDD led), then "carrier power rails". i committed the power parts twice by accident, reset back one and redid it as one commit.

![the carrier's power section, every rail from VDD](journal/2026-12-11-carrier-power.png)
*all the carrier rails. 12 V top left, 5V_ALW and 3V3_ALW top right, 5V_SW and 3V3_SW bottom, load switches bottom right.*

![TPS552892 12 V buck-boost with its parts wired in](journal/2026-12-11-vcc12v.png)
*the 12 V buck-boost up close. input caps on the VDD bus, the 100k/11k divider on FB, 7.87k + 4.7 nF on COMP.*

next: footprints for the four TI packages that kicad doesn't have, check every regulator's values against its datasheet again, run ERC. and send the azoteq emails.

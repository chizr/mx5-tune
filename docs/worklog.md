# MX-5 NB turbo tune — worklog

Last updated 2027-01-02.

## Where things stand (handover)

Start here in a new session, then read `CLAUDE.md` for the rules. Detail for everything below is in the change log, findings and open items further down.

### In the car now

- **In the car:**
  - **v25 + live idle edits (2026-11-23: warm Idle OL Duty 28%, add-only spark scatter; Exit Idle Duty back at 25; saved by Chris as a desktop .mecal)**.
  - **v27 burned 2026-11-25** (hot idle on target: 1,209 rpm, AFR 14.70, trim 1.01).
  - **Next: burn v29** (v28 plus CAN at 500 kbps; v28 = Knock RPM Min. 1,600, warm-up idle duty up, warm-up enrichment down). Set the MFD15 to 500 kbps at the same time and power-cycle the ECU, or the display goes blank, then a cold warm-up log, then `meite_check check` and a warm-up idle log; base (map switch working, driven 2026-10-31, ~26 min street; run `meite_check check` to confirm the rest).
  - The switch is the old **AC button on the dash**, wired to ground on Dig In 2: **button out = Primary (map 1, normal boost), pressed in = Secondary (map 2, lower boost; not spring-only, see Next steps)**. Leave it out for normal driving. Rollback: v24, then v16, v12.

### File burns and oil-pressure protection

- **⚠ File burns drop oil-pressure protection (confirmed twice):**
  - after the v20 file burn the ECU had EPS: Oil, Oil Pressure "Enabled" = No again (`EPS Oil Press Status` 0 all through both 2026-10-21 logs, against 5 on 2026-10-18), although the file has Yes. Same as the v16 burn on 2026-10-17.
  - Setting it in MEITE's UI while connected and burning fixes it; a file burn undoes it.
  - Likely cause: the two settings both named "Enabled" (Oil Temp. No, Oil Pressure Yes) are matched by name, so the pressure flag takes the temperature flag's No. **Every file burn: re-enable Oil Pressure in the UI, burn, then `meite_check check` and `working`, and confirm status 5 in a short log.**
  - Worth reporting to Motorsport Electronics.
  - Workaround from v21/v22: Oil Temp. is enabled too (limits 130 °C / −30 °C), so both flags are Yes; **confirmed 2026-10-25: oil pressure protection stayed on through three file burns (v24 twice, plus the GPT test burns)**, so the duplicate-name explanation holds.
  - Keep the check anyway.

### Next steps

- **Next driveway session (stationary, engine warm):**
  - (1) *Done: oil protection stayed on through three file burns, 2026-10-25.* Original step: burn v23 from the file, run `meite_check check` + `working`, short idle log: `EPS Oil Press Status` should read 5 without any UI fix (tests the duplicate-name theory);
  - (2) *Done 2026-10-25: 300° is best.* Original step: **idle injection angle sweep**: fan off, steering straight, no loads, PC log running; edit only the 1,000 rpm cell of `Inj. Angle` live: 300 → 360 → 420 → 240 → 300°, 60 s each (judge after 15–20 s), note the clock time of each change.
  - Compare idle rpm at fixed duty, rpm and AFR steadiness, lambda trim. Only if MEITE applies table edits live; if each step needs a burn, skip it (every burn risks oil protection).
  - (3) ~~Wastegate arm/rod and signal hose~~ OK (Chris, 2026-10-25).
  - (4) Optional BOV bench: inlet + reference together to ~15 psi.
  - (5) *Done 2026-10-25: a GPT can replace the injection angle but not the knock threshold (see the GPT item under Calibration).* Original step: **GPT override test, engine OFF, key on** (manual: GPTs "can overwrite an array of variables", but only the 2095–2098 trims are recommended; 1026/701 are firmware results, so test whether a GPT write sticks): GPT 2D 1 = Data, Tbl In = TPS, Output = `Inj. Angle Final` [1026], table 0% → 300, 100% → 400; GPT 2D 2 = Data, Tbl In = TPS, Output = `Knock CLT Scaling` [701] (that channel is the coolant-scaled knock threshold in counts, e.g. 800 cold, 400 warm, not a multiplier), table 0% → 400, 100% → 900.
  - Set in the UI, burn, PC log 30 s while slowly pressing the pedal 0 → 100 → 0.
  - Read: `Inj. Angle Final` and `Knock Acc. Lvl.` follow TPS = the GPT replaces the value; stay put = firmware overwrites it; flicker = race, don't use.
  - **Then set both Out links back to Dummy (or burn v23 from the file) before starting the engine**: a pedal-driven knock threshold must never be driven.
  - Send the log; I'll check the GPT links in MEITE's working copy are back to Dummy [3000].
- **Spring test (v20):** *(how to run it now: see the corrected entry below)*
  - fresh fuel, closed road, 3rd gear, full throttle ~2,500 → ~5,500 rpm, two or three runs; record PC log + Comms Log (`meite_comms`) + Dragy (`tools/dragy.py`).
  - Read off the purple spring's opening point and spring-only plateau.
  - On the normal calibration afterwards (was v19; now the latest version): if at WOT `Boost Final Duty` reaches 0% while MAP is still above 160 kPa, swap back to the green spring; if MAP levels at ~160 with duty 0–40%, purple is fine. Then dial boost up in steps as knock allows.
- **Spring test (corrected 2026-10-31):**
  - map 2 is **not** spring-only.
  - On the first drive the solenoid started each boost event at 23–34% duty on map 2 (the PID's I term carries over and only unwinds ~6%/s), so it's a lower-boost map, not a 0% map.
  - For a true spring-only run set Boost Settings Mode = Manual Duty in MEITE (PWM Manual Duty is already 0), which goes straight to the ECU, or load v23; then set it back to Closed Loop. Closed road, track or dyno only.
  - Next calibration idea: a dash light for map 2 via a GPT PWM on a spare LS output (needs a reachable pin).
  - **After every load** run `tools/meite_check.py check` with MEITE connected; `working` only if its file is newer than the load.
- **Next calibration work:**
  - (1) spring test and first fresh-fuel knock/boost logs (written for v19; now use the latest version);
  - (2) fill VE gaps with 20 s steady holds (5th/6th on flat roads and gentle hills, 3rd at 60–75 km/h);
  - (3) boost initial-duty table and PID once the spring is known;
  - (4) cold-idle CLT trim (closed loop hits −10% briefly), return-to-idle dip;
  - (5) ~~gear detection using Dragy speed vs VSS~~ done, confirmed on the 2026-10-31 drive;
  - (6) dyno: det cans, boost VE and timing.

### Waiting on Chris

- **Waiting on Chris:** burn v29 (includes v28), set the MFD15 to 500 kbps, and log a cold warm-up; Forge purple spring running pressure; boost leak test.

### Boost and BOV

- **Boost now works:**
  - the BOV was the leak (deleted for the 2026-10-18 drive: 185 kPa, against 113–127 kPa before).
  - Part-throttle boost now 125–145 kPa from 3,000 rpm at 20–40% TPS.
  - (Confirmed in hindsight: on 2026-10-17 with the old BOV setup the solenoid sat at 80% and MAP still stopped at 123 kPa.)
  - **BOV refitted 2026-10-21 with a new vacuum line**: same GFB Mach 2.
  - Chris's bench test 2026-10-21: 20 psi into the **reference** port holds (hiss above ~20 psi); stripped, O-ring good.
  - So the reference chamber doesn't leak boost at anything we run (cap 160 kPa ≈ 8.5 psi; cut 190 kPa ≈ 13 psi).
  - That test doesn't load the valve seat: on the car boost acts on both the valve face and the piston top, so it holds by balance, with the spring setting the opening point.
  - The likelier old leak was the old reference line or its fittings (a split hose leaks manifold boost and also removes the boost assist), fixed by the new line.
  - Checked by Chris 2026-10-25: it sits open under idle vacuum and closes when the throttle opens, so the reference line works and it will vent on lift-off.
  - Still optional: inlet and reference pressurised together to ~15 psi.
  - Preload: set after the spring test, tightest without flutter on a sharp lift, then back off a little; count turns.
  - Not settled yet whether it holds: the 2026-10-21 logs are spring-only (v20) and the boost was only short bursts, mostly in 2nd (longest 3.4 s, 2,380 → 4,910 rpm at median 66% TPS) and only 1.3 s in 3rd (2,750–3,200 rpm, briefly 100% TPS, 115 kPa before lifting), which reached 117–126 kPa and then sagged to 110–115 kPa at 4,200–4,700 rpm.
  - There's no spring-only reference with the BOV deleted to compare against (on 2026-10-18 closed loop added duty from 105 kPa).
  - The v20 3rd-gear WOT runs decide it: a plateau near ~150 kPa means the BOV holds and the purple spring opens about where claimed; ~120–125 kPa means a leak or a lower spring opening, so repeat once with the BOV port blanked to tell which.

### Knock and engine health

- **Knock (main risk):**
  - every boost entry still trips knock control on fresh fuel with v19's timing (2026-10-21: three boost episodes, −8° within 0.1–0.5 s, cyl 2/3 alternating, 2,960–4,330 rpm × 105–126 kPa, base 17.5–27°).
  - But the readings don't respond to timing: at 2,900–4,400 rpm × 108–135 kPa, raw knock median 388 with 6–8° retard (final 12.4°) against 378 with none (final 22°), and per-cylinder peaks unchanged.
  - Real detonation should fall away with 8–10° less timing, and 12° at 120 kPa on 98 is very unlikely to knock, so most of these events look like load-dependent noise crossing an rpm-only threshold (`Knock Acc. Val.` 370–480 at 2,500–4,000 rpm).
  - Not proven; det cans decide.
  - Meanwhile don't add timing; the cost is ~8° retard on every boost entry (slower spool, hotter exhaust).
- **Engine health:** compression 195–210 psi cold, even; plugs even light brown, no flecks; crankcase breathing mild; idle steady. No sign of ring or land damage.

### Fuel system

- **Fuel:**
  - old tank siphoned out 2026-10-19; 5 L fresh 98 added (reported 2026-10-20), then **+10 L BP Ultimate 98 on 2026-10-21** (about 15 L fresh plus the siphon residue). Enough for full-throttle pulls. Logs from 2026-10-21 on are fresh fuel.
  - Bucket test (pump flow at 300 kPa, ~0.7 L in 10 s nominal) was skipped when siphoning; optional before the pulls.
- **Fuel leak-down traced (2026-11-25) to the Turbosmart FPR6 bleeding to the return after it opens; probably by design, not a fault.**
  - Bench test with air (hand pump on one inlet, spare inlet plugged, return and reference open): holds up to ~3 bar, opens with a hiss at its 3.0 bar (43.5 psi) setting, then **bleeds down instead of reseating**.
  - In the car every prime takes the rail to 300 kPa, the FPR6 opens and the rail then bleeds to the tank through the return.
  - Web search: Turbosmart documents nothing about residual pressure; a Turbosmart owner (different model) reports the same zero-pressure-at-shutoff and a hand-pump test that bled above ~5 psi, with others saying these regulators are built for free flow, not holding pressure after the pump stops; Aeromotive reportedly treats bleed-down as normal for its bypass regulators; Corvette owners report aftermarket regulators always bleed down and an upstream inline check valve doesn't fix it.
  - So likely normal for this regulator type (unconfirmed for the FPR6: ask Turbosmart).
  - Effect: slow cold starts and possibly rough/rich hot restarts (AFR 9.6, 2026-10-16); no effect when running (300 above MAP ±3 kPa).
  - Options: crank straight after the prime (key off/on again if it's sat); ask Turbosmart; or an OEM-style regulator that holds residual pressure.
  - Also cleared: rail, injectors and pulse damper (bypassed: same curve); reference port dry; the Pierburg 7.20235 check valve on the feed holds 80 psi of air backwards (harmless, doesn't help this).
  - The 2026-10-17 'pump side' conclusion was wrong (hose pinches on braided hose and a thumb over the return don't seal).
  - Return-to-jar primes with the rail bypassed: flow "looked good" (Chris; volume not measured), a rough stand-in for the bucket test (target ~140 mL per 2 s prime at 300 kPa, less at prime voltage); the sustained-flow check is still fuel − (MAP − 100) ≈ 300 kPa at peak duty in the dyno logs.
  - Never prime with the FPR return capped (dead-heads the pump, ~6–7 bar approx.).
  - Reassembled by Chris on 2026-11-25 after the tests; no leaks; prime, then the FPR6's hiss as it relieves, then the fall.
  - **Leak-down baseline (reassembled, check valve in, engine off, comms log):** peak ~308 kPa, ~200–210 at +2 s, ~140 at +8 s, ~100–125 at +30 s, ~75–100 at +60 s, ~75 at +120 s; the fall slows a lot once well below the setting (~0.1 kPa/s at ~155 kPa long after a prime).
  - Compare any regulator change against this; a holding system stays > 250 kPa at +5 min.
- **Fuel system:** *(written before the 2026-11-25 FPR6 finding above, which replaces the pump-side diagnosis; a feed check valve did not help the leak-down)*
  - pump-side leak-down (in-tank hose/coupler or DW200 check valve) causes slow starts only; running fuel pressure holds 300 kPa above MAP at 43% injector duty.
  - In-tank repair dropped as too big a job (Chris, 2026-10-31); plan instead: an inline check valve after the filter (new filter, under the car near the tank, on factory-style Sanoh quick-connects and hoses, not AN; photo 2026-10-31) and upstream of the fuel pressure sensor, rated for fuel, ≥ 7 bar, flow well above 255 L/h.
  - Cures the slow starts; it does not recover flow if the leak is in the in-tank hose or coupler (forum.miata.net thread 793155: an owner traced the same symptom not to the pump's check valve but to a split plastic seal on the pump outlet, sealing against the hanger's cone), so do the bucket test (~0.7 L in 10 s at 300 kPa) before the dyno.
  - **Parts plan (2026-11-23):** the OEM NB filter (12–18 months old, keep it; under a plastic road-debris cover) has SAE quick-connects, NB lines 5/16" (measure the spigot OD, expect ~7.9–8 mm, and the free space under the cover, need ~10–15 cm).
  - Route: filter outlet → female 5/16" SAE QC-to-barb → EFI hose (SAE J30R9/R14) → barbed check valve (metal, fuel-rated, ≥ 7 bar, low cracking pressure, arrow to engine) → hose → male 5/16" SAE QC-to-barb → car's existing female connector; EFI clamps.
  - Radium NA/NB filter kit + AN check valve is the neat (and pricey) alternative; skipped since the cover hides it.
  - **Preferred (2026-11-23):** replace the whole filter-to-hardline hose with −6AN: filter outlet spigot → female 5/16" SAE QC → −6AN → −6AN check valve (e.g. Vibrant 11116 female-in/male-out, 2–5 psi; or Aeroflow AF612-06, 1.5 psi, stocked by Supercheap) → −6AN hose (EFI-rated) → female 5/16" SAE QC → −6AN → hardline spigot.
  - Chris already has a male-spigot → −6AN adapter (not needed for this layout).
  - To check with the cover off: clip vs clamp at each hose end, hose length, spigot OD (~8 mm), and fit under the cover.
  - Same job: replace the old rubber feed (and return, if reachable) hose sections near the filter with J30R9; the vent hardline joins behind the tank, not reachable, leave it.
  - **Starts (2026-11-23):** the pump does prime at key-on (Chris hears it), although `Prime on Key On` = No (tooltip says otherwise; firmware evidently primes anyway).
  - Slow starts come from the gap: today the key was on ~93 s before cranking (MEITE connecting), rail at 15 kPa, 1.7 s crank; hot restarts with pressure crank in 0.4–0.5 s.
  - Until the valve is in: key on, wait for the prime, crank straight away; if the key's been on a while, key off/on again first.

### Tools and live data

- **Live data and tools:**
  - `tools/meite_comms.py` (live ECU frames from MEITE's Comms Log; `tools/meite_frame_map.json` maps 110 channels), `tools/meite_check.py` (UI and working-copy checks), `tools/dragy.py` (10 Hz speed; handshake answer in git-ignored `tools/dragy_secret.py`; no position ever saved), `tools/vetools.py` (VE coverage/need/fit), `tools/mecal.py`, `tools/logtools.py`.
  - Laptop: ThinkPad X1 Carbon 7 (built-in GNSS not delivering fixes; WWAN modem in error).

## Car and hardware

NB1 MX-5 10th Anniversary (6-speed, no VVT), RHD, ~200,000 km on the car. Built 1.8 BP with stock pistons, Motorsport Electronics turbo kit, 98 RON pump fuel. No AC.

| Part | Detail |
| --- | --- |
| Engine build | Honed and blueprinted before Dec 2025; ~500 km since (still running in). Stock pistons, new aftermarket forged rods, new bearings, stiffer valve springs, aftermarket damper, coolant reroute |
| ECU | Motorsport Electronics ME442-V2B-PNP, firmware 4.2.1, tuned in MEITE |
| Turbo | Eight Nine pre-clocked TD04-19T hybrid (sold by BOFI Racing): billet 19T compressor, HL turbine wheel, **0.41 A/R** turbine housing, Subaru flange, internal wastegate with port enlarged 11%. *(More in the notes below.)* |
| Wastegate actuator | Forge, single port. *(More in the notes below.)* |
| Cooling | SuperMiata radiator; coolant reroute (blue silicone hoses) |
| Intake and exhaust | Skunk2 intake; sports cat; full 2.5" exhaust; cone filter in an open-top box behind a heat shield (lid available: fit it only if the box has an outside-air feed, and not mid-way through the spring test) |
| BOV | GFB Mach 2 (adjustable preload), on the charge pipe just before the throttle body; reference line to the manifold (new line 2026-10-21). *(More in the notes below.)* |
| Boost solenoid | Pierburg 3-port, 30 Hz, on LS1 |
| Injectors | Bosch EV14 640 cc/min (ME INJ-650 kit), exact Bosch part number unknown |
| Fuel system | Return system, Radium fuel rail (8AN ORB ports) with a Radium fuel pulse damper on one 8AN port (rail side; it held in the 2026-10-17 feed-clamp test, and its stored volume slightly slows post-shutdown bleed-down). *(More in the notes below.)* |
| Ignition | GFB Developments COP conversion kit (Denso/Toyota coil-on-plug coils with built-in igniters), wired fully sequential, driven by the ME442; dwell 2.5 ms at 12 V per GFB. *(More in the notes below.)* |
| Lambda | Internal Bosch LSU 4.9 wideband |
| Knock | Single sensor (Digitune, IIRC); ECU splits readings per cylinder by crank window; sensor hears cylinders 2 and 3 loudest |
| IAT | Intercooler outlet; calibration matches Bosch 2.5 kΩ NTC curve; possibly a slow brass-bodied type |
| Other sensors | Oil pressure, oil temperature, fuel pressure. No EGT sensor fitted. |
| Idle | PWM idle valve, open loop. Primary fan adder +2%; power steering (extra load) switch on Dig In 1, +6%. Chris confirms the idle-up works, though it hasn't shown up in the logs so far |
| Gearbox | 6-speed. Calibration ratios 3.76, 2.269, 1.646, 1.257, 1.000, 0.843; final drive 3.636 (not confirmed against the car) |
| Chassis | BC Racing coilovers; Whiteline anti-roll bars and end links; AWR Racing engine mounts (steel, Energy Suspension 70 duro polyurethane bushes; AWR on both sides. Softer options if needed: a 62 duro option exists, or a hybrid with AWR hot side + Mazda Competition mount on the cold side); poly diff mount inserts; Prothane steering rack mounts (fitted by 2026-11-02); Brown-Davis roll bar (bolted in; makes fuel tank / pump access a big job); Enkei RPF1 15×7 wheels, Yokohama AD09 205/50 R15 (586 mm diameter, 1.84 m static circumference; ~1.81 m rolling from the logs); front brakes: Flyin' Miata Little Big Brake Kit (LBBK: 11" rotors, Wilwood 4-piston calipers, FM pads) on SuperMiata CHUB front hubs, fitted by 2026-11-23 with braided lines; rears stock |
| Interior / seats | 2× Sparco Sprint V. Driver's: fixed mount. Passenger's: on the stock rails with Jass adapters |

Target: about 260–290 crank hp daily on 98 RON, inside stock-piston limits. The 19T runs out near 300 crank hp anyway.

### Hardware notes

#### Turbo

- Vendor rates it ~300 hp and says it keeps standard TD04 spool; supplied with an 8 psi actuator.
- Fitted in 2026 (before Jul), replacing a standard TD04

#### Wastegate actuator

- **Purple spring since the evening of 2026-10-16** (after the 19:40 logs; every 2026-10-17 log is on purple).
- Chris: ~7 psi ≈ 150 kPa abs to start opening; running / full-open pressure not yet known; whether 7 psi is the catalogue rating or measured with preload, to confirm.
- Before that: green spring (lightest in Forge's kit; Forge T2 049: opens ~5 psi / ~135 kPa abs, running ~10 psi / ~170 kPa abs). Flap seal and preload checked 2026-10-17

#### BOV

- **From 2026-10-26: vent-to-atmosphere with a trumpet (no longer recirculating) and a stiffer spring** (Chris).
- Bench 2026-10-21: reference chamber holds ~20 psi.
- With the old spring it sat open under idle vacuum and closed on throttle (2026-10-25); re-check with the stiffer spring that it still opens cleanly on lift (no flutter).
- It previously vented into the airbox around the cone filter, not into the intake pipe, so there's no return port to cap.
- Speed-density fuelling, so venting to atmosphere doesn't cause the rich stumble MAF cars get.
- Downpipe heat wrap removed (2026-10-18); no hoses or lines run near the exhaust

#### Fuel system

- Turbosmart FPR6 regulator: 1:1 boost-referenced bypass type (not rising-rate), set to 300 kPa (~43.5 psi) above manifold (confirmed in logs).
- Mounted on the firewall end of the rail (end-of-rail): pump → feed → rail → FPR6 → return → tank; fuel enters the FPR6 at its bottom from the rail.
- Two ports used (inlet from the rail, return to the tank); the spare pressure-side port is plugged (check it for weeping in the leak-down hunt). Pump believed to be DW200

#### Ignition

- NGK BKR7E plugs (heat range 7, two steps colder than stock), gap ~0.7 mm (0.028") recommended for boost (forum consensus; 0.6 mm if misfire on boost).
- Plugs read 2026-10-18: even light brown on all four, no specks or metal flecks

#### ECU inputs and aux connector

From Motorsport Electronics' ME221/ME442 MX5 99-00 install guide, Appendices A–C (read 2026-12-31). Not yet checked against the connector in the car.

Aux connector: 20-pin Molex 39-01-2205, Mini-Fit Jr pins.

| Pin | Function | Pin | Function |
| --- | --- | --- | --- |
| 1–4 | Injector 5–8 | 14–16 | Analogue 5–7 (0–5 V) |
| 5, 6 | Coil 3, 4 (50 mA) | 17, 18 | CAN 1 low, high |
| 7–9 | LS1–LS3 (2 A, PWM) | 19 | 5 V reference (100 mA max) |
| 10 | EGT K-type signal | 20 | EGT / sensor ground |
| 11, 12, 13 | Dig In 1, 2, 3 (1 kΩ pull-up to 5 V) | | |

The three aux analogue inputs look fully used: Analogue 5 oil pressure, Analogue 6 oil temperature, Analogue 7 probably fuel pressure (inferred: the only one left; trace the wire to confirm).

Digital inputs, with their v28 assignment:

| Input | Pin | v28 |
| --- | --- | --- |
| Dig In 1 | aux 11 | Idle Extra Load Switch (power steering) |
| Dig In 2 | aux 12 | Map Sel. Switch (AC button) |
| Dig In 3 | aux 13 | N/C: free (the guide's table calls it "Digital Input 2", but its drawing says DIG_IN3) |
| Dig In 4 | factory 2D | VSS Input |
| Dig In 5 | factory 1P (AC switch) | N/C, but not a general spare |
| Dig In 6 | factory 3I | Clutch Switch |

- Other factory AC pins: clutch relay 1S (LS14), condenser fan relay 1I (LS16; ME's guide calls it "AC Blower Relay").
- The guide says some cars only trigger AC on blower speed 1, or not at all; its fix on baseboards before R1.5 is to cut the 1P wire and run it to a spare aux digital input. Here the AC button is on Dig In 2 with its own ground, not through the blower switch (Chris, 2026-12-31).

#### Factory AC wiring (not in use)

From a 2000 US-market wiring diagram (Mitchell, "Manual A/C Circuit"), read 2026-12-31 from a low-resolution scan. Check colours and continuity on the car; an RHD car may differ.

Request path, switching to ground: blower switch → AC button → AC amplifier → pressure switch → ECU 1P.

| Part | Wires |
| --- | --- |
| AC button | BLU/YEL to blower switch (ground), BLK/BLU to amplifier B, PNK 12 V for the light |
| AC amplifier (behind dash) | A RED/WHT to pressure switch, B BLK/BLU from button, C PNK 12 V, plus two wires to the evaporator temperature sensor |
| Refrigerant pressure switch | RED/WHT from amplifier, LT GRN/BLK to ECU 1P |
| AC relay | BLU/YEL 12 V (FAN fuse 30 A), PNK coil 12 V (A/C fuse 10 A), BLU/BLK coil to ECU 1S, BLK/RED out to compressor |
| Compressor | One feed: BLK/RED → thermal protector → clutch coil, grounded through the body |
| Condenser fan relay | BLU/YEL 12 V, BLK/WHT coil 12 V (ENGINE fuse 15 A), BLU/WHT coil to ECU 1I, LT GRN/BLK out to fan |

### Maintenance log

| Date | Item | Detail |
| --- | --- | --- |
| ~Oct 2025 | Battery | Panasonic S46A24LS (bought Nov 2022) died; replaced with an **SSB Automotive Gold SS43M** maintenance-free battery (bought Oct 2025). *(More in the notes below.)* |
| ~Apr 2026 (approx.; ~100–200 km ago at 2026-10-31) | Engine oil change | Running-in oil drained after a few hundred km (Chris). Oil grade to confirm |
| 2026-10-25 | Headlight bulbs, both sides | 2× OSRAM 64193.TP Original H4 (halogen, 60/55 W). Low beams had failed on both old bulbs; the spares tried in their place had dead high-beam filaments. High beam indicator only lit once the low-beam filaments were intact again (it completes its circuit through them). High, low and flash-to-pass all working |
| 2026-10-31 | Clutch hydraulics | Clutch bled by Chris; old fluid very dark. Reservoir cap says DOT3 (DOT4 is compatible). Flush until clear; check gear selection afterwards. Fork has slight up/down play with the pedal released; boot nearly new; dab of grease added at the slave pushrod cup. Watch for rattle or a change in pedal feel |
| 2026-11-02 | Exhaust hangers (inspection) | Look good, no exhaust contact (Chris). No action |
| 2026-11-02 | Suspension bushes (inspection) | Rubber control arm bushes not new but no obvious cracks (Chris; lower arm photo looks sound). No need to replace now; if ever needed, stiffer rubber (IL Motorsport/Flyin' Miata) preferred over poly for mostly street use. Pebbles blown out of the lower arms |
| 2026-11-25 | Catch can drained | About a teaspoon (~5 mL) of clear water from the bottom drain, accumulated over a long period; no oil layer, no milky emulsion. Condensation from blow-by; no sign of heavy blow-by or coolant. Drain now and then in cold weather |
| 2026-11-23 | Power steering lines and fluid | New PS lines and fresh fluid (Chris). *(More in the notes below.)* |
| 2026-11-23 | Lower radiator hose clamp | Leaked at the T-bolt clamp on the first warm-up (silicone hose). Swapped for a worm-drive (jubilee) clip, hose over the bead, clip 2–5 mm behind it, ~3–5 N·m; dry at 86–93 °C under pressure. To do: re-check cold after the first heat cycles; fit constant-tension (spring) T-bolt clamps on the radiator hoses |
| 2026-11-23 (approx.) | Front brakes and hubs | Flyin' Miata LBBK fitted (Chris): 11" rotors, Wilwood 4-piston calipers (four bleed screws each; bleed the upper two), FM pads, braided lines, on new SuperMiata CHUB hubs. *(More in the notes below.)* |
| 2026-11-02 | Steering rack mounts | Prothane mounts fitted (date approximate). Check alignment is still right; note any change in steering feel or vibration |
| 2026-10-26 | Throttle body shaft (inspection) | Little play; possibly very slight left/right movement. Idle data agrees there's no meaningful air leak: warm idle 998 rpm at 22% duty with MAP ~31.5 kPa, steady (2026-10-25). No action; re-check if idle duty needed for 1,000 rpm starts falling or idle hangs |
| 2026-10-26 | BOV | Changed to vent-to-atmosphere with a trumpet (was recirculating) and fitted a stiffer spring. Previously vented into the airbox (no intake-pipe port, nothing to cap). Check: clean venting, no flutter on lift |
| 2026-10-31 | Fuel smell under the bonnet (inspection) | Slight smell after the v25 drive, clearing quickly. *(More in the notes below.)* |

### Maintenance notes

#### Battery, ~Oct 2025

- Believed a sealed calcium flooded lead-acid (SSB's Gold range, not their AGM line), so the current alternator targets suit it (14.2 V for 15 min after start, then 13.8 V); confirm "AGM" isn't on the label. Lives on a tender between drives.
- Explains earlier reports of voltage dropping to ~8 V and alternator control dragging idle towards a stall (high internal resistance → deep sag under load → high field duty at low rpm).
- Logs since 2026-10-07: 13.6–14.3 V running, lows 10.6–10.8 V only while cranking

#### Power steering lines and fluid, 2026-11-23

- Bled lock to lock; leak-checked hot under full lock: no drips.
- PS idle-up switch confirmed (+6% duty). 2026-11-25: one drop of PS fluid after the first long hot run, AN fittings had settled; nipped up (~1/8–1/4 turn).
- Re-check after the next drives; if one keeps weeping, check flare/seat and that the adapter's seat type matches the pump/rack port (metric/O-ring/crush washer vs 37° AN).
- Hissing/sucking just before full lock (no leaks): suspect air drawn in at the pump suction-side O-ring; check when cool (use a PS-fluid-compatible O-ring), top up and bleed

#### Front brakes and hubs, 2026-11-23 (approx.)

- NPT caliper ports sealed with liquid sealant, no tape. Rears untouched.
- To do: bleed until clear and firm (left front, then right front); leak check under held pedal, again after the first drive; bed in the pads per FM; re-torque wheel nuts after ~50 km; check rotor/caliper clearance to the 15" RPF1s at full lock.
- Bias moves forward with bigger fronts: watch for early front lock-up in the wet.
- Alignment due (rack mounts and hubs changed); pad compound to record

#### Fuel smell under the bonnet (inspection), 2026-10-31

- Rail, lines and regulator checked dry; the catch can's filter smells, so likely crankcase vapour through the vented can, not a leak.
- Re-check fittings after the next drive; watch for fuel dilution (rich cold and hot idle, boost blow-by).
- Oil level good and dipstick smells of oil, not fuel (Chris, 2026-10-31).
- **Second suspect (likely): the tank vapour line ends open to air in the engine bay;** all evap parts (canister, purge solenoid) were deleted, so tank vapour vents there, under the intake manifold on the side away from the turbo (near the alternator), worst on warm days with fresh fuel.
- The line runs with the feed and return from the tank into the bay (Chris).
- Plan: don't cap it; keep its high point in the bay (above tank level, so fuel can't siphon), add a rollover valve there, then run fuel-rated hose down to vent below the chassis on the side away from the turbo, ideally through a small charcoal canister, or restore evap via the ECU's Purge Valve output with a one-way valve against boost (engineering may want it).
- A loose white and green valve that came off the car is probably evap (photo to confirm).
- Hiss at the filler cap: likely a tank-side check or rollover valve holding slight pressure; owners report it as normal.
- Rollover valve believed to be at the top of the tank where the vapour line enters (Chris; not seen).
- The can may sit lower than the bay once the line has passed a high point; candidates: behind the front wheel-arch liner on the intake side, or the chassis rail.
- **Revised 2026-10-31:** the vapour hardline runs unbroken to near the top of the tank, so a rear can means cutting it or removing the tank cover and hardtop.
- Simpler: keep the hardline and fit the spare catch can with activated charcoal at its bay end, mounted upright above fuel level, away from the alternator and heat, with the outlet hose running down below the chassis, open to air, never sealed.
- Miata Turbo Forum thread 70173 (an NB build, citing the shop manual): the NB has a tank rollover valve and a Tank Pressure Control Valve (TPCV, passes either way above ~0.14 psi), unverified but consistent with the hiss; the usual race method is rollover valve to atmosphere through a filter, routed to the frame rail ahead of the diff.
- The loose white and green valve could be the TPCV, or the small white check valve an NA owner found in the tank vent path (revlimiter.net, 2019: it clogged, overpressurising the tank; photo to confirm).
- That NA owner fitted the same plan: metal catch can with activated charcoal on the frame behind the rear wheel, and heat wrap on the exhaust near the tank (aftermarket exhausts lack the factory heat shields).
- Vent line test (Chris, hand pump at the bay end, 2026-10-31): cap off, air passes both ways with a hiss at the filler, so the line and any tank valves are clear; cap on, pressure keeps rising as you pump (not taken high) and it pulls vacuum, so the cap seals and doesn't relieve at low pressure: the vent line is the tank's only pressure outlet and must never be blocked.
- Slight initial resistance when drawing air out of the tank, none pushing air in: fits a low-pressure one-way or pressure valve on the tank side that lets the tank breathe in freely and holds a little pressure in, which explains the hiss at the cap.
- Keep it in the vent path.
- Release test (cap on, gentle pressure via the bay end, pump released): air came back out of the line, so the tank can vent through it; a hiss was also heard at the cap or under the car while pressurised, location not found (possible small leak at the cap seal or a filler or vent joint).
- Hardline clips to the chassis with black clips. To confirm: where the line leaves the tank

## Calibration change log

Versions are git tags; from v10 each version is also its own file `calibrations/mx5_nb_me442_vN.mecal` (also exported for v7, the rollback, and v8; the others: `git show vN:calibrations/mx5_nb_me442.mecal`). `v1` is the original file (`18Jul_boost_pwm_limits.mecal`). All of v2–v7 were made offline on 2026-10-04 and are reproducible byte-for-byte with `tools/mecal.py`. Newest first.

| Tag | Area | Setting | Before | After | Why |
| --- | --- | --- | --- | --- | --- |
| v29 | CAN | CAN Settings: Bitrate Selection (built on v28) | 1Mbps | 500kbps | For the CANchecked MFD15 (in the old oil pressure gauge position) and a planned MFD18 on the same bus. More tolerant of noise and branch length, with ample capacity for the ME1_3 stream; Digitune also recommends 500 kbps for ME ECUs. Needs an ECU power cycle, and every display set to 500 kbps. Confirm: MFD15 shows live data, no freezes or dropouts when revved |
| v28 | Knock | Knock Settings: RPM Min. (built on v27) | 1,200 | 1,600 | v27's hot idle (~1,150–1,220) kept crossing 1,200, switching knock control on at idle. 2026-11-25: a single cyl 3 noise spike (832 vs ~250–300, threshold 400) at 1,219 rpm / 30 kPa / 18.7° gave −8° in one step; idle then fell below 1,200, knock control switched off and the retard froze (recovery only runs while active): idle ~1,070 rpm at ~11°, back in the rattle band. Below 1,600 there's no boost and low load, so nothing to protect; the risk zone is 2,500–3,600 rpm on boost. Already set live by Chris for the rest of that session |
| v28 | Idle | Idle OL Duty, 30/40/50/60/70 °C cells | 31.7, 30.8, 28, 28, 28 | 32.5, 32.0, 29.5, 29.0, 28.5 | Warm-up idle sagged to ~1,072–1,082 rpm at 40–60 °C (target 1,150), back in the rattle band and onto VE cells that blend in the 1,250 rpm column (~6% rich there). ~60 rpm per 1% duty. 75 °C up stays 28 (hot idle 1,209 rpm fan off). 30 °C raised to keep the curve monotonic. Confirm: warm-up idle 1,150–1,250 throughout |
| v28 | Fuel | Inj. CLT Trim, 30–80 °C | 1.12, 1.08, 1.05, 1.03, 1.02, 1.01 | 1.07, 1.03, 1.01, 1.00, 1.00, 1.00 | 2026-11-25 warm-up: closed loop at its −10% limit and still 3–5% rich from 30 to ~70 °C (fuel needed vs given −11 to −14%; −8% at 70–80, −4% at 80–85; hot ±0). Cut about half of that here, since part of it goes away with the duty change; ≤20 °C (cold starts) unchanged. Confirm on the next cold warm-up: trim off the −10% limit, near 0.95–1.00 |
| v27 | Idle | Idle Settings: Exit Idle Duty (built on v26) | 25 | 28 | Match the new 28% warm idle duty, so the valve no longer closes 3% whenever the throttle opens and steps back on lift. Not a dip fix (30% had no measurable effect: the valve returns to the table value the moment TPS reads 0). Side effect: slightly more air on every lift-off (a little less engine braking and overrun vacuum). v26 was never burned; burn v27 |
| v26 | Idle | Idle OL Duty, 50–140 °C cells (built on v25) | 28.4, 24.5, 23.5, 23, 22 … 22 | 28 flat | Warm idle sat at 920–970 rpm, inside a bumper/headlight rattle band (900–1,100 rpm, AWR poly mounts). 28% gives 1,135–1,200 rpm hot (tested live 2026-11-23); flat works because a cooler engine needs more air for the same rpm (old table 30% at 40 °C → ~1,140). Costs ~0.1 L/h at idle. Confirm: warm-up idle stays 1,100–1,300 at 50–70 °C |
| v26 | Idle | Idle Target RPM, 50–140 °C cells | 1,100 (50 °C), 1,000 above | 1,150 | Matches the new idle so spark scatter acts on real dips. Open-loop idle: the target only drives the scatter error, not the valve |
| v26 | Idle / Ignition | Idle Ign. Adv. Spark Scatter (error = rpm − target) | 0 everywhere | +6, +5, +4, +3, +2, +1° at −300…−100 rpm; 0 from −60 up (add-only) | Return-to-idle dip: nothing caught the engine after a blip (open-loop valve, flat 17° timing): 130–160 rpm under target. Tested live: dips shallower, back in ~3 s instead of ~6. Positive side must stay 0: a −6° side pulled timing as rpm fell through 1,200–1,500 and deepened the dip. Safe on knock (idle ~30 kPa). Exit Idle Duty 30 was tried and had no effect (left at 25) |
| v26 | Fuel | Inj. Base VE (1), 1,250 rpm column at 24 and 33 kPa | 42.83; 46.77 | 47; 55 | At 1,175 rpm × 30 kPa hot idle, closed-loop trim sat at its +10% authority limit and AFR still read 15.2–15.5 (target 14.7): ~15% short. Fix lands ~+15% at 30 kPa, blends into the 1,550 column (45.5; 54). 800 rpm column and 15 kPa row unchanged (coast-down not richened). Exhaust smoke-tested by Chris, so not a leak. Confirm: hot idle trim near 1.00, AFR ~14.7, fewer pops at steady idle |
| v25 | Boost / IO | Input Settings: Dig In 2; Map Sel. Settings: Enabled, Boost SW (built on v24) | Datalog Enable Switch; No; Disabled | Map Sel. Switch; Yes; Enabled (Source Digital Pin, active Low, unchanged) | One calibration instead of two parallel versions (v23 spring-test vs v24 normal). The existing datalog switch on Dig In 2 becomes a map switch (onboard datalogging was never used: `DL - Switch status` 0, `DL - Entries In Log` 0 in the logs). **Switch off (input open, pulled high) = map 1**: normal closed-loop boost, `Boost Target MAP(1)` capped at 160 kPa, as v24. **Switch on (to ground) = map 2**: `Boost Target MAP(2)` is 100 kPa everywhere (unchanged). Expected the PID to hold 0% duty = spring-only; **the 2026-10-31 drive showed otherwise** (23–34% at the start of each boost event, I term carried over), so map 2 is a lower-boost map, not spring-only. A broken switch wire falls back to map 1. Both maps keep the same over-boost cut (190), gear clamp and protections. Only boost switches; ignition (Pri 2) and VE (2) stay off. Confirm: `Sel. Map Boost` reads 1 / 2 with the switch, and on map 2 `Boost Final Duty` stays 0 above 105 kPa |
| v24 | System | VSS Gear Settings: Magic Mult (built on v22) | 0.08 | 0.068 | As v23. Normal-driving calibration (v19 + oil temp protection + this) after the spring test |
| v23 | System | VSS Gear Settings: Magic Mult (built on v21) | 0.08 | 0.068 | Gear detection read one gear low from 3rd up (3rd as 2nd, 4th as 3rd, 5th as 4th, 6th as 5th) and `VSS Calc. Speed` read 1.17 × VSS in every gear. Measured mph per (rpm ÷ overall ratio) on the 205/50 R15 tyres = 0.0676 (60 × ~1.81 m rolling ÷ 1,609 m); 0.08 matches a ~2.15 m tyre. Confirm: `VSS Gear` matches gear from rpm/mph in all six gears, Calc. Speed ≈ VSS. Side effect: the 185 kPa 1st/2nd boost clamp stops applying in 3rd (no effect while targets are capped at 160). Spring-test calibration (v20 + oil temp protection + this) |
| v22 | Engine protection | Same four settings as v21 (built on v19) | No; 120 °C; 10 °C; 0 °C | Yes; 130 °C; −30 °C; 5 °C | As v21. Normal-driving calibration (v19 + this) after the spring test |
| v21 | Engine protection | EPS: Oil, Oil Temp. Enabled; Temp. H Limit; Temp. L Limit; Temp. Hyst (built on v20) | No; 120 °C; 10 °C; 0 °C | Yes; 130 °C; −30 °C; 5 °C | Workaround for file burns dropping oil-pressure protection (v16 and v20 burns): the driver's two settings are both named "Enabled" and appear to be matched by name, so the pressure flag took the temperature flag's No. With both Yes, either copy gives Yes. Limits chosen so it only acts on a real fault: logged oil 13–100 °C on every drive so far (trimmed); 130 °C is approximate, not a spec. 2,000 rpm limit (unchanged) above 130 °C until oil falls below 125 °C (hysteresis). A dead or unplugged oil temp sensor may now limit rpm, which is acceptable. Spring-test calibration (v20 + this) |
| v20 | Boost | Boost Settings: Mode (built on v19) | 1 (Closed Loop) | 2 (Manual Duty), PWM Manual Duty 0% | Spring-only test (C2), as v18 but on top of v19's timing pull. Supersedes v18 (never burned). Test calibration: burn v19 after the runs |
| v19 | Ignition | Ign. Adv. (Pri 1), 2,000–3,000 rpm × 83–125 kPa (11 cells; built on v17) | 83: 21.25, 24.25, 26.75; 97: 17.5, 20.5, 21.0; 111: 15.0, 16.75, 19.0; 125 (2,500/3,000): 15.75, 19.0 | 83: 19.75, 22.75, 25.25; 97: 16, 19, 19.5; 111: 13.5, 15.25, 17.5; 125: 14.75, 18 (−1.5°, −1° at 125 kPa) | All six knock onsets on 2026-10-18 (and earlier drives) sat at 2,000–3,200 rpm × 94–127 kPa with 16.5–19.6° base timing; the 83 kPa row (21–27°) still fed 90–97 kPa. Old fuel may explain much of it, but this is the stock pistons' most vulnerable band and now sees boost: remove first, add back only if fresh-fuel logs are clean. Supersedes v17 for normal driving (v17 never burned) |
| v18 | Boost | Boost Settings: Mode | 1 (Closed Loop) | 2 (Manual Duty), PWM Manual Duty 0% (already 0) | Spring-only test (C2): with the solenoid at 0% the actuator sees full boost, so boost = what the purple spring holds. Measures its real opening point and plateau before closed-loop tuning. Test calibration: go back to v17 (or later) after the runs |
| v17 | Boost | Boost Target MAP(1): every cell above 160 kPa (128 cells: ≥ 3,000 rpm at higher TPS) | up to 190 kPa (160–190) | 160 kPa | With the BOV fixed the turbo reaches the targets (185 kPa on 2026-10-18) and every boost entry knocked (old fuel). Cap just above the purple spring's ~150 kPa opening until fresh-fuel knock logs are clean, then raise in steps. Closed loop can't hold boost below the spring's opening point, so part-throttle boost below ~150 kPa is set by the throttle |
| v17 | Boost | Boost Settings: PWM Max Duty | 80% | 40% | On 2026-10-18 duty sat at 80% while MAP was 30–45 kPa below target, then MAP ran 117 → 185 kPa in ~1 s before the PID could react (6–13 kPa past target). Less solenoid authority = slower climb, less overshoot, nowhere near the 190 kPa ignition cut. Confirm on the drive: MAP should level at ≤ ~165 kPa at WOT with duty at or under 40%; if it can't reach 160, raise max duty in 10% steps. PID gains, 190 kPa cut and gear limits unchanged |
| v16 | Lambda | Lambda Settings: Authority(%) | 20 | 10 | 20% was set to cover the VE error after the fuel pressure regulator fix; v14 fixed light-load VE (predicted cruise error −8..+11%, 10–90%). On return to idle closed loop re-engages (MAP > 26 kPa) while the wideband still sees lean decel exhaust, jumps to +17–20% in one sample and runs ~12.6 AFR for ~3 s. 10% halves that overshoot. Closed loop is off above 105 kPa, so boost fuelling is unaffected |
| v15 | Fuel | Inj. Target AFR, 100 and 115 kPa rows (all rpm) | 100: 13.0–12.7; 115: 12.5–12.4 | 100: 12.5; 115: 12.2 | Knock zone (2,750–3,500 rpm × 92–115 kPa) is the on/off-boost transition. 100 kPa is still closed loop (max 105), so actual AFR follows the target there; at 115 kPa (open loop) fuel rises ~2–3%. Boost logs already run ~0.5 AFR richer than target, so the full boost targets wait for a dyno VE pass |
| v14 | Fuel | Inj. Base VE (1), 24–64 kPa × 1,250–3,800 rpm (35 cells) | v13 per-cell values (or v12) | Smooth least-squares fit to 14,231 steady closed-loop samples (2026-10-16/17), using the ECU's bilinear interpolation weights plus a curvature penalty; then +2% on 24–53 kPa (prefer rich). v12→v14: up to +63% at 33 kPa × 2,250 rpm, ~0% from 64 kPa | v13 matched the data cell-by-cell but stayed lumpy. Predicted light-cruise fuel error: v12 −18.5%, v13 −0.9%, v14 +0.8% (10–90%: −8..+11%). Also fills the 3,800 rpm dip. Plot: `docs/ve_v12_vs_v14.png` |
| v13 | Fuel | Inj. Base VE (1), 24–53 kPa × 1,250–3,400 rpm (18 cells) | e.g. 33 kPa: 48.71, 47.36, 32.65, 41.79, 41.64 (1,550–3,400 rpm) | ×1.05–1.39 per cell, e.g. 33 kPa: 56.99, 60.62, 45.38, 53.91, 53.30 | Closed loop at its +20% limit 16% of warm time in light cruise, still lean (15.4–16.8 AFR). Factors = trim × measured AFR ÷ target from steady closed-loop data, 2026-10-16/17. 53 kPa × 3,400 rpm (no data) set ×1.07 to match its row and keep VE rising with load |
| v12 | Sensors | Oil Press. HRT first point | 0 V → 0 kPa | 0.5 V → 0 kPa | Matches the sensor doc (0.5 V = 0, 4.5 V = 1,000 kPa). Engine-off oil read 113 kPa; oil pressure now logs true gauge kPa (true ≈ 1.125 × old − 125) |
| v12 | Engine protection | EPS: Oil P Limit (1,000→4,000+ rpm, true kPa) | 130, 150, 180, 200, 220, 230, 240… (= true 21, 44, 78, 100, 123, 134, 145) | 60, 90, 130, 160, 180, 190, 200… | ~55% of the lowest normal hot readings (true p5: idle 143, 2,000 rpm 255, 3,000 rpm 304, 4,000 rpm 331, 5,000 rpm 354). Old limits were near zero at low rpm in true terms |
| v11 | Ignition | Ign. Adv. (Pri 1), 97 kPa × 3,000/3,500/4,000 rpm; 111 kPa × 2,500–4,000 rpm | 97: 23.0, 25.75, 29.0; 111: 17.75, 21.0, 23.25, 25.5 | 97: 21.0, 23.75, 28.0; 111: 16.75, 19.0, 21.25, 24.5 (−2° at 3,000/3,500, −1° at 2,500/111 and 4,000) | 2026-10-16: 7 knock retard events at 2,740–3,530 rpm × 98–114 kPa, cyl 2/3 |
| v11 | Idle | Idle OL Duty, 80 °C and up | 21.5 | 22.0 | Warm idle 947 rpm fan off at 21.5% (target 1,000) |
| v10 | Boost | PWM Min Duty | 10% | 0% | Solenoid re-plumbed: less duty now means less boost, so a lower floor is safe, and C2 (0% duty) becomes a true spring-only test instead of possibly clamping to 10%. PWM Max Duty stays 80% until C3 duty steps show what duty gives the 190 kPa peak target |
| v9 | Boost | Abs. Max Boost (over-boost cut) | 225 kPa | 190 kPa (temporary) | First boost runs after re-plumbing the solenoid: 20 kPa above the green spring's ~170 kPa running pressure. Equals the 190 kPa peak target, so closed-loop boost at peak target will hit the cut; revisit after B4/B5 |
| v8 | Ignition | Ign. Adv. (Pri 1), 83 and 97 kPa rows × 2,000–3,000 rpm | 83 kPa: 23.25, 26.25, 28.75; 97 kPa: 19.5, 22.5, 25.0 | −2° each; −1° at 3,500 rpm (83 kPa 30.5→29.5, 97 kPa 26.75→25.75) | 5 of 6 knock retard events on 2026-10-07 were at 2,200–2,650 rpm × 89–115 kPa, cyl 3/2 |
| v8 | Idle | Idle OL Duty, 80 °C and up | 22.5 | 21.5 | Sweep: 22.5% ≈ 1,030 rpm, 21% ≈ 986; target 1,000 |
| v7 | Engine protection | Oil pressure protection (2nd "Enabled" in EPS: Oil) | Off | On | Turbo oil feed is the biggest remaining risk |
| v7 | Engine protection | Oil P limit (kPa, 1000→4000+ rpm) | 400 flat | 130, 150, 180, 200, 220, 230, 240… | About 55% of the healthy hot minimum in both logs |
| v7 | Engine protection | Oil trigger time / action | 50 ms / none | 300 ms / 2,000 rpm limit | Ignore brief cornering surge; force a lift on real loss |
| v6 | Idle | Idle OL Duty, warm (60, 70, 75, 80 °C+) | 25.5, 25.1, 24.1, 25.1 | 24.5, 23.5, 23.0, 22.5 | Idle ~1,210 rpm vs 1,000 target; first step only |
| v5 | Ignition | Ign. Adv. (Pri 1), 2,000–3,500 rpm × 111–240 kPa | — | −2° (−1° at 97 kPa and at 4,000 rpm); one unreachable cell clamped to 0° | Per-cylinder logs suggest light knock on cyl 2/3 on boost |
| v5 | Knock | Knock control | Off | On | Insurance before dyno |
| v5 | Knock | Knock Acc. Val. (1000→8000 rpm) | 270 flat to 3,000, rising | 400, 400, 380, 370, 380, 420, 480, 520, 580, 620, 660, 700, 720, 740… | ~1.4× clean noise floor; replay of Dec log flags only cyl 2/3 on boost |
| v5 | Knock | Min rpm / max retard / recovery | 700 / 10° / 0.2° per rotation | 1,200 / 8° / 0.2° per 10 rotations | Avoid idle noise; slower recovery |
| v4 | Lambda | Closed loop MAP minimum | 20 kPa | 26 kPa | Stop CL chasing lean decel readings (decel 17–25 kPa, idle 29–32) |
| v4 | Overrun | Max TPS | 0.1% | 1% | Closed-throttle TPS reads up to 0.07% |
| v4 | Ignition | Ign. Adv. (Pri 1), 1,000–2,000 rpm × 55–97 kPa | — | −2° (−1° at 2,000 rpm) | 524 knock reading on a low-rpm pull-away |
| v3 | Boost | Abs. Max Boost (over-boost cut) | 210 kPa | 225 kPa | 210 was too close to future targets |
| v3 | Boost | Gear limit, 1st and 2nd | 300 kPa | 185 kPa | Traction and low-gear safety |
| v3 | Ignition | IAT timing add (50, 60, 70, 75, 80 °C+) | 0 | −1, −2, −3, −3.5, −4° | Pull timing on hot charge air |
| v3 | Lambda | Closed loop MAP maximum | 250 kPa | 105 kPa | No closed-loop trimming on boost |
| v3 | Engine protection | General enable | Off | On | Needed for any protection to act |
| v3 | Engine protection | Lean protection | Off | On: ≥130 kPa, ≥50% TPS, ≥2,500 rpm, 0.8 AFR error, 300 ms, 3,000 rpm limit | Catch lean running under boost |
| v3 | Overrun | Fuel cut | Off | On: return 1,800 rpm, 0.4 s return, 20% re-entry trim for 0.3 s | Smoother return to idle than the old settings |
| v2 | Fuel | Dead time voltage axis | 8–16 V, then 16 V repeated | 8, 9, 10, 11, 12, 12.5, 13, 13.25, 13.5, 13.75, 14, 14.25, 14.5, 15, 15.5, 16 V | Finer resolution around alternator voltage |
| v2 | Fuel | Dead time values | 12 V 1.65, 13 V 1.12 ms (kink) | Smooth curve: 12 V 1.52, 13 V 1.21 ms, in-between values interpolated (log-PCHIP) | Remove 12–13 V step; running voltage barely changed |

Not changed yet: VE above 64 kPa and all boost VE, AFR targets other than 100/115 kPa, boost targets, boost duty tables, PID gains, knock thresholds and retard rate, fuel pressure protection, oil temperature protection.

## Findings so far

### 2026-11-23: driveway idle session (v25 + live edits, Comms Log at 10 Hz)

- **Return-to-idle dip, cause:**
  - Idle Mode = Open Loop, so the valve never reacts to rpm, and `Idle Ign. Adv. Spark Scatter` was all zeros in every file since v7 (it was only ever set live on 2026-10-07).
  - After a blip the engine falls through target with MAP at 19–23 kPa and nothing catches it: 130–160 rpm under target (840–870 rpm warm), ~2 s after the throttle shuts.
  - Coast-down AFR 10–11 (rich: wall film evaporating at high vacuum, plus closed-loop trim reset to 1.00 during the blip), so not a lean stumble.
- **Exit Idle Duty 25 → 30% (live): no effect.** It only applies while the throttle is open; the moment TPS reads 0 the valve returns to the table value, even at 1,600 rpm. So it can't act as a dashpot. Put back to 25 (to confirm).
- **Spark scatter (live): works, sign confirmed** (error = rpm − target). First try had a −6° positive side that pulled timing as rpm fell through 1,200–1,500, deepening the dip; Chris then zeroed the positive side (add-only). With it, dips 870–890 and back above 975 in ~3 s (was ~6 s).
- **Idle rattle: bumper and headlights rattle at 900–1,100 rpm, quiet from ~1,120** (Chris).
  - Body resonance with the AWR poly mounts (4-cyl 2nd order ≈ 31 Hz at 940 rpm). Fix: idle above it.
  - Warm Idle OL Duty raised live to **28%** → 1,135–1,200 rpm (was ~22–24% → 920–970).
  - With PS at lock (+6%) 1,066–1,205; fan (+2%) ~1,200.
  - Idle Target RPM still 1,000 in the ECU: raise the warm cells to ~1,150 with the duty, or scatter never acts.
- **Idle is lean at the higher rpm:**
  - AFR 15.1–15.7, closed loop +8% and rising at 1,150–1,200 rpm × 30 kPa (matches 2026-10-07: idle VE rich near 1,000, lean above 1,100).
  - For v26: about +8% in VE around 1,100–1,250 rpm × 25–35 kPa, unless an exhaust leak upstream of the wideband is reading lean (popping heard at idle and after blips; check manifold, turbo and downpipe joints for ticking).
  - **Update:** exhaust smoke-tested by Chris (no leak), and the steady-idle popping **much less, if at all, at 950 rpm** (Chris), mostly at ~1,150 with trim pinned at +10% and AFR 15.2–16.
  - Timing (17 vs 18.4°) and MAP (~31 vs ~30 kPa) barely differ, so the lean idle is the likely cause (one cylinder leaner than the 15.4 average, occasionally burning slowly or partly). v27 adds ~15% there; if it still pops at AFR 14.7, look for a weak cylinder (plugs, swap coils).
- **Overrun pops after blips:** overrun cut engages briefly above ~1,900 rpm, then fuel returns at AFR 10.8–11.5 into a hot exhaust. Normal-ish; louder would point to an exhaust leak.
- **Whistle under revs:** no boost on any blip (MAP ≤ 67 kPa); probably the TD04 spooling. Idle steady, so no sign of a large vacuum leak.
- **Coolant:** 86 °C at the first shutdown (the 105–106 °C, fan on and 6.9 V in the last samples are key-off garbage), then 86–93 °C with fan cycling on the second run; no sawtooth (no air pocket at the sensor).
- **Clutch/neutral switch (Dig In 6, `Clutch SW Status`) works and is Mazda's combined switch** (confirmed by Chris): **1 = gearbox in neutral or clutch pedal down** (drivetrain disconnected), **0 = in gear, clutch engaged**. 2026-10-31 drive: 170 changes, 0 for 5–50 s runs while driving, 1 for 99.9% of stationary idle; driveway neutral with the pedal up reads 1.
  - Some 0.1 s runs suggest slight chatter at the switch point.
  - Use: split return-to-idle events into in-gear coast (0) and declutched dip (1).
  - `Idle Settings / Use Clutch SW` is No; its MEITE tooltip: "idle won't be activated until clutch is engaged", i.e. an idle-entry condition (idle only with the switch active = neutral or pedal down), not an air adder.
  - With Exit Idle Duty = table duty (28) it changes nothing; leave No. History (Chris): it was enabled once and occasionally kicked the car out of idle, so he disabled it; matches the 0.1 s chatter runs (switch at its threshold; adjust the pedal switch stop if the signal is ever needed).
  - In log analysis, ignore runs < 0.5 s.
  - Other tooltips: **OL Idle Inc/Hold/Taper is start-up only** (why no return-to-idle bump ever shows in open loop); **CL RTI Inc/Delay is a return-to-idle adder but only in closed-loop idle mode** (lever 2 for the dip if v27 isn't enough: driveway test of Mode = Closed Loop + PID); RPM Max typical ~1,300 (ours 1,700, fine).
  - Live check pending: in gear pedal up 0, pedal down 1, neutral 1.
- **ECU ≠ v25 now:** live edits to Idle OL Duty (28% from 50 °C) and Spark Scatter (add-only); Exit Idle Duty back at 25 (MEITE working copy written at key-off, and Chris's saved .mecal, both confirm). v26 = these + target + idle VE.

### 2026-10-31: first drive on v25 (street, ~26 min, evening, BOV vented with stiffer spring)

Log: `logs/2026-10-31_1642_meite-pc_drive-v25-map-switch.csv`, with live frames via `meite_comms` and Dragy alongside (frames and Dragy file not committed). AC button used for map 2 at ~11.5–14.5 and ~21 min.

- **Gear detection fixed:** `VSS Gear` matched rpm/mph in 5,332 of 5,332 samples across 1st–5th. 6th wasn't used on this drive (the 11 samples matching its ratio were transients). `VSS Calc. Speed` is ~1.3 × VSS, so the "Calc ≈ VSS" prediction in the v23 row was wrong; gear is what matters.
- **VSS scale confirmed with GPS:** Dragy speed is km/h and tracks VSS (corr 0.9965); Dragy ÷ VSS = 1.583 against 1.609 for exact mph, so VSS reads ~1.6% high. `Pulses per distance` ~4,065 would make it exact (not needed).
- **Boost:**
  - map 1 max 140 kPa (4,580 rpm, 1.9 s burst, duty pegged at 40%); bursts were 1–2 s with full throttle held under a second, so the 160 kPa target was not reached (duty at the 40% cap for 64% of boost time; 185 kPa on 2026-10-18 was at 80% duty and 190 target).
  - Can't yet say whether 40% can reach 160: needs a held pull.
  - Chris: car felt a lot slower, as expected from lower target, half the duty, v19 timing and −8° knock retard. 100% TPS reached in several bursts.
  - The vented BOV is holding at least this much: part-throttle 115–130 kPa from ~3,000 rpm.
- **Map 2 is not spring-only:** map 2 above 105 kPa: duty 34 → 27% in 1.1 s, 24 → 21%, 33 → 28%; max 121 kPa. `Boost I Comp.` 0.6–0.9 is retained while inactive, so duty starts where the I term left off and unwinds slowly (P term ~0). `Boost Status` goes 1 at 105 kPa as usual.
- **Knock:** 6 of the 14 boost events hit the full −8° (final timing down to 9.3–11.7° at 120–130 kPa); the other 8 had little or none (−1.5° at most; e.g. 3,300–4,470 rpm × 121 kPa, 40% TPS, none). So no longer every entry. Still unresolved: det cans.
- **Fuelling and protections:** boost AFR 11.6–12.2 against ~12.2; fuel 293–315 kPa across the injectors (0.1–99.9%); injector duty max 31%; no warnings except knock. Coolant max 94 °C, IAT max 24 °C, oil 99 °C; hot idle oil 131–166 kPa, the lowest (131) at 938 rpm with 96 °C oil. Hot idle dipped to 938–950 rpm at times.
- **VSS spikes:** 2.9/min of moving time (baseline before any filter or firmware change).
- **From the PC log:**
  - `EPS Oil Press Status` and `EPS Oil Temp Status` 5 (armed) for the whole drive, so the file load kept both; lean protection armed for 12 samples, no trip.
  - `Sel. Map Boost` 1 / 2 followed the button; ignition and fuel stayed on map 1; injection angle 300; no lost sync.
  - Knock counts: cyl 3 ×18, cyl 2 ×10, cyl 1/4 none, 9 onsets at 2,920–4,300 rpm × 103–121 kPa.
  - Knock readings again don't respond to timing: at 2,900–4,400 rpm × 108–135 kPa, raw median 364 / p90 490 with 6–8° retard (final 11.4°) against 380 / 468 with none (final 21.3°). Supports noise; det cans decide.
  - Hot idle: 981 rpm at 22.0%, fan off, oil p5 138 kPa, **lambda trim −9%** (it was −2% to −4% in the 10-25 driveway idle), so hot-after-a-drive idle runs rich, near the −10% limit.
- **BOV (Chris):** very loud when venting ("quite extreme"), not much compressor surge. So the stiffer spring is opening well enough; no preload change needed for function.

### 2026-10-25: driveway session on v24 (engine-off GPT tests, warm-up, idle injection angle sweep)

Live data via `meite_comms` (Comms Log frames, not committed); no PC log committed.

- **Warm-up (CLT 36 → 88 °C, ~9 min idle):**
  - idle tracked its target 1,200 → 1,000 rpm (ending 962–998 at 22.0% duty); oil pressure 340 kPa cold easing to 214 kPa at 88 °C; fuel 301–308 kPa across the injectors throughout; AFR on target (14.3–14.6); 17° timing, no knock retard; 14.1–14.4 V.
  - **Lambda trim −7.5 to −10% from 40 to 77 °C** (at the −10% limit at times), −6.5% at 84 °C, −4% at 88 °C: warm-up fuelling (`Inj. CLT Trim` ~40–80 °C) is a few % rich.
  - Harmless; a small trim cut there is a candidate change.
- **Misfire check (warm idle, 60 s, 601 frames):**
  - rpm 998 ± 8.5, no sample-to-sample drop > 40 rpm; AFR 14.46 ± 0.09, never above 14.7; crank/cam IRQs regular, knock readings steady.
  - No misfire signature (a single isolated miss could slip past 10 Hz).
  - The small pops Chris heard are more likely an exhaust joint leak (manifold/turbo/downpipe) or heat ticking; steady AFR argues against a leak ahead of the wideband.
- **Idle injection angle sweep** (live edits of the 1,000 rpm cell, CLT 86–92 °C, fan periods excluded, closed loop on): lambda trim settles to **0.974–0.991 at 300°**, but **1.01–1.03 at 360°, 1.05–1.06 at 420°, 1.05 at 260°, 1.04 at 210°**, and returns to 0.98–0.99 within ~5 s each time 300° comes back (repeatable A-B-A).
  - So **300° needs 3–7% less fuel for the same AFR than any other angle tried** (least fuel lost to the port film / best delivery), i.e. the current setting is already the best.
  - Idle rpm barely moved (970–985 rpm; 420° slightly lower).
  - Each change gave a brief AFR swing (lean when moving away from 300°, rich on returning): the film refilling or emptying. **Keep 300°.** Optional refinement: 280 / 320°.
  - MEITE edits go straight to the ECU (there's no separate burn step), so the sweep changed the ECU itself; the cell was returned to exactly 300 (reads 300.0), so the ECU still matches v24.

### 2026-10-21: v20 street drives either side of a refuel (BOV refitted, fresh 98)

Logs: `logs/2026-10-21_1128_meite-pc_drive-bov-refitted.csv` (902 s, cold start 18 °C) and `logs/2026-10-21_1148_meite-pc_drive-after-refuel.csv` (563 s, hot). Fuel: 5 L fresh 98 plus residue, then +10 L BP Ultimate 98 (order of log vs refuel assumed). BOV refitted with a new vacuum line.

- **Calibration is v20:** boost target max 160 kPa (v17+), Boost Status 0 and Final Duty 0% throughout even at 126 kPa (closed loop would have engaged above 105 kPa), base timing at 2,959 rpm × 117 kPa = 17.5° (v19 table; v16 about 19.8°).
- **Boost (spring only):**
  - max 126 kPa; 8 s above 105 kPa in log 1, 1.5 s in log 2.
  - Bursts were mostly in 2nd gear (corrected 2026-10-21; first read as 1st) at 47–86% TPS, the longest 3.4 s (2,380 → 4,910 rpm, median 66% TPS); 3rd only once, 1.3 s at 2,750–3,200 rpm (100% TPS for ~0.5 s, 115 kPa, knock retard at 3,170 rpm, then lift).
  - In 2nd: MAP 117–126 kPa at 3,000–3,900 rpm, sagging to 110–115 kPa by 4,200–4,700 rpm.
  - Too short and too low a gear to read the spring's plateau.
  - Old-BOV reference: 2026-10-17 reached only 123 kPa with the solenoid at 80%, so the old BOV leak stands; whether the refitted one holds needs the 3rd-gear WOT runs.
- **Knock:**
  - 2,960–4,330 rpm × 105–126 kPa, every boost entry, −8° within 0.1–0.5 s, cyl 2/3 (cyl 1/4 ratio to own light-load baseline 1.1–1.2, cyl 2/3 1.3–1.8 at 110–140 kPa, as before).
  - Readings with 6–8° retard (median 388, p90 458; final 12.4°) match those with none (378 / 440; final 22°) at 2,900–4,400 rpm × 108–135 kPa (combined with 2026-10-18).
  - Count increments at cranking (195 rpm, below the 1,200 rpm min) and one on lift-off at 35 kPa / 0% TPS are noise.
  - Band-pass 6.49 kHz, window 10° + 45°, gain 1.2: plausible for an 83 mm bore (rough rule 6.5–7 kHz), so the filter isn't obviously wrong; the threshold is rpm-only and doesn't rise with load.
- **Fuelling:** boost AFR 11.1–12.3 (median 11.8) against 12.2 target; fuel held 296–310 kPa above MAP; injector duty max 28%.
- **Protections:** `EPS Oil Press Status` 0 throughout both logs (5 on 2026-10-18): oil protection probably not active in the ECU, see handover. Lean protection status 1 (arms only at 130+ kPa, 50+% TPS, 2,500+ rpm; never reached).
- **Other:** warm idle 997–1,005 rpm at 22–24% duty; hot idle oil p5 147–169 kPa; coolant max 93/100 °C, IAT max 26–28 °C.

### 2026-10-18: first v16 drive, BOV deleted (~20 min, old fuel)

Log: `logs/2026-10-18_1121_meite-pc_drive-bov-deleted.csv`, with Comms Log frames captured live by `meite_comms` (knock watched in real time).

- **The BOV was the boost leak.**
  - BOV removed and the port blanked: boost reached 147, 144 and **185 kPa** (4,513 rpm, 98% TPS, low gear), against 113–127 kPa on every earlier drive on the hybrid, including the 2026-10-17 morning drive already on the purple spring with the BOV connected.
  - So the BOV leaked or opened on boost even when referenced.
  - Replace or rebuild it (bench-test: holds 10–15 psi with the reference open, opens on vacuum) before refitting.
- **Boost control:**
  - duty goes to the 80% max from 105 kPa; MAP rose 117 → 185 kPa in ~1 s; the PID then trimmed duty to ~74% as MAP passed the target (172–188 kPa at those points).
  - Overshoot ~6–13 kPa past target; never reached the 190 kPa cut. Spool from ~3,500 rpm.
  - The calibration asks for this much boost: the targets were set when the turbo couldn't reach them.
  - With knock unresolved, cap them (proposed v17) until fresh fuel and det-can testing.
- **Knock:**
  - 6 retard onsets, each to −8°: cyl 3 at 2,463 rpm × 101 kPa (AFR 13.0), 2,989 × 108 (11.6), 2,208 × 94 (12.1), 2,752 × 118 (11.6); cyl 2 at 2,036 × 103 (12.5), 3,173 × 127 (12.3).
  - Base timing 16.5–19.6° at those points; IAT 24–26 °C.
  - All in the 2,000–3,200 rpm × 94–127 kPa band (the transition onto boost, including two at only ~21% TPS in a higher gear at ~2,000 rpm).
  - AFR already rich, so not lean: fuel octane (old tank + booster) and timing.
  - Peaks over threshold were small (380 vs 379) to clear (456 vs 393).
- **Fuel at real demand:** injector duty peaked at 43% (185 kPa), and fuel held 300–315 kPa above MAP throughout; the single 190 kPa reading is a logging artefact (stale MAP sample on throttle lift). So at this demand the pump-side leak isn't costing flow; the bucket test is still the clean check for higher demand.
- **Protections:** lean protection armed (status 4) on boost, AFR on target, no trip; oil pressure status 5 (armed), min 322 kPa above 3,000 rpm. Coolant max 96 °C, IAT max 31 °C.

### 2026-10-17 evening: crankcase breathing baseline

- Engine warm-ish at idle (~1,180 rpm), oil cap off: steady rhythmic air pulses and some oil flung out of the filler (cam spray; the filler sits over the cam).
- Glove over the filler inflates a bit and flutters.
- Breathing: no PCV, both cam-cover outlets to a vented catch can, so the crankcase sits slightly above atmospheric. Engine ~500 km since the hone.
- At ~2,500 rpm the glove inflates, but limply; no visible vapour or smoke.
- The two cam-cover outlets to the can stay open during this, so the glove only sees part of the flow.
- Read as normal-to-mild blow-by while the rings bed in (excessive would inflate the glove taut or blow it off, usually with vapour and a steady rush).
- Catch-can volume over distance not yet recorded.
- The glove reads crankcase pressure (low, which is good for seals and the turbo drain), not total blow-by, since the can outlets carry an unknown share; a few seconds at idle with both outlets blocked would show total flow.

Indirect log checks for a weak cylinder (all warm logs since the rebuild; no crankcase pressure or per-cylinder compression data exists):

| Log | Warm idle rpm | rpm sd | MAP kPa | MAP sd | AFR sd | Idle duty % | Knock noise p50, cyl 2 / 3 / 4 vs cyl 1 (35–60 kPa, 1,500–3,000 rpm) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2025-12-08 (old turbo) | 1,122 | 10.5 | 29.8 | 0.65 | 0.12 | 22.0 | 1.00 / 1.06 / 0.96 |
| 2026-10-07 | 1,004–1,043 | 6–10 | 31.3–31.5 | 0.62–0.63 | 0.04–0.06 | 22.5 | 1.00 / 1.12 / 0.98 |
| 2026-10-16 | 950 | 10.8 | 32.7 | 0.69 | 0.06 | 21.5 | 1.06 / 1.17 / 1.00 |
| 2026-10-17 | 996 | 8.0 | 31.9 | 0.63 | 0.05 | 22.0 | 1.04 / 1.15 / 1.00 |

- **Idle: no sign of a weak cylinder.** Vacuum, rpm and AFR steadiness and the duty needed for ~1,000 rpm are unchanged; idle MAP differences follow idle rpm. A low-compression or misfiring cylinder would raise and unsettle MAP and make AFR jitter.
- **Knock noise: cyl 3 has crept up slightly** against cyl 1 (1.06 → 1.15–1.17 of cyl 1 at light load; cyl 2 1.00 → ~1.05).
  - That is 8–16 counts, close to the channel's resolution, and timing, turbo and temperatures differ between logs.
  - Fits the cyl 3 noise already suspected (heat shield / exhaust contact / mounts), or piston slap.
  - Not evidence of ring damage on its own; keep tracking it, and the leak-down settles it.
- Logs at 10 Hz can't see individual combustion events, so a cylinder-level misfire or compression check isn't possible from them.

Repeat after boost sessions: worse breathing, especially with cyl 2/3 higher on a leak-down, is the early sign of ring-land damage on stock pistons.

### 2026-10-17 evening: v16 burned; ECU settings check

ECU connected (firmware 4.2.1) after Chris burned v16. `tools/meite_check.py check` against v16: 333 of 334 visible driver settings match, including Lambda Authority 10% (only v16 has that), so the ECU holds v16. The exception:

- **EPS: Oil, Oil Pressure "Enabled": ECU No, file Yes.** Oil Temp. "Enabled" is No in both. Offline, with the v16 file open, MEITE showed Oil Pressure Enabled = Yes, so the file loads correctly; the value is lost on the way to (or back from) the ECU.
- **It has never been active.**
  - `EPS Oil Press Status` is 0 in every log since v7 (v7–v15 all enable it in the file), while `EPS Lambda Status` reads 1 from v3 on (lean protection enabled) and 0 in the Dec 2025 log when all protection was off.
  - So status 1 = armed, and oil pressure protection was never armed.
  - Key-on log with v16 burned (17:44, engine off, 210 s, not committed): `EPS Lambda Status` 1, `EPS Oil Press Status` 0, as before.
- **Likely cause (not proven):** the driver has two settings both named "Enabled" (Oil Temp., then Oil Pressure). If MEITE or the firmware matches settings by name when burning or reading back, the pressure flag takes the temperature flag's value (No).
- **Fix (17:50):**
  - Chris set Oil Pressure Enabled = Yes in MEITE while connected, burned, power-cycled.
  - Re-check: ECU now matches v16 on all 334 visible settings (Oil Pressure Enabled Yes, Oil Temp. Enabled No: not shared).
  - Key-on log (17:52, 21 s, not committed): `EPS Oil Press Status` 1, Oil Temp 0, Lambda 1.
  - So setting it in the UI works; the earlier file burn(s) did not carry it.
  - Unknown whether the next file burn will drop it again: check after the v17 burn.

- Logs: `logs/2026-10-17_0834_meite-pc_key-on-leakdown.csv`, `logs/2026-10-17_0837_meite-pc_cold-start-drive.csv`.
- BOV was connected normally for these logs; Chris removed and capped its reference (vacuum) line **afterwards**, to rule out a boost leak.
- Caveat for the next logs: with no reference, the BOV can't vent on lift (compressor surge) and, on many designs, is held shut on boost by its spring alone, so it may leak *more*.
- Bench-test it (10–15 psi on the inlet, reference open; then vacuum on the reference should open it) or blank it off; otherwise reconnect.
- Fuel: old tank with octane booster (to confirm).

- **v12 oil fix works:** engine-off 1.9 kPa. Hot idle 149–160 kPa true.
- **Idle on target:** fan off 996 rpm at 22.0%; fan on 988–1,030 at 24%. Warm idle MAP 31.9 kPa (p5–p95 30.6–33.8): ~70 kPa / ~20.7 inHg below atmosphere, normal for a healthy BP and steady (no sign of a vacuum leak).
- **MAP sensor:** HRT is linear 0 V = 5 kPa to 5 V = 400 kPa (4-bar). Engine off it reads 101.8–102.0 kPa across three logs: plausible barometric pressure. To verify, compare with a nearby weather station's *station* pressure (not sea-level QNH) at the time of a key-on log.
- **Fuel pressure leak-down confirmed:** 161 → 97 kPa in 20 s, 58 at 60 s, 23 at 194 s. Cold start with 21 kPa at crank took 2.5 s.
- **Knock: now cylinder 3, and partly off boost.**
  - 6 retard events, cyl 3 14 of 17 counts.
  - Events at 2,750–2,985 rpm × 92–110 kPa (20.7–22.4° at 92–99 kPa: still fed by the 83 kPa row's 24.25–26.75° at 2,500–3,000), one at 1,448 rpm × 86 kPa / 15% TPS, and one at **3,371 rpm × 46 kPa with 2% TPS**, which can't be detonation: cyl 3's window is picking up noise.
  - Ratios on boost: cyl 3 1.35–1.69×, cyl 2 1.33–1.50×, cyl 1/4 1.1–1.2×.
  - Real knock and noise are now mixed; det cans on a dyno are the way to separate them.
  - Possible cyl 3 noise sources: loose heat shield or exhaust contact near the sensor, injector or valvetrain tick (stiffer springs).
- **Knock across all logs since knock control went on (21 events):**
  - 8 at 2,500–3,000 rpm and 7 at 3,000–3,600 rpm, at 90–130 kPa.
  - Only two below 2,500 rpm under load (2,211 rpm × 92 kPa on 2026-10-07; 1,448 rpm × 86 kPa on 2026-10-17), both cyl 3.
  - At 1,200–2,000 rpm × 90–110 kPa cyl 3 rises 1.39–1.44× vs 1.14–1.36× for the others, so mostly load noise, but only 1–3 s of logged time there: not proof of safety.
- **Light-load VE hole, confirmed.**
  - Warm, closed-loop trim sat at its +20% limit 16% of the time, nearly all in light cruise (0.5–15% TPS, 33–42 kPa, 1,800–3,200 rpm), where AFR still read 15.4–16.8.
  - From steady closed-loop samples in both warm drives (trim × measured AFR ÷ target), the base VE needs ×1.15–1.39 at 24–43 kPa × 1,550–3,400 rpm (worst 33 kPa × 2,250 rpm, ×1.39, 1,197 samples), ×1.05–1.08 at 53 kPa, ~×1.0 from 64 kPa up.
  - The 2,250 rpm column is 20–30% below its neighbours at 24–43 kPa.
- **Acceleration fuelling is adequate.**
  - 19 tip-ins from steady fuelled running: median lean blip only +0.5 AFR over target in the first 0.5 s (above +1.5 in 20–30%), then a rich trough of −1.2 to −2.3 AFR.
  - The big lean readings on tip-in are from coming straight out of overrun fuel cut (exhaust still lean at the sensor) or from the lean cruise cells above.
  - On boost AFR 11.7–12.4 vs 12.4–12.9 target: slightly richer than target.
- **Boost:** still short bursts (longest 2.1 s above 105 kPa; only 26 samples at 90%+ TPS). Peak 123 kPa in 2nd at 60% TPS. BOV was still connected here.
- **This drive was on the purple spring** (fitted the evening before; the 2026-10-16 drive was on green).
  - At 30–60% TPS, warm, boost duty 0% (solenoid only acts above 105 kPa, so spring-only), MAP p90: 2,500–3,000 rpm 101 → 112 kPa, 3,000–3,500 109 → 107 (max 113 → 120), 3,500–4,000 104 → 121 (green → purple).
  - Thin, transient data from different drives and calibrations (v10 vs v12), but it fits exhaust pressure pushing the flap open against the light green spring at part throttle. Full throttle: too few samples to compare.
- **Return-to-idle mechanism (130 warm tip-outs).**
  - (1) Closed throttle in gear: MAP 18–25 kPa, usually no fuel cut (rpm drops under the 1,800 rpm cut minimum before the 1 s delay ends); pulses ~1.3–1.5 ms, AFR 16–44; closed loop paused (MAP < 26).
  - (2) Through 1,600 → 1,000 rpm MAP passes 26 kPa, closed loop re-engages while the wideband still reads decel exhaust, and trim jumps to +17–20% in one sample (WB P term 0.3).
  - (3) ~12.6 AFR for ~3 s while trim decays; rpm undershoots to 850–900 (lean on the way down, timing 17°). v14 adds fuel in exactly these cells (e.g. 33 kPa × 2,250 rpm 32.6 → 53.3), so re-check
  - (1) on v15/v16 before changing overrun or closed-throttle fuel; v16 halves (3).
- **v15 startup on the stand (14:58 log, not driven):**
  - after-start enrichment (+44% at 25 °C) decays to zero in 15 s; closed loop starts at ~36 s (30 s delay), so they never overlap.
  - The coolant trim (+12% → +6%) runs with closed loop, which removed 1–5% at steady idle.
  - Trim touched −20% only during free-rev blips: rich tip-out spikes (9.5–12 AFR, cold accel enrichment + fuel returning) drove it down.

### 2026-10-16: cold/hot starts and first full-throttle runs (v10 assumed)

Logs: `logs/2026-10-16_1921_*` and `logs/2026-10-16_1940_*`. Fuel age not yet recorded.

- **Slow starts track fuel pressure at crank, which bleeds down fast.**
  - The pump only runs at key-on prime (2 s) and again once the ECU syncs, so pressure at crank is whatever is left.
  - Cold (14 °C), 86 kPa at crank 33 s after key-on: 2.2 s cranking (sync +0.3 s, pump/300 kPa +0.9 s, running +2.2 s). Hot, ~124 kPa (key-on ~10 s before): ~1.1 s. Hot, 209 kPa (just after shutdown): instant.
  - Leak-down: 304→215 kPa in 7.5 s; 187→138 in 7 s; 140→124 in 6 s.
  - A healthy system holds for minutes (Mazda TSB 003/99 for '99 NB1s: at least 250 kPa five minutes after key-off; forum rule of thumb: lose no more than ~35 kPa / 5 psi in 10 minutes).
  - Suspects: pump check valve, the FPR6 regulator (seat held open, or diaphragm weeping into its reference hose), a fitting, or a leaking injector (less likely: hot start caught clean at 14.8–15.2 AFR).
  - Once running, starts are clean (no stumble), so crank/after-start fuel tables look fine.
- **Boost: plumbing fix works; runs still too short.**
  - With full throttle (TPS now reaches 100%), duty goes to 65–80% and MAP climbs steadily: 107→120 kPa over 1.7 s at 2,580–3,360 rpm in 3rd; 107→126 kPa over 1.1 s at 3,000–3,480 rpm.
  - Every run ended at 3,300–3,800 rpm with boost still rising, and knock retard (−8°) hit mid-run in 3 of 5.
  - No sign yet of a boost fault; the 19T is only coming on at 3,300–3,800 rpm.
- **Part-throttle boost: hybrid vs old TD04, after the fix.**
  - 90th-pct MAP at 2,500–4,000 rpm, 30–75% TPS, 2nd–4th gear: old TD04 (Dec) 120–132 kPa; hybrid 98–109 kPa.
  - Matches Chris's feel: the old turbo built boost on part throttle, the hybrid barely gets above atmospheric there.
  - Expected for the larger HL turbine housing and 19T compressor.
  - Calibration can help a little (no knock retard mid-spool, boost duty tables, light-load fuelling) but not change the character.
  - Road speed limits make sustained pulls impractical: use a load-bearing dyno for C2/C3, spool mapping and knock with det cans.
- **Knock moved up and got stronger.**
  - 7 retard events, all at 2,740–3,530 rpm × 98–114 kPa, 20–24° advance, AFR 12.0–12.7; cyl 2 (6 events) and cyl 3
  - (4) only. Cyl 2 peaked at 620 against a 482 threshold.
  - Ratios vs own baseline at 110–140 kPa: cyl 2 1.7–1.9×, cyl 3 1.5–1.8×, cyl 1/4 1.1–1.2× (stronger than 1.3–1.4× on 7 Oct, now with more load).
  - Only one event was in the v8 area (2,741 rpm, 105 kPa).
  - Treat as real knock until fresh fuel proves otherwise.
- **Oil pressure conversion table is missing its 0.5 V zero point.**
  - Sensor: combined oil pressure/temperature unit (M10×1.0, ANA V5 pressure / V6 temp, 5 V ref).
  - Engine off it outputs 0.51 V (raw 6,662), the usual zero for a 0.5–4.5 V sensor, but `Oil Press. HRT` maps 0 V→0 and 4.5 V→1,000 kPa, so rest reads 113 kPa.
  - `Fuel Press. HRT` has the correct 0.5 V→0 point.
  - If the oil sensor is also 0–10 bar over 0.5–4.5 V: true = 1.125 × logged − 125 kPa.
  - Hot oil (85 °C+), true: idle 600–1,200 rpm median 167 (p5 143, min 95); 1,800–2,500 rpm 292; 2,500–3,200 rpm 320; 4,200–5,500 rpm 365 kPa. Healthy.
  - But the v7 limits in true terms are only 21 kPa at 1,000 rpm rising to 145 kPa at 4,000+: far too lax at low rpm.
  - Fix the HRT and re-base the limits once the sensor's full-scale is confirmed (the sensor doc's HRT values are in an image).
- **Idle:** warm, fan off 947 rpm at 21.5% (target 1,000); fan on 1,017 at 23.5%. After a hot restart ~810 rpm at 23.5% for the first 20–30 s.
- **Coolant** peaked at 94 °C with the fan cycling; 111 °C readings are first/last-sample logging artefacts. No protection trips.

### 2026-10-07: first v7 logs

Logs: `logs/2026-10-07_0948_meite-pc_warmup-idle-tests.csv` (cold start, Part A) and `logs/2026-10-07_1028_meite-pc_drive.csv` (20 min drive, max 5,178 rpm / 117 kPa, only ~4 s above 105 kPa). Ambient 15 °C. Fuel ~6 months old (98 RON). First per-cylinder knock data on the hybrid turbo.

- **Knock on the hybrid: same cyl 2/3 pattern, and knock control is now acting on it.**
  - Knock retard fired 6 times, each to −7 to −8°, recovering over ~8 s.
  - Five of six were at **2,200–2,650 rpm, 89–115 kPa**, as the car came onto boost, at 22–26° advance.
  - Cylinder 3 logged 7 of 12 knock events, cyl 2 three, cyl 1 and 4 one each.
  - Ratios vs own light-load baseline at 90–140 kPa: cyl 2/3 1.3–1.4×, cyl 1/4 1.1–1.2×, the same as December on the old turbo.
  - The 2,000–3,000 rpm × 83–97 kPa cells (22.5–28.75°) were barely touched by v4/v5, and that is where it happens. Treat as probable light knock.
  - Caveat: the fuel was ~6 months old, and stale 98 loses octane, so some of this may be the fuel; re-log on fresh fuel.
  - The sixth event (5,178 rpm, 60 kPa, 1st gear, rpm jumped 3,000→5,178 in 0.5 s) looks different: possibly wheelspin/clutch slip or mechanical noise; Chris to say what happened at ~10:46:17.
- **Knock response is heavy-handed.** Retard step 1.5° with "Rots./retard step" 0 takes it to the 8° limit within ~0.1 s on a single marginal event. Safe, but costs a lot of power for borderline readings.
- **Return to idle still dips.**
  - After a blip or tip-out, AFR spikes to 17–24 for ~1 s as fuel returns, closed loop winds to +20%, then overshoots to ~12.1 AFR and rpm sags to ~690 (lowest 562 rpm while running).
  - Trim sat at +20% for 8% of the drive: 742 samples were light throttle cruise (VE lean, below), 141 were closed-throttle returns.
- **Light-load VE still lean in cruise.** Mean trim at 25–45 kPa: +9–14% from 1,200 to 4,100 rpm; 45–100 kPa within ±5%. At idle the picture splits by rpm: in the duty sweep, trim was −7% at 840–900 rpm, ~−2% at 1,000–1,040 and +10–13% at 1,200–1,480 rpm (all 29–32 kPa).
- **Warm idle: v6 is close.**
  - Target is 1,000 rpm.
  - Sweep (fan off, CL on, coolant 87–92 °C): 30% 1,482; 27% 1,363; 25% 1,191; 23% 1,041; 22% 1,014; 21% 986; 19% 898; 17% 837 rpm.
  - MAP 29–32 kPa throughout, so no extra-air floor: the valve has full authority.
  - The v6 cell (22.5% at 80 °C+) gives ~1,030 rpm. About 21.5% would hit 1,000.
- **Power steering switch works:** 09:58:31, idle duty 22.5→28.5% (+6%), rpm rose ~100.
- **Idle spark scatter:** set and seen working (adds advance when rpm is below target, e.g. 23.9° at 689 rpm).
- **IAT responds now:** 14–19 °C on the drive, rising at idle and falling when moving. Cold start read 12 °C against a stated 15 °C ambient; a cold-soaked intercooler can read under air temperature, so not conclusive. Sensor body: silver (type still unknown).
- **Dead-time voltage test (A4):**
  - closed-loop trim frozen (limit 20%→0%).
  - Chris saw AFR richen slightly with each load, to 14.2 with everything on.
  - Battery voltage only moved 14.17–14.30 V, so the change isn't dead time; it follows idle rpm (1,040–1,110) across the idle VE cells, which run rich near 1,000 rpm and lean above 1,100 (see sweep).
  - Dead times are fine at running voltage; low-voltage dead times remain untested.
- **Gear detection error confirmed:** 3rd read as 2 in 515 of 733 samples; 4th as 3 in 311 of 312.
- **Hot oil pressure (oil 90–99 °C):** median 258 kPa at 800–1,200 rpm, 367 at 1,800–2,500, 414 at 3,200–4,200; minimum while running 180+ kPa. Clear of v7 limits.
- **Coolant** peaked at 95 °C with fan cycling. No protection trips.
- **Boost:** brief only. Duty went straight to the 80% max while spooling (PID saturated below target, as expected for 150 kPa at 2,500 rpm). AFR on boost 11.5–13.1.
- **Log artefacts:** the last second of the drive log (key-off) shows 113 °C coolant/oil, 50 kPa oil, 6.9 V and 983 knock. Ignore. One 17.5 V single-sample spike in the warm-up log at 10:05:57.

### Earlier (Jul 2026 and Dec 2025 logs)

Biggest finding: closed-loop lambda chasing lean decel readings explains the rich, sagging return to idle. Second: cylinders 2 and 3 show a knock-like pattern at 2,000–4,000 rpm on boost.

Logs: `logs/2026-07-18_1644_sd_onboard-no3.csv` (259 s, light street driving, max 115 kPa) and `logs/2025-12-08_1439_meite-pc_all-channels.csv` (998 s, all channels incl. per-cylinder knock, max 133 kPa). The December log ran the same boosted timing as v1.

- **Decel and idle droop.**
  - With fuel cut off, decel injector pulses are tiny (median 0.32 ms) and the wideband reads 24–50+ AFR.
  - Closed loop wound trim to +20% and carried it into idle: AFR ~12.5 vs 14.4 target as rpm sagged to 980 (18 Jul, 121–124 s).
  - Addressed in v3/v4: closed loop limited to 26–105 kPa, overrun cut re-enabled.
- **Light-load VE ~10% lean.** Steady idle trim +10%, cruise +5–15%, ~0% by 80–100 kPa. Dead time explains at most ~0.06 ms of it. Correct from a clean post-v7 log.
- **Knock, cylinders 2 and 3.** Relative to each cylinder's own 35–60 kPa baseline, cyl 2/3 rise 1.4–1.7× at 2,000–4,000 rpm and 90–140 kPa; cyl 1/4 only 1.1–1.2×. Fades above 4,000 rpm. Consistent with light knock, not proof. Det cans on the dyno.
- **The 524 knock reading** (18 Jul, 1,400 rpm, 77 kPa pull-away) looks like load noise: all four cylinders rise similarly there.
- **Fuel pressure** holds 300 kPa above MAP ±3 kPa. Regulator fine. (Correction 2026-10-17: that is the July log; the **December 2025 log ran ~375 kPa above MAP** (p5 371). Explained by Chris: the FPR6 was first set to read 300 kPa at idle with its vacuum reference connected (manifold ~30 kPa abs ≈ −70 kPa gauge), giving ~370 kPa base; between Dec and Jul he re-set it with the reference disconnected, so base is now 300 kPa and it holds 300 above MAP at every load. The ECU's Injection Driver assumes 300 (Fuel Pressure and Inj Ref Pressure 300), so in December it delivered ~12% more fuel than calibrated; the re-set leaned everything ~11%, which accounts for the light-load "VE ~10% lean" seen from July on (dead time explained only ~0.06 ms), the 20% closed-loop authority used to cover it, and the v13/v14 VE rework that let v16 cut authority to 10%. December fuelling data isn't comparable with later logs without that correction.)
- **Oil pressure** hot minimum ~245 kPa at 1,000 rpm rising to ~445 kPa at 5,000 rpm. Healthy.
- **IAT** flat at 27–29 °C for the whole December log, no response to boost or idle. Suspect slow sensor.
- **Idle valve:** 27.1% = 25.1% table + 2% fan adder gave ~1,214 rpm warm in July. December idle data is confounded by the fan adder and older mechanical settings; use July/new data only.
- **VSS reads mph, accurately (2026-10-21, tyre 205/50 R15):**
  - the calibration's VSS Mode is *Pulses per mile* (4,000), so `VSS Speed` is in mph.
  - Measured rpm per mph across the 2026-10-18 and 10-21 drives, by gear: 205, 123, 88.5, 67.4, 53.7, 45.3; predicted from the gearbox, final drive and a 1.84 m tyre: 199, 120, 87.2, 66.6, 53.0, 44.6.
  - All 1.5% high, as expected from rolling circumference being a little under static (~1.81 m).
  - So ratios, final drive and pulse count are right.
  - Logs before this note that call VSS km/h are wrong by 1.609.
- **VSS noise (2026-10-25, five drives 10-07 to 10-21):**
  - when moving it is clean: against rpm ÷ gear ratio, error mean ±0.07 mph, sd 0.35–0.38 mph (about the 1 mph resolution), 99% within 1 mph.
  - But it has **single-sample spikes at almost exactly 2× the true speed** (e.g. 19 → 38 → 19, 37 → 76 → 37), 1.1–2.3 per minute, 90%+ of all spikes; plus rare wild values (642 on 10-18).
  - Stationary, it sometimes shows phantom 15, 29 or 42 mph (≈ 1×, 2×, 3× of ~14) held for ~2 s, then 0 (3 times in 23 min of idle on 10-07).
  - Pattern fits extra edges on the pulse line (each pulse briefly counted twice; a stray pulse read as a speed until the timeout), i.e. electrical noise or a slow or ringing edge, not a bad sensor.
  - Input: Dig In 4, 1 kΩ pull-up to 5 V; MEITE has no VSS filter setting.
  - Effects: brief one-sample gear misreads (harmless while gear-based boost isn't used), a jumpy dash speed, and analysis needs a 3-sample median.
  - If it matters later (gear-based boost, launch or traction control): check the VSS wire's routing away from COP and injector wiring, its shield/earth, and ask Motorsport Electronics about a small RC filter at the input.
  - Spike rate (moving) tracks **engine rpm and load, not road speed**: 1.1/min below 1,500 rpm, 2.2–2.4 at 2,000–3,000, 4.6 at 3,000–4,000, 6.7 above 4,000 (few samples); 1.3/min at <2% injector duty rising to 6/min at 10–20%; flat at ~2/min across 3–45 mph.
  - That points at ignition noise (more spark events per second, higher firing voltage under load) from the COP conversion: coil earths, coil supply wiring and VSS wire routing are the suspects.
  - Earths: the car already has extra copper earth straps (Chris, 2026-10-25), so a missing earth is unlikely; corroded ends or a shared sensor earth are still possible.
  - Hardware fix to try: 100 nF ceramic capacitor from the VSS pin to sensor earth at the ECU (time constant 0.1 ms with the internal 1 kΩ pull-up; VSS is at most ~150 Hz at 4,000 pulses/mile, so real edges are unaffected), plus coil earths on a short heavy lead to the head/block, not shared with sensor earths.
  - Re-check spike rate in the next drive log.
  - VSS Source also offers CAN, but only for a device sending the speed in ME's format.
  - (Third-party lead, unverified: a GitHub project for a PowerTune dash on an ME442 MX-5 sends GPS speed as CAN 0x340, bytes 0–1 little-endian km/h × 0.008, 10 Hz, mapped to `ME1_In_1` in ME1_4.dbc; its settings show "Driven/Undriven Speed Source", i.e. newer firmware than 4.2.1.)
  - **Second hypothesis (2026-10-25, forum lead):** on Miatas the cruise/ECU speed signal can come from a **reed switch in the instrument cluster** driven by the speedo cable ("RSW" circuit; reported for the NA, NB1 not confirmed).
  - Reed contact bounce would also give exactly 2× single-sample spikes, and engine vibration would make it worse with rpm and load; a magnet parked at the switch threshold explains the stationary phantoms (seen at 1,300–1,550 rpm).
  - It also fits the wire not entering the engine bay.
  - Separating test: rear on axle stands, engine off, ignition on, PC log, turn a rear wheel by hand: 2× spikes with no ignition running = reed bounce.
  - Fix for bounce: a bigger capacitor (470 nF–1 µF; 0.5–1 ms with the 1 kΩ pull-up, still fine below ~100 mph) or a Hall-type speed sensor.
  - **Update 2026-10-25: no speedo cable on this car** (electronic speed sensor in the gearbox), so cluster reed-switch bounce is unlikely; ignition noise and earths are the prime suspects again.
  - The engine-off wheel-turn test still separates sensor/connection problems (spikes with the engine off) from engine-generated noise (clean with the engine off).
  - Unknown: whether the ECU reads the gearbox sensor directly or a square wave re-sent by the cluster.
- **Why gear detection reads one gear low:**
  - `VSS Calc. Speed` is 1.16–1.18 × `VSS Speed` in every gear, and the ECU's `VSS Gear` reads 3rd as 2nd (2,015 of 2,710 samples), 4th as 3rd, 5th as 4th and 6th as 5th (1st and 2nd right).
  - VSS Gear Settings `Magic Mult` is 0.08; the measured mph per (rpm ÷ overall ratio) is 1/14.8 = 0.0676, i.e. 60 × 1.81 m ÷ 1,609 m. 0.08 corresponds to a ~2.15 m tyre.
  - Fix in v23/v24: Magic Mult 0.08 → 0.068 (0.08 ÷ 1.17); check `VSS Gear` against rpm/mph in the first log.
  - Effect today is small: Boost Target Gear Limit (185 kPa in 1st/2nd, 300 otherwise) also applies in 3rd, and the targets are capped at 160 kPa anyway; Gear Shift (flat shift) is disabled. It matters before gear-based boost work.
- **Gear detection reads one gear low in 3rd and 4th** (Dec log, gear from km/h per 1,000 rpm vs `VSS Gear`). 1st and 2nd are correct. 3rd reads as 2 in 267 of 355 samples; 4th reads as 3 in 189 of 190.
  - The six gearbox ratios match the 6-speed, so the error is likely the final drive, tyre size or VSS pulse setting.
  - Effect: the 185 kPa 1st/2nd boost limit (v3) usually applies in 3rd too.
  - That errs safe, but it must be fixed before gear-based boost work.
- **Which hardware each log saw.**
  - Both logs are after the engine rebuild, so oil pressure references, idle and light-load findings hold for this engine.
  - The December log was on the **old standard TD04**: its boost-side findings (cyl 2/3 knock pattern at 90–140 kPa, max 133 kPa) came from a different turbo with different spool, exhaust back-pressure and charge temperatures.
  - Off-boost knock noise floors (used for v5 thresholds) are engine noise and should carry over.
  - The v5 timing pull stays as a precaution, but the knock picture on the hybrid needs new per-cylinder logs.
- **Boost control** has no base duty (OL and CL initial duty tables all zero). In July, duty sat at a flat 65% as MAP crossed 105 kPa, which looks like a fixed spool value rather than PID output.

## Open items

### Car checks (Chris)

- [x] **Ignition timing** set and checked with a timing light by Chris after the engine rebuild (reported 2026-10-23). If the damper or trigger is ever disturbed: Ignition Driver `Fixed Fire` = Yes (10°) in the UI, light on cyl 1 via a short HT extension, then back to No and re-check oil protection.
- [x] **Wastegate flap and preload checked; purple spring fitted** (2026-10-17).
  - Still to confirm: purple running / full-open pressure, and whether ~7 psi is catalogue or measured with preload.
  - Original note: **Wastegate preload / opening pressure** (engine cold, off).
  - The turbo has a small 0.41 A/R housing and the vendor claims standard TD04 spool, so turbo size alone shouldn't cost 20–30 kPa at part throttle; its 11% larger wastegate port gives exhaust pressure more area to push the flap open against the light green spring (opens ~5 psi vs the vendor's 8 psi actuator).
  - Check rod preload against the closed flap (per Forge's instructions), opening pressure with a hand pump (aim ~8 psi), and that the flap seats and the arm moves freely.
  - Re-check spring-only boost (C2) after any change
- [x] **BOV** refitted 2026-10-21, vented with a stiffer spring since 2026-10-26, venting well on the 2026-10-31 drive. Original item: port blanked for the 2026-10-18 drive; refitting 2026-10-20 (unit status to confirm). Bench-test (holds 10–15 psi on the inlet with the reference open; opens on vacuum), then reconnect. Don't drive long with it removed (surge on lift)
- [ ] **Fuel pressure leak-down** (161 → 23 kPa in 195 s). **Cause found 2026-11-25: the FPR6 regulator bleeds to the return, probably by design (see Fuel system in the handover). The pump-side diagnosis below is superseded and kept for the record.** Still open: ask Turbosmart; the flow check (bucket test) before the dyno. Original item: after shutdown, watch fuel pressure in MEITE while pinching the return line (holds → regulator) or the feed between pump and rail (holds → pump check valve); neither → injector. Workaround: key on, wait for the pump to stop, crank straight away
  - **2026-10-17 evening, diagnosed (engine off, recorded live via `meite_comms`; ECU fuel sensor is on the feed line, the analog gauge on the FPR6):**
    - after the prime (307 kPa) pressure falls 307 → 200 kPa in ~2 s, 150 in ~4 s, ~55 at ~55 s.
    - Feed hose clamped hard at the rail: the FPR6 gauge (rail side) held while the ECU sensor (pump side of the clamp) kept falling at the baseline rate → rail, injectors and FPR6 are tight.
    - Return clamped: both kept falling at the baseline rate → not the FPR6 seat.
    - **Leak is on the pump side**, between the pump and the rail:
    - (1) a feed-line fitting incl. the fuel pressure sensor's fitting/tee (check for dampness first),
    - (2) the in-tank pump-to-hanger hose/coupler,
    - (3) the DW200 check valve.
    - An in-tank hose leak also bleeds fuel back while running, cutting flow at high demand: fix before boost, and watch fuel − (MAP − 100) under load.
    - Fuel pressure protection (EPS: Fuel Press.) is disabled in v16
  - Engine-bay feed fittings (incl. the sensor's) and the fuel filter connections: checked, no obvious drips or wetness.
    - Still worth a look: the feed line under the car (prime 3–4 times in a row, then look for a damp patch or fuel smell; the leak is only a few mL per prime).
    - Most likely now in the tank: pump-to-hanger hose/clamps, then the DW200 check valve
  - **In-tank repair dropped (Chris, 2026-10-31).** Earlier note, 2026-10-17: deferred until the hardtop comes off. Until then: key on twice before cold starts; and before any high-fuel-flow run (C2, dyno, sustained boost) do the bucket test below. Pass → boost OK before the tank job; low flow → tank job first
  - Tank access is a big job (roll cage bolted over it), so first tell a holding-only leak from a flow leak from the engine bay: **bucket test** (return hose into a sealed can, pump on for exactly 10 s by bridging the relay or summed primes; DW200 nominal ~255 L/h at 40 psi ≈ 0.7 L/10 s at ~300 kPa and charging voltage, approximate).
    - Well under ~0.5 L → in-tank hose split or weak pump: open the tank before any boost.
    - About right → check valve only: fit an inline one-way valve in the feed outside the tank (near the filter or upstream of the sensor tee) to fix hold pressure and slow starts.
    - Meanwhile check fuel − (MAP − 100) at high injector duty in every log, and use key-on twice before cold starts
  - Running fuel pressure so far (all logs since Jul): fuel − (MAP − 100) median 298–301 kPa, p5 293–298; at each log's highest injector duty and on boost, median 302–308.
    - Dips below 275 kPa are single samples (0.1–0.4 s), mostly on throttle lift at 3–18% duty: regulator lag or channel timing, not supply.
    - But injector duty has never exceeded ~18% (capacity ~85%), so the pump has not been asked for real flow yet: these logs can't rule out a flow-limiting in-tank leak.
    - The bucket test or a logged full-load run on a dyno will
  - 2026-10-17: FPR6 vacuum reference hose dry (no fuel), so the diaphragm isn't leaking into the manifold.
    - Remaining suspects: pump side (DW200 check valve, which DW factory-tests, or the in-tank hose/coupler), FPR6 seat, injectors or fittings (incl. the plugged spare FPR6 port).
    - Only a few mL escaping drops the pressure this far, so no visible fuel doesn't rule anything out.
    - Pinch only plain rubber hose (not braided/PTFE/nylon/hard line), clamp within 1–2 s of the prime stopping, never prime or run with the return clamped; if the lines are all AN/braided use temporary inline ball valves instead.
    - `tools/meite_comms.py watch` shows Fuel Press. live
- [ ] **Boost leak test:** cap the turbo inlet, pressurise the intake to ~1 bar, listen / soapy water
- [ ] **Crankcase breathing:**
  - (2,500 rpm glove check done 2026-10-17: limp, no vapour) empty the catch can and note date/odometer, check volume after a few hundred km; check the can's vent/filter is clear (a blocked vent raises crankcase pressure and can back up the turbo oil drain).
  - Repeat the idle glove check after boost sessions and compare with the 2026-10-17 baseline
- [x] Fueling Mode was set Off and burned for the compression test (2026-10-18), then restored to Fully Seq and burned; `meite_check.py working` at 10:46 showed MEITE's working copy identical to v16 (settings and tables)
- [x] Restart after the compression test (2026-10-18 11:08, v16, cold 17 °C, watched live via `meite_comms`): started first time; idle 1,110 → 1,205 rpm (cold target 1,200) at 34.8% duty, MAP 37–41 kPa, rpm/MAP/AFR steady (all four cylinders firing), oil 347–365 kPa, fuel 302 kPa across the injectors, 14.2 V.
  - Closed loop came in ~30 s after start and briefly sat at the new −10% authority limit (AFR ~14.1 vs 14.65 target, 3 s) while the coolant warm-up trim is high: cold idle runs slightly rich now that authority is 10%.
  - Harmless; if it persists in warm-up logs, trim `Inj. CLT Trim` at 10–40 °C by a few % (v15 startup log: closed loop removed 1–5% at steady idle, 25–40 °C)
- [x] **Ignition dwell vs the Toyota COPs: matches the kit maker's spec.**
  - Kit: GFB Developments MX-5 1.8 NA/NB COP conversion (Denso coils, wired sequential with ME221/442 connector).
  - GFB: "On aftermarket ECU's be sure to lower your Dwell to 2.5ms at 12v"; v16 `Ign. Dwell` is exactly 2.5 ms at 12 V.
  - Only remaining check: misfire signs on the first boost runs.
  - Earlier note: `Ign. Dwell` is flat across rpm, voltage-compensated: 2.5 ms at 12 V, 2.05 at 13.8, 1.9 at 14.4, 1.8 at 15 V, up to 5 ms at 6 V.
  - Logged running dwell 1.84–3.13 ms (median 2.02 at 13.9 V); cranking ~3.4 ms at ~10.2 V.
  - Denso smart coils limit their own saturation, so over-dwell is protected; under-dwell gives a weaker spark, which shows up first as misfire at high cylinder pressure (boost).
  - The one table found online for "common Denso coils" (part number cut off) runs ~2.2 ms at 15 V, i.e. a little more than ours: so ours looks on the short side but plausible.
  - Next: read the coil part number (on the body), find its datasheet dwell; watch for misfire signs (AFR spikes lean, rpm stumble) on the first boost runs; feel coil temperature after a drive.
  - Raise dwell only with evidence (or the datasheet).
- [x] **Compression test (2026-10-18, cold engine, all plugs out, WOT, fuel off, coils unplugged, ~5–6 strokes each):** cyl 1 198–200, cyl 2 204, cyl 3 195, cyl 4 210 psi. Spread ~7% (inside 10%), no low cylinder, incl. the knocking 2/3. Plugs (BKR7E) even light brown on all four, no specks or metal. **No sign of ring or land damage**; leak-down not needed unless something changes. Baseline: repeat the same cold test (same gauge, same crank time) after the dyno or a season of boost
- [ ] Leak-down: only if breathing worsens or a repeat compression test shows a cylinder dropping (air at the filler = rings)
- [ ] **Knock noise on cyl 3:**
  - look for a loose heat shield or exhaust contact near the knock sensor, and injector / valvetrain tick.
  - Of 19 knock events in the 2026-10 drives, ~14 were under steady acceleration (throttle within ±10% over 0.5 s, revs rising): real knock or steady load noise.
  - ~4 were on throttle lift (−18 to −98% in 0.5 s, incl. the 46 kPa one), when the engine rocks on its mounts: check for exhaust / downpipe / heat shield contact on snap lift-off, poly mount bolt torque (factory or bush maker's figure, car on its wheels), and that the knock sensor is torqued and its wire secure.
  - Mounts can't cause real detonation, only impact noise
- [ ] Record tyre size; confirm the final drive (for gear detection)
- [x] Which stronger spring is on hand: Forge purple (fitted the evening of 2026-10-16)
- [ ] After the heat-wrap removal and mount change (2026-10-17): compare cyl 3 light-load knock noise and lift-off knock events with earlier drives (mount bolts re-torqued to spec)
- [ ] **Hardtop touches the roll bar** (Chris, 2026-12-28): the factory hardtop (bolted down) contacts the Brown Davis bar in two places at the top.
  - Not yet known: whether the black metal piece on the hardtop at the contact is removable trim or bonded structure.
  - Next: mark the contact points (tape and marker) and look for fasteners along the piece.
  - Trim it only if it is non-structural; otherwise use the slack in the hardtop and bar mounting holes, then ask Brown Davis about factory hardtop clearance.
  - Don't slot, grind, bend or shim the bar or its feet.
- [x] **AC button and blower:** the button has its own ground and no longer goes through the blower switch (Chris, 2026-12-31), so map 2 doesn't depend on the blower.
- [ ] **Later: move the map switch off the AC button** (Chris, 2026-12-31), to free it in case AC is refitted. Waits for a two-switch panel, a project of its own; nothing to change until then.
  - Look at the aux connector first: is pin 13 empty, and what is wired to 11 and 12?
  - Wire a latching switch from aux 13 (Dig In 3) to aux 20 (sensor ground), with nothing from the heater controls in between. If illuminated, use a two-pole switch so the lamp's 12 V stays off the ECU input.
  - New calibration version once wired: Dig In 3 `N/C` → `Map Sel. Switch`, Dig In 2 `Map Sel. Switch` → `N/C`. Same sense as now: open = map 1, grounded = map 2, so a broken wire gives normal boost.
  - Confirm with the engine off: `Sel. Map Boost` follows the new switch and ignores the AC button.
  - If AC is refitted: put the button back on its factory wiring and use Dig In 5 (1P) as `AC Switch`, not Dig In 2, so the blower, evaporator sensor and pressure switch can all stop the compressor (see Factory AC wiring). Then set up `AC Ctrl. Settings`.
  - Second panel switch: no use decided, and no free aux digital input for it.
- [ ] **Planned: drive-by-wire conversion** (researched 2027-01-02; nothing fitted). Wanted for deleting the cable, pedal response and idle control; no power gain. Do it after the v29 logs, spring test and boost baseline, so airflow and idle don't change in the middle of them.
  - **Plan:** DigiTune DBW Throttle Driver (£105, 10 A max) in pedal mode, NC pedal and G19 pedal adapter (both on hand), new Bosch 60 mm throttle body. The NC throttle body on hand is the fallback.
  - **Why not the ME442's own DBW:** it needs 2 pedal + 2 throttle signals; the TPS wire covers one and the three aux analogue inputs are taken by the oil and fuel sensors, which stay. The H-bridge is listed for the wire-in ME442, but only on "some models" of the plug-in, and ME's guide shows no H-bridge pins on the aux connector.
  - **Limits of pedal mode:** the ECU can add idle air but can't close the throttle (no traction, torque or over-boost throttle cut, no blips), and no cruise control. The ECU's fuel/spark protections work as now.
  - Wiring (DigiTune manual rev 2, December 2026):

    | DigiTune pin | Connects to |
    | --- | --- |
    | 1, 11 | Throttle motor + / − (calibration says if they need swapping) |
    | 13, 14, 15, 16 | Throttle 5 V, sensor 1, sensor 2, sensor ground |
    | 17, 18, 19, 20 | Pedal 5 V, sensor 1, sensor 2, sensor ground |
    | 19 (shared) | Also the ECU's existing TPS wire, so TPS reads 0% at idle even with the plate held open |
    | 9 | ECU idle valve output (LS 9) only; insulate the old valve's 12 V feed |
    | 12, 2 | Ignition-switched 12 V, fused 7.5 A or higher; chassis ground |
    | 3, 4 | CAN high, low: optional, for logging (ECU aux 18, 17; 500 kbps from v29, shared with the MFD15; DigiTune termination on only if it is at the end of the bus) |

  - **Idle:** idle duty on pin 9 adds up to 10% throttle; the old idle valve goes. Config file `DigiTune_DBW_Pedal_Low_Side_Idle.conf` (assumes LS 9 is low-side; if idle falls when the ECU asks for more air, it's the wrong file).
  - **Calibration (new version when fitted):** TPS calibration, `Idle OL Duty`, `PWM Min/Max Duty` (17/40 now), `Exit Idle Duty`, fan and power steering adders. Rough estimate only: warm idle near 4–5% throttle = 40–50% duty, above today's 40% max, so raise the max before the first start. `DBW Settings` Mode stays Off.
  - **Throttle size decided: 60 mm, not 68** (Chris, 2027-01-02). The 68 would save only ~1 kPa at full power (rough estimate at ~250 hp, 185 kPa), which boost control can make up, and passes ~28% more air per 1% of throttle, so idle and light throttle would be coarser. Measure the manifold opening before choosing the adapter.
  - **Parts to settle:**
    - Bosch `0 280 750 151` (60 mm; 60 × 60 mm bolt pattern per Chatham CNC's listing) with plug and terminals, from a reputable dealer.
    - Adapter: DigiTune (£40, listed for a "60mm VAG" body) or Chatham CNC (lists the `151` on 1994–2005 1.8 manifolds). Alternative for the NC body: SPS (€180).
    - [x] NC pedal mount: G19 Engineering pedal adapter, on hand (Chris, 2027-01-02). Listed for right-hand-drive NA/NB with an NC pedal.
    - NC pedal plug: G19 also lists a 6-way plug for the NC pedal or throttle body, if the pedal came without one.
  - **Open questions:**
    - DigiTune: is 488 Hz OK on pin 9; what happens if the idle signal is lost; has an NC pedal been used; does their adapter take the `151` and fit a 1999–2000 manifold; gaskets and bolts; used on boost?
    - Bosch motor current (must be under 10 A) and pinout, from the data sheet.
    - NC pedal pinout, from an NC workshop manual; meter both signals through full travel.
  - **Adapter:** 3D print (ABS is fine) for engine-off DigiTune setup and fit checks only (plate swing, motor and plug clearance, charge pipe and BOV, old idle air port, coolant hoses). Run the engine only on a metal one, after a leak test: a print can creep with heat, be attacked by fuel vapour, and leak or crack under boost.
  - **Safety:** DigiTune firmware 1.2.0 or later; locking pedal plug with supported wiring (the unit can't detect the whole plug coming off and the throttle may hold its position). A fault turns the motor off and the throttle springs to slightly open; the pedal stays dead until the ignition is cycled. Do every check in section 10 of the manual with the engine off first.
  - Alternatives looked at: SPTRONICS (closest rival), RM Racing (rpm-based throttle map), LDperformance, DBWX2. Their manuals haven't been read.
- [ ] Optional hardware: pre-turbo (exhaust) pressure and temperature sensors; EGT. The aux analogue inputs look full (see ECU inputs and aux connector), so a pressure sensor needs an input found first.
  - Assessment 2026-10-19: an EGT probe (K-type, pre-turbo in the manifold collector; the ME442 has EGT settings and `EPS: EGT` protection) is mid-priority.
  - Useful for sustained boost (track, long hills): catches lean or heavily retarded running (EGT climbs when knock control pulls timing) and protects the turbine.
  - It does not detect knock, responds in ~1–2 s, and short road pulls never reach steady EGT.
  - A pre-turbo pressure sensor is arguably more useful for tuning: it shows exhaust back-pressure vs boost, which drives residuals and boost VE on the small 0.41 housing.
  - Dyno operators usually bring their own EGT probes

### Driving and logging

- [ ] Log every drive (item written for v16) (all channels, 10 Hz, per-cylinder knock on).
  - Check: cruise trim at 24–53 kPa × 1,500–3,400 rpm within ±5% and rarely at the ±10% limit (if it sits at the limit, VE is still off there: refit, don't raise authority); warm idle ~1,000 rpm; engine-off oil ~0.
  - Include several lifts to idle from 2,500–3,500 rpm
- [x] Run the old fuel down off boost, then fresh 98 (note the date). No boost runs before then. Done: tank siphoned 2026-10-19, fresh 98 from 2026-10-20/21
- [ ] Fill VE data gaps (`docs/ve_coverage.png`, `tools/vetools.py coverage`; aim ≥20 s steady per cell): 3,400–4,300 rpm at any load (e.g. 3rd at ~60–75 km/h); 64–100 kPa at 1,850–3,400 rpm (steady moderate throttle, hills in 4th/5th); 1,250–1,550 rpm at 43–53 kPa. Don't lug: keep under ~60 kPa below 1,500 rpm
  - 2026-10-18 drive (v16, higher gears tried): **v14's light-load VE is confirmed** on its first real drive: median fuel need 0.96–1.05 in every cell with data (24–53 kPa × 800–2,800 rpm), i.e. within ±5%, no refit needed there.
    - Still too little steady data for the gaps: 1,250–1,850 rpm × 43–75 kPa got 1–8 s per cell, 64–100 kPa × 1,850–3,400 rpm 1–5 s, nothing at 3,400–4,300 rpm.
    - "Steady" means throttle and MAP held still for a few seconds; short higher-gear cruises with throttle changes don't count.
    - Hold a constant throttle for 20 s+ (cruise control style): 6th/5th on a flat road, then on a long gentle hill for the 64–87 kPa rows
- [ ] Then refit VE with `tools/vetools.py fit` (base = the calibration in the car when the logs were made; `--into` the latest version). Check the 3,800 rpm column and 64–100 kPa first

### Calibration

- [x] **Oil pressure protection not armed in the ECU** (2026-10-17): set in MEITE while connected, burned, power-cycled; sticks, Oil Temp. Enabled stays No, `EPS Oil Press Status` = 1
- [x] Done: v20 dropped it again, and the v21/v22 workaround held through three file burns (2026-10-25). Reporting it to Motorsport Electronics is still worthwhile. Original item: after the next file burn (v17), run `meite_check.py check` connected: if Oil Pressure Enabled has dropped back to No, file burns lose the second "Enabled" (report to Motorsport Electronics, and re-set it in the UI after every burn until fixed)
- [ ] First drive with oil protection armed: confirm no false trips (limit 60 kPa at 1,000 rpm rising to 200 at 4,000+; 300 ms; 2,000 rpm limit). Cold idle and hot idle oil should stay well above it (hot idle p5 143 kPa)
- [ ] Knock: v8/v11 pulled timing at 2,000–4,000 rpm × 83–111 kPa. Re-check on fresh fuel; the 83 kPa row (24.25–26.75° at 2,500–3,000) still feeds 90–97 kPa. Separate real knock from cyl 3 noise before pulling more (dyno with det cans)
- [ ] Knock control: gentler retard (smaller step or rotations per step) once timing is safer; it goes to −8° on a single marginal event
- [ ] Return-to-idle dip: lean on the way down, then closed loop re-engages on stale lean readings and overshoots rich (mechanism in the 2026-10-17 findings). v16 cuts authority to 10%.
  - On the v16 log, check lifts to idle: lowest rpm, AFR in the 2 s after closed loop re-engages.
  - If still dipping, next levers: closed-loop Max MAP Delta (300, units to confirm in the ME442 manual) to hold trim while MAP rises, overrun Min RPM / init delay, then 24–33 kPa × 1,000–1,600 rpm VE
- [ ] Hot restart idles ~810 rpm for 20–30 s: consider an after-start idle adder
- [ ] Injection angle (nice to have, **idle done 2026-10-25: 300° is best**, see findings; revisit at higher rpm and load later, e.g. on the dyno): `Inj. Angle` is 300° flat, End of Pulse (logged start = end − pulse width, so angles count forward; if 0° is cyl 1 firing TDC, as assumed, injection ends ~60° before overlap TDC, i.e. on a closed intake valve: a sensible default). Test at warm idle and steady 2,500 rpm cruise with closed loop on: try 240, 300, 360, 420°, a minute each; best is the angle with the steadiest rpm/AFR and lowest lambda trim. Not a power or knock item
- [ ] **GPT tables (all six unused):**
  - each `GPT ... Config` driver is a router with editable inputs and outputs (link IDs).
  - Inputs: any channel, incl. another GPT's output (links 2089–2094), so tables chain.
  - Outputs offered by default: the table's own input, the firmware's GPT modifier inputs (links 2095–2101: injector PW trim, target AFR trim, ignition add, boost CL trim, GPT rpm limit, idle duty add) and the table's own PWM output. 2026-10-24: on the IO Setup tab each link is a searchable list of every channel (`Dummy [3000]` = unused), so in principle any channel can be picked as an output.
  - The firmware's designed modifier inputs are 2095 Inj. PW GPT Trim, 2096 Target AFR GPT Trim, 2097 Ign. Adv. GPT Add, 2098 Boost CL GPT Trim, 2099 Dash Chan 1, 2100 GPT rpm limit, 2101 Idle PWM add. 1026 is `Inj. Angle Final` and 701 `Knock CLT Scaling` (the CLT scale table's output; that table is disabled): these are values the firmware computes, so a GPT writing them may be overwritten each cycle or may win, depending on undocumented execution order.
  - Open question for MEITE / Motorsport Electronics: can an output target other links, e.g. `Inj Angle` (1026) or `Knock Lvl. Scaling` (701), and does it add to or replace the value? A MAP-based knock threshold would address the load-dependent knock noise.
  - Test any such link stationary first, watching `Inj. Angle Final` / `Knock Acc. Lvl.` in a log.
  - **2026-10-25 engine-off test, injection angle (v24 burned, GPT 2D 1: Tbl In = TPS, Out = Inj. Angle Final [1026], 0% → 300, 100% → 400):** 913 Comms Log frames over 90 s while sweeping the pedal.
  - Two float fields (frame offsets 722 and 752) followed exactly 300 + TPS (300.0 at 0%, 349.6 at 49.6%, 400.0 at 100%), and no field held the table's 300 any more (before the test `Inj. Angle Final` was a constant 300).
  - One field is the GPT output, the other most likely `Inj. Angle Final`: **the GPT write appears to replace the firmware's injection angle, with no fighting.**
  - To confirm: `Inj. Angle Final` in a PC log of the same sweep; and check it still holds with the engine running (at idle, 300–400° is harmless).
  - Confirmed by the next capture: with the GPT pointed elsewhere, offset 752 (= `Inj. Angle Final`) went back to a constant 300 while 722 (= the GPT 2D 1 output) still tracked the table.
  - **Knock threshold (same day, GPT 2D 1 table 0% → 400, 100% → 900, output `Knock CLT Scaling` [701]):** the GPT output tracked 400–900 but `Knock CLT Scaling` and `Knock Acc. Lvl.` stayed at 800 (cold: 16 °C × 2 on the 400 raw threshold) all through the sweep: **the firmware overwrites 701**, so this route doesn't work (output link setting to be confirmed).
  - Next to try: output = `Knock Acc. Lvl. Raw` [700]; if the coolant scaling is applied after the GPT runs, the threshold would read 2 × GPT cold (800 → 1,800) and keep its coolant scaling.
  - **Repeated with output `Knock Acc. Lvl. Raw` [700] (first attempt void, wrong channel):** GPT output tracked 400–900, but `Knock Acc. Lvl. Raw` stayed 400, `Knock CLT Scaling` 800 and `Knock Acc. Lvl.` 800 at every pedal position: also overwritten.
  - Same with output `Knock Acc. Lvl.` [702] (the final threshold): stayed 800.
  - **Conclusion on 4.2.1, engine off: a GPT can replace the injection angle but not the knock threshold** (700, 701 and 702 all recomputed by the firmware).
  - A load-dependent knock threshold needs firmware support (ask ME; check 4.5.5+); until then the remedy for the boost-entry noise question is det cans on the dyno.
- [ ] **Firmware (2026-10-25 research):**
  - car runs Gen2B **4.2.1** (the newest listed on ME's support page for the Gen2B plug-in, DEF62).
  - ME's Gen2B release notes (Google Doc linked from motorsport-electronics.co.uk/support) list later versions: **4.4** traction control and **VSS filtering**; 4.5.5 custom filtering per analog channel; 4.6 DBW autotune, decel enleanment, live reporting of unassigned inputs; betas 8.0-RC1 (unified Gen2B/Gen2D, 1 kHz processing, staged boost control, boost map blending), 8.0-RC3 (**X-tau wall-wetting transient fuel model**), 8.1-RC2 (**user-defined CAN RX/TX with DBC import**, wideband closed-loop PID), 8.2-RC1, 8.3-RC2 (fault-code log, needs MEITE 3.2+, defs v88).
  - **Already asked (Nov 2023, ME support ticket):** Chris reported VSS noise starting when the COPs went in (stationary readings jumping 0 ↔ ~90 km/h); ME replied that their beta firmware has improved VSS filtering and sent a build for this exact board: `ME442-V2B-PNP_MX5-9900_70_4_5_5` (4.5.5, defs 70), plus the release-notes link.
  - Never flashed: the car is still 4.2.1 / defs 62.
  - Before flashing still check: whether the calibration migrates (new defs could change the .mecal layout `tools/mecal.py` and `meite_check.py` rely on, and the duplicate-name oil bug); and whether VSS filtering applies only to traction control.
  - Not before the spring test and dyno baseline; read and save the ECU first.
  - **Defs 70 vs 62 comparison (2026-12-03, from the 4.5.5 file's definition block; values aren't in it, MEITE migrates by name):** 44 of 48 drivers and all 88 tables unchanged (VE, ignition, boost, idle migrate; `mecal.py`/`meite_check.py` format still fits).
  - Check by hand after flashing: **`Fan Settings` → `Fan/CEL Settings`** (`Fan Sel. Idle Add.` → `On Fan`; fan temps 92/89 °C and idle adder may revert); **`Output Settings / Coil Type` (ours IGBT/Passive) removed**, new `Ignition Driver / Coils Rest State` (ask ME what's right for the Denso COPs before starting); `Crnk./Cam A Auto-Adapt` → `VR Auto-Adapt`; `AE Settings` gains `Enabled` and table `AE TPS Equiv. Load` → `AE/DE TPS Equiv. Load` (tip-in stumble risk if they don't carry); VSS `Source`/`Pulses per distance` (4000) → driven/undriven sources, pulses and **filtering** (the VSS filtering is on the speed input, not only for TC); `HB Out ±` → `DBW Plus/Minus` (unused); alternator gains `Min V Limit`.
  - New in 4.5.5: **decel enleanment** (DE Settings + `Inj. DE Trim`, `DE CLT Trim`, `DE RPM Clamp Trim`), **Analog Filtering** per channel incl. the knock sensor, traction control.
  - EPS: Oil still has two params named `Enabled` (burn bug may persist).
  - The Comms Log frame map will likely need rebuilding. The .mefw stays out of the repo.
  - Install guide (NB 1999–2000, for the VSS pin): motorsport-electronics.co.uk/wp-content/uploads/2023/09/ME221_ME442-MX59900-Install-Guide.pdf
- [x] Gear detection read one gear low from 3rd up: Magic Mult 0.08 → 0.068 in v23/v24; confirmed 1st–5th on the 2026-10-31 drive (6th not used). Before the fix, the 185 kPa 1st/2nd boost limit applied in 3rd too
- [ ] Over-boost cut is a temporary 190 kPa (v9), equal to the peak target; reset after the duty tables are done. PWM max duty 80% until C3 shows what duty gives the peak target
- [ ] Extend the top VE row 205 → ~230 kPa before any targets above ~200 kPa
- [ ] Idle voltage test for low-voltage dead times (needs voltage to actually drop)
- [ ] Ask Motorsport Electronics for the INJ-650 dead time table; read the injector part number if visible
- [ ] ME442 manual: does fuel pressure protection compare fuel − MAP? What does "CL Req. Boost Delta" do?

### Dyno session (load-bearing dyno; road speed limits make sustained pulls impractical)

- [ ] Spring-only boost at 0% duty (C2) and manual duty steps (C3): more duty must give more boost
- [ ] Boost VE so actual AFR = target, then boost AFR targets ~11.5–11.8 from ~140 kPa and ~11.0 near peak (rule of thumb for stock pistons; confirm with EGT / det cans). Closed loop stays off above 105 kPa
- [ ] Knock with det cans at 2,000–4,000 rpm on boost; set knock thresholds; final timing
- [ ] Boost CL initial duty table from the duty steps; enable "use initial duty table"; tune PID; then raise the over-boost cut to ~20 kPa above peak target

### Done

- [x] Boost solenoid re-plumbed (2026-10-07): it was backwards (unpowered = actuator vented). Now unpowered = supply → actuator (spring pressure), powered = actuator vented
- [x] Oil pressure HRT fixed and oil limits re-based in true kPa (v12); confirmed ~2 kPa engine-off
- [x] Light-load VE hole fixed (v13) and smoothed (v14)
- [x] Idle duty sweep, PS idle-up, idle spark scatter, IAT response (2026-10-07)
- [x] Logs vs rebuild (both after); July log on the hybrid with the Forge actuator

Decided: no AC, so AC control stays disabled. Boost targets stay as they are (max 190 kPa) until the duty tables are done. Do knock and boost runs on fresh fuel only; note fuel age on every log. Closed loop stays off on boost (CL max 105 kPa). Keep the green spring until the preload check says otherwise. New calibration versions are new `_vN` files; never edit an existing version's file.

### Other car notes (not calibration)

- Gears hard to select when stationary: check the floor mat isn't under the clutch pedal (also check full throttle reaches ~100% TPS), then bleed the clutch with fresh fluid.
  - The NB 6-speed's shift turret shares the gearbox oil (no separate turret oil, unlike the 5-speed), so check the gearbox oil level and age.
  - The short-shift kit adds effort but doesn't cause drag.
- Turbo choice: compared with the old standard TD04, the hybrid makes little boost on part throttle at 2,500–4,000 rpm (98–109 vs 120–132 kPa). Check preload before blaming the turbo.
- **2026-10-17: downpipe heat wrap removed** (degraded). Loose wrap can buzz or slap and read as knock (cyl 3 is the suspect): compare cyl 3 light-load knock noise (ratio to cyl 1 was 1.15–1.17, see the 2026-10-17 breathing/ring-health table) on the next drive. Expect a little more under-bonnet heat; watch IAT.
- **2026-10-17: poly engine mount bolts loosened and re-torqued to spec** (to relieve bush preload, for less vibration). Watch for any change in lift-off knock events, since engine rock shows up as knock-sensor noise.
- **2026-10-17: BOV** reference line removed and capped after the morning logs; planned short drive with the BOV deleted (port blanked) to see whether boost builds better.
  - Expect compressor surge on lift-off; keep it light on the old fuel.
  - Then bench-test the BOV, reconnect with a short 3–4 mm vacuum hose to the manifold after the throttle, and do the boost leak test.

## Logging and reference numbers

Log everything the December log had, at 10 Hz, including per-cylinder knock (off in the July SD logging setup).

| Reference | Value |
| --- | --- |
| Warm idle MAP | 29–34 kPa (~32 typical, ~20.7 inHg vacuum) |
| Closed-throttle decel MAP | 17–25 kPa |
| Warm idle (v12, 2026-10-17) | 996 rpm at 22.0% fan off; ~990–1,030 at 24% fan on |
| Knock noise floor, loudest cylinder (clean, 35–90 kPa) | ~250–300 below 3,000 rpm; ~370 at 4,000–4,500 |
| Hot oil pressure (true gauge, from v12) | median ~167 kPa at idle (p5 143); ~292 @1,800–2,500; ~320 @2,500–3,200; ~365 @4,200–5,500 rpm. Logs before v12 read 1.125×true+~110 high |
| Fuel pressure | 300 kPa above MAP |
| Battery voltage, running | 13.8–14.6 V |
| Injector headroom | 640 cc × 4 at 85% duty ≈ 330–350 crank hp |
| Boost targets (table 1) | 150 kPa below 2,500 rpm; peak 190 kPa at 4,000–5,000 rpm; 170 kPa from 6,500 rpm |
| Rev limit | 7,400 rpm warm; 5,000 rpm at 115 °C coolant |
| Engine-off MAP (barometric) | 101.8–102.0 kPa |
| Fuel pressure leak-down (engine off) | 161 → 97 kPa in 20 s, 58 at 60 s, 23 at 194 s (should hold for minutes) |
| Spring-only boost (expected, green Forge spring) | opens ~135 kPa, runs ~170 kPa (Forge rating; not yet measured) |

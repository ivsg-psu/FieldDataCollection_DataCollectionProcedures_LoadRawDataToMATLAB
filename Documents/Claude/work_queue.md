# Work queue: LoadRawDataToMATLAB   (updated 2026-12-27)
Next IDs: Q004 · S001 · W014 · D003 · T001 · B001 · L001 · R001
<!-- Kit v0.9. The kit's startup hook shows Claude this file from the top down to the Item notes, Finished or Done section, each line cut at about 260 characters: keep the important parts near the top, and every card shown (the start-up text ends with "cut for length" when it is not; long sections go below Item notes). The priorities are cards: skill session-handoff and its cards.md (template, fields, rules; Kit W084). Claude updates the ID ledger in the same edit that assigns an ID. -->

## Goals
*Two to five goals: what will be true, for whom, and what shows it is reached. Every card names one. Claude drafts them marked (draft); the user confirms.*
- **G1 (draft) The demo and the tests run cleanly on a fresh copy of this repo, for anyone who downloads it.** Done when: both finish without errors on a fresh copy and git shows no changed file afterwards.
- **G2 (draft) This library holds each loading function once, under its own name, after the comparison with its sister repos.** Done when: no function here is still named `fcn_DataClean_...` and no call here points to a missing function.
- **G3 (draft) The README describes this library, for a new user.** Done when: every function, script and picture it names exists in this repo.

## Names
*Names a cold reader (who knows the user's projects but not this session) would not know.*
- **rawData**: one MATLAB structure per bag recording, with one field per sensor.
- **main loader**: `fcn_LoadRawDataToMATLAB_loadMappingVanDataFromFile`, which loads one bag folder and calls one small loader per sensor.
- **the hold**: Sean's word that code fixes wait until all related repos can be compared (D002).

## Priorities
*As of: 2026-12-27 05:12*
*One card per topic, its open W- and T-items inside, ranked in the user's order (#1 first); 7 cards or fewer recommended. Only this repo's own work. Fields and rules: skill session-handoff, cards.md.*

### #1 Every function here has one home and one name after the comparison
*This repo was split out of DataCleanClassLibrary in September 2025. 29 old functions here still carry the DataClean name. The full function list is written; Sean compares the repos before any code changes.*
- **Status:** Waiting
- **Goal:** G2
- **What:** decide what happens to the 29 old `fcn_DataClean_...` functions, and repair the calls to functions that do not exist.
- **Why:** two repos with the same functions drift apart, and nobody knows which copy is right.
- **How:** Sean compares the function lists of the repos; Claude then makes the agreed changes here, with a test for each repaired call.
- **Then:** a release, asked for by Claude and made by Sean.
- **Next by:** Sean
- **Next:** lift the hold on code fixes once the repos are compared.
- **Sean's part:** Heavy: the comparison decides which repo keeps which function
- **Duration:** Claude 1 h, Sean 1 h
- **Can start:** when Sean lifts the hold
- **Waits on:** Sean's word on the hold (D002)
- **As of:** 2026-12-27 05:12
- **W-items:**
  - W010 (Sean, heavy): the 29 old functions in `Functions/DEPRECATED/` are kept, moved or removed as Sean decides; next: Sean's comparison
  - W003 (Claude, waiting): no call points to a missing function; next: repair the 3 calls listed in the item notes. Resumes when: the hold is lifted

### #2 The demo and the tests run on a fresh copy and change no tracked file
*Read, not run. The demo's data is not here, later demo sections call functions the old way, and several tests save over example data that git tracks.*
- **Status:** Waiting
- **Goal:** G1
- **What:** make the demo reach its end, and make tests write only to ignored folders.
- **Why:** a new user cannot see the library work, and one test run can silently replace the example data.
- **How:** first a run in a throwaway copy to confirm each fault; then small fixes, one at a time.
- **Then:** the full test suite once, then a release request.
- **Next by:** Sean
- **Next:** lift the hold on code fixes.
- **Sean's part:** Light: lift the hold, later look at the demo's plots
- **Duration:** Claude 3 h, Sean 15 min
- **Can start:** when Sean lifts the hold
- **Waits on:** Sean's word on the hold (D002)
- **As of:** 2026-12-27 05:12
- **W-items:**
  - W001 (Claude, waiting): the demo runs to its end without `LargeData/` or drive F:. Details in the item notes. Resumes when: the hold is lifted
  - W012 (Claude, waiting): the main loader loads or skips every sensor instead of stopping on purpose at untested ones; details in the item notes. Resumes when: the hold is lifted
  - W004 (Claude, waiting): the tests write to no tracked file and say clearly when `LargeData/` is missing. Resumes when: the hold is lifted
  - W002 (Claude, waiting): `fcn_LoadRawDataToMATLAB_saveRawDataMatFiles` works with only its two required inputs. Resumes when: the hold is lifted
  - W007 (Claude, waiting): the two folder loaders no longer call the DebugTools function that will stop working (request REQ_DebugTools_W055); next: write the receipt, in the next session. The fix resumes when: the hold is lifted
  - W008 (Claude, waiting): one list of needed libraries, and only libraries the code calls. Resumes when: the hold is lifted

### #3 The README describes this library
*The README is still the text of the Laps repo, which this one was copied from.*
- **Status:** Waiting
- **Goal:** G3
- **What:** write the README's function list, usage and set-up for this library; decide on the leftover Laps files.
- **Why:** a new user is told to run `script_demo_Laps` and reads about functions that are not here.
- **How:** Claude drafts from the code's headers in the README's own layout; Sean reads it.
- **Then:** goes into the next release.
- **Next by:** Sean
- **Next:** say when the comparison is far enough that the function names are settled.
- **Sean's part:** Light: read the draft, 15 min
- **Duration:** Claude 1 h, Sean 15 min
- **Can start:** after the comparison
- **Waits on:** Sean's comparison of the repos (D002)
- **As of:** 2026-12-27 05:12
- **W-items:**
  - W005 (Claude, waiting): README.md is about this library. Resumes when: the hold is lifted
  - W006 (Sean, light): the leftover Laps files (`Documents/LapsLibrary.pptx`, two zips in `Releases/`) are kept or removed

## Waiting on the user
*Only what is still undecided or untested; answered items come off as soon as they are read. A BUG answer closes the test and the fix becomes a card.*
### Questions
*Self-contained: files, items, options (recommended first), what each leads to. Asked through the Kit's chat (setup report, 2026-12-27).*
- Q001: In LoadRawDataToMATLAB, which units do the IMU fields use (accelerations XAccel, YAccel, ZAccel and turn rates XGyro, YGyro, ZGyro)? The code states units for GPS but none for these. DataCleanClassLibrary asked the same (its Q001). (A) m/s^2 and rad/s; Claude writes that down. (B) Other units; Sean names them. (C) Not known; Claude looks at the example data to infer them.
- Q002: Are these three draft goals for LoadRawDataToMATLAB right: G1 the demo and tests run cleanly on a fresh copy, G2 each loading function exists once and under its own name after the comparison with the sister repos, G3 a README about this library? (A) Yes, in this order. (B) Yes, in another order; Sean gives it. (C) Change them; Sean says how.
- Q003: In LoadRawDataToMATLAB, the tracked file Data/ExampleData_fromLoadRawDataFromDirectories.mat is 38 MB, over the 20 MB limit; two test scripts load it. What should happen to it? (A) Keep it as an approved exception, recorded; the tests keep working on a fresh copy. (B) Replace it later with a smaller one, for example 5 recordings instead of all; needs a code session. (C) Move it to LargeData/, no longer tracked; two tests then fail on a fresh copy.

### Tests to run
*T-step ranges and the design file they are in.*
- (none)

## Bugs (open)
*Full B-items are kept here until closed (skill debugging).*
- (none proven; faults suspected from reading are W001 to W004)

## Rules learned (to place into the kit)
*`L### (<who>, YYYY-MM-DD HH:MM) "<their words>" → proposed layer: global / skill / project`*
- (none)

## Item notes
*Longer records of cards, by ID, when a card would grow too long. All found by reading on 2026-12-27; nothing was run.*
- **W001, the demo** (`script_demo_LoadRawDataToMATLAB.m`):
  1. Lines 235-260 need `LargeData/2024-07-10` and `2024-07-11`, not in this copy.
  2. Lines 702, 794, 886, 979, 1131 and 1274 give `loadRawDataFromDirectories` 7 inputs; it takes at most 6 (its line 110, checked at 153).
  3. Lines 641, 735, 827, 919, 1013, 1218 and 1306 give `mergeRawDataStructures` 5 inputs; it takes at most 4 (its line 82, checked at 125).
  4. Line 1036 needs a drive F:; line 1166 is the bare word `URHERE`, which stops the script.
  5. Lines 618, 712 and 804 open a log in `Data/RawDataMerged/...`, a folder that no file in git creates.
  Small test that settles 2 and 3: one call of each with that number of inputs, expecting an error about too many inputs.
- **W002**: `fcn_LoadRawDataToMATLAB_saveRawDataMatFiles.m:124` tests `2 <= nargin` before reading the first optional input, but two inputs are required, so a call with just those two reads an input that is not there. Small test: call it with two inputs.
- **W003, calls to functions that do not exist here:**
  1. `Functions/fcn_LoadRawDataToMATLAB_loadRawDataFromFile_LiDARs.m:225` calls `..._loadRawFromFile_sickLIDAR`; the function is now `..._loadRawFromFile_LidarSICK`.
  2. `Functions/UNTESTED/fcn_LoadRawDataToMATLAB_loadRawDataFromFile.m:191` calls `..._loadRawDataFromFile_Lidar`.
  3. `Functions/UNTESTED/fcn_LoadRawDataToMATLAB_loadRawDataFromFile_Input_Steering.m:51` calls `..._fillEmptyStructureVector`, which exists only under its DataClean name.
  The files in `Functions/DEPRECATED/` also call missing functions; that belongs to W010.
- **W004, tests:**
  1. `LargeData/` needed: script_test_fcn_LoadRawDataToMATLAB_loadMappingVanDataFromFile.m:102-107 and ..._loadRawDataFromDirectories.m:208-214.
  2. Tracked files overwritten: listed in `CLAUDE.md`, Gotchas.
  3. The saveRawDataMatFiles test takes its target folders from a MAT file, so it may write outside this copy (lines 79-94). Small test: read the `folder` field stored in that file.
  4. No test for `..._loadRawDataFromFile_LiDARs` nor for any of the 16 loaders in `Functions/UNTESTED/`. (Corrected 2026-12-27: the main loader names 9 of them but stops before each call, W012.)
  5. The last full run in the tracked log (committed 2025-11-28) shows 19 test scripts and one error: a missing example file, which has the same name as one now in `Data/`.
- **W012**: `fcn_LoadRawDataToMATLAB_loadMappingVanDataFromFile.m:417-593` has `error('Need to add test case')` or `error('Need to test')` before the calls for SICK, Hemisphere, Novatel, Garmin, ADIS, Transform, Velodyne, Ouster IMU and most SparkFun messages. They came with commit 4fb59b4 (2025-11-24); release v2025_09_23b has none. Small test: load a small folder with one ADIS file, expecting that error.
- **W005**: README.md names `script_demo_Laps`, 9 `fcn_Laps_...` functions and pictures that are not in this repo; it links to PathClassLibrary as the main dependency, which the code does not call by name.
- **W007**: `Functions/fcn_LoadRawDataToMATLAB_loadMatDataFromDirectories.m:232` and `..._loadRawDataFromDirectories.m:238`. The request also says that copies of script_test_all_functions.m call two more functions that will stop.
- **W008**: the demo installs PathClassLibrary, GetUserInputPath, PlotRoad, GeomClassLibrary and GPSClass (lines 86-104); `dependencies.json` lists DebugTools, GeometryClass and PlotRoad. A search found no call to the first two or to GPSClass by function name.

## Finished (newest first)
- 2026-12-27 W013: answered REQ_DataCleanClassLibrary_W011 (first-commit hashes, meaning of ROS_Time, Ouster), with a correction to W009.
- 2026-12-27 W011: header dates, first authors and git hashes of all 90 .m files sent to DataCleanClassLibrary, as an addition to W009 (REQ_LoadRawDataToMATLAB_W011; asked for by the Kit's session).
- 2026-12-27 W009: the list of all functions sent to DataCleanClassLibrary for Sean's comparison (REQ_LoadRawDataToMATLAB_W009; read from `main`, commit 67da2a9).
- 2026-12-27 Project set up from Claude_BrennanStarterKit (core, matlab).

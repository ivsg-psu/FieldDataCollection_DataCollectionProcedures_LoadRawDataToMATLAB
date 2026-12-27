# LoadRawDataToMATLAB   (project code LRAW)
<!-- Kit v0.9 (DRAFT), roles per KIT-D029. Made from Claude_BrennanStarterKit profiles: core, matlab on 2026-12-27. Fill in every <...>; delete sections that don't apply. Keep under ~100 lines: this file loads in every session in this repo. -->

**Owner: Sean Brennan (sbrennan@psu.edu)**   <!-- The repo owner (KIT-D029): reviews and merges into main (in branch mode Claude makes its own claude/ branches, KIT-D053; in owner-commits mode the owner makes them), approves exceptions, deletions and copies between repos. Skills say "the repo owner" and mean this person. -->

**Session marker: 📥 LoadRawDataToMATLAB**   <!-- One icon per project, from the list in the kit README; no two projects share one (KIT-D022). Every message starts with it, then the time. A second session on this project at the same time adds its role: 📥 LoadRawDataToMATLAB·UI. -->

**This file and `Documents/Claude/` are this project's rules and record.** Nothing else holds project rules (no copies in a Claude app project, no stray how-we-work files). If another document disagrees with this one, say so to the user.

## Never open   <!-- KIT-D042. Files and folders Claude must never read, search, copy or check, even when asked indirectly. Each line here ALSO gets deny rules in .claude/settings.json, so Claude Code enforces it: "Read(/<path>)", "Edit(/<path>)" and "Bash(*<distinctive part of the name>*)" (a single leading / means "from the repo root"; use /<folder>/** for a whole folder). Never "//C:/...": with the colon it matches nothing (sandbox test 2026-12-07). The Read rule stops Claude's file tools and cat; only the Bash rule stops Windows type and Get-Content; the rule in the global CLAUDE.md covers everything else (scripts, MATLAB, wildcard names). Delete this section only if the repo has no such files. -->
- (none: Sean Brennan, 2026-12-27)

## Git
- GitHub: ivsg-psu/FieldDataCollection_DataCollectionProcedures_LoadRawDataToMATLAB
- **Git mode: branch mode**   <!-- "branch mode" (default: Claude commits and pushes only claude/… branches; the repo owner merges into main) or "owner commits" (opt-out: Claude never commits). The two modes differ in .claude/settings.json. To switch modes, the repo owner runs the kit's update_repo_kit.ps1 -GitMode branch (or owner): it changes this line and the settings together, keeping the repo's own rules. Details: skill git-workflow. -->
- File sizes: under 20 MB may be committed; over 20 MB goes to `LargeData/` (never committed) unless the repo owner approves an exception, recorded in `Documents/Claude/style_exceptions.md` (KIT-D030). (GitHub warns at 50 MB and refuses 100 MB.) No `LargeData/` folder yet. One tracked file is already over the limit: `Data/ExampleData_fromLoadRawDataFromDirectories.mat`, 38 MB (Q003).

## Purpose
Loads "raw" field data, mainly the CSV files parsed from the Penn State Mapping Van's ROS bag files, into MATLAB structures (`rawData`), one field per sensor; then plots, saves (MAT), and merges sequences of them (from script_demo_LoadRawDataToMATLAB.m:12-13, 170-183). It was split out of DataCleanClassLibrary on 2025-09-19 (from script_demo_LoadRawDataToMATLAB.m:18-19).
State: in this copy the demo stops at its first data case, since its data in `LargeData/` is not here (from script_demo_LoadRawDataToMATLAB.m:235-260; read, not run).

## Start here
- State: `Documents/Claude/handoff.md`, `work_queue.md`, `decisions.md` (the kit's start-up hook, installed on each computer, shows Claude the top of the handoff and the open work at session start).
- Paths on this computer (where this repo is, Claude's work folder `Project_LoadRawDataToMATLAB`, git, MATLAB version): `CLAUDE.local.md`, one per computer, not committed. If it is missing, ask the user and create it from the kit's template.
- Design and reference docs: `Documents/Documentation_LoadRawDataToMATLAB_<topic>.md`.
- Using the Claude app instead of Claude Code: paste `Documents/Claude/claude_app_project_instructions.md` into the app project's instructions.

## Commands
- Demo, in MATLAB from the repo root: `script_demo_LoadRawDataToMATLAB` (from script_demo_LoadRawDataToMATLAB.m). It downloads libraries and overwrites tracked files: read Gotchas first.
- Full test suite, from the repo root, after the demo's set-up sections (lines 58-154) have run: `script_test_all_functions` (from Functions/script_test_all_functions.m:52-53, 155). It needs `LargeData/` and overwrites tracked files: Gotchas.
- Rebuild or batch command: none (no such script in the repo).

## Layout (only what differs from the profile's standard)
- `Functions/`: the 20 current functions and 19 test scripts (from the file list).
- `Functions/UNTESTED/`: 16 loaders for single sensors, without test scripts. The main loader names 9 of them, but an `error('Need to ...')` line stops it before each call, so none is reached (from Functions/fcn_LoadRawDataToMATLAB_loadMappingVanDataFromFile.m:417-593; W012).
- `Functions/DEPRECATED/`: 32 old files, 29 of them functions still named `fcn_DataClean_...`; nothing outside this folder calls them (from a search of all .m files).
- `Data/<date>/<bag name>/`: one MAT file per bag, made by the demo; `Data/TestLoadData/`: small CSV files for the tests (from the file list and script_demo_LoadRawDataToMATLAB.m:437-446).
- `Documents/LapsLibrary.pptx` and `Releases/BreakDataIntoLaps_*.zip`: left over from the Laps repo this one was copied from (from their names and git history; not opened).

## Single sources ("one list in one place")
- Which ROS topic is which data type: `fcn_LoadRawDataToMATLAB_determineDataType` (from its lines 166-194; no EDIT HERE block).
- Fields of each sensor's structure: `fcn_LoadRawDataToMATLAB_initializeDataByType` (from its lines 176 on).
- Test sites, scenarios and the plotting origin of each: `fcn_LoadRawDataToMATLAB_identifyDataByScenarioDate` (from its lines 162-329). The demo repeats the origins by hand.
- Libraries needed: two lists that disagree, `dependencies.json` (3) and script_demo_LoadRawDataToMATLAB.m:83-104 (5, plus DebugTools): W008.   <!-- Other files point to the list instead of copying it (example: "what never goes to the student repo: README.md, 'What stays in this repo'"). -->

## Conventions for this repo
- GPS: latitude and longitude in degrees, altitude in m, position in ENU (east, north, up) in m, velocity in m/s, ground speed in km/h, roll, pitch and yaw in degrees, "ISO coordinates" (from Functions/fcn_LoadRawDataToMATLAB_initializeDataByType.m:208-242).
- IMU accelerations, turn rates and magnetic field: UNCONFIRMED, the code states no units (Functions/fcn_LoadRawDataToMATLAB_initializeDataByType.m:265-285); waiting on Sean (Q001).
- Each time is kept three ways: `GPS_Time`, `Trigger_Time`, `ROS_Time`; `centiSeconds` is the sample period in 0.01 s (from the same file:176-179). `ROS_Time` is when the data arrived in the bag (line 204); DataCleanClassLibrary's main gives it another meaning and adds `Bag_Time`, which does not exist here (from REQ_DataCleanClassLibrary_W011).
- Input checks and debug printing are switched by the environment variables `MATLABFLAG_LOADRAWDATATOMATLAB_FLAG_CHECK_INPUTS` and `..._FLAG_DO_DEBUG`; a last input of -1 means fastest mode (from script_demo_LoadRawDataToMATLAB.m:134-137 and Functions/fcn_LoadRawDataToMATLAB_determineDataType.m:79-98).

## Related repos
- Change requests to any repo go to the shared folder `%USERPROFILE%\Desktop\Claude\Requests\<that repo>\`, never into that repo (skill `change-requests`, KIT-D052).   <!-- kit line: update_repo_kit.ps1 keeps it current -->
- DataCleanClassLibrary: where this code came from. Its unmerged branch of January 2026 moves 60 functions out to this repo's release `LoadRawDataToMATLAB_v2025_09_23b` (from the Kit's task text, not checked here). Six names changed here after that release (W009).
- DebugTools: installer, input checks, folder making, printing. PlotRoad: all map plots. GeomClassLibrary: one color function (from searches of Functions/; Functions/fcn_LoadRawDataToMATLAB_plotRawDataPositions.m:228).
- PathClassLibrary, GetUserInputPath, GPSClass: the demo installs them, but no call to them was found by name (W008).
- LoadWorkZone: the key to the allowed `Identifiers` (from Functions/fcn_LoadRawDataToMATLAB_loadRawDataFromDirectories.m:33-34).

## Glossary
- bag: a ROS recording; here, a folder of CSV files parsed from one (from Functions/fcn_LoadRawDataToMATLAB_loadRawDataFromDirectories.m:38-43).
- rawData: one structure per bag, one field per sensor. Merged: consecutive bags joined into one rawData (from the header of Functions/fcn_LoadRawDataToMATLAB_mergeRawDataStructures.m).
- Identifiers: the labels of a recording: project, stage, scenario, treatment and so on (from Functions/fcn_LoadRawDataToMATLAB_loadRawDataFromDirectories.m:19-31).
- GGA, VTG, GST, PVT: the GPS message kinds, one CSV file each (from Functions/fcn_LoadRawDataToMATLAB_loadMappingVanDataFromFile.m:487-553).

## Gotchas
Read, not run (setup, 2026-12-27):
- The demo overwrites tracked files: `Images/` (script_demo_LoadRawDataToMATLAB.m:271-274, 327-330, 386-389), `Data/RawData/` (367-379), the MAT files under `Data/<date>/` (437-446); it also downloads libraries into `Utilities/` (123) and writes to a drive F: if there is one (1036-1040).
- Tests overwrite tracked example data: Functions/script_test_fcn_LoadRawDataToMATLAB_loadMappingVanDataFromFile.m:113, ..._loadRawDataFromDirectories.m:222, ..._saveRawDataMatFiles.m:94, 129, 144, and images in ..._plotRawDataPositions.m:80-84, 106-110, 135-139.
- The saveRawDataMatFiles test writes to the folders stored inside a MAT file (lines 79-94), so probably to the path of the computer that made it, not to this copy.
- The test runner appends to the tracked log `script_test_fcn_LoadRawDataToMATLAB_all_stdout.txt` (Functions/script_test_all_functions.m:52-53).
- The main loader stops with an error on a bag folder that holds, for example, ADIS IMU, Hemisphere or SparkFun PVT files; since release v2025_11_24 it loads only encoder, trigger, their diagnostics and SparkFun GGA files (W012).
- README.md describes the Laps library, not this repo; its demo name `script_demo_Laps` does not exist here (W005).
- `fcn_DebugTools_listDirectoryContents` stops working in a coming DebugTools release; both folder loaders call it (W007).

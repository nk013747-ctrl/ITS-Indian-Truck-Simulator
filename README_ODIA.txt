ITS INDIAN OFFROAD TRUCK SIMULATOR - Android Studio Project

Ehi ZIP re V111 HTML game ku Android app WebView bhitare chaliba pain project banajaichi.

APK build kariba pain:
1. ZIP extract karantu.
2. Android Studio re 'Open' kari ITS_Indian_Offroad_Truck_Simulator_Android_Project folder select karantu.
3. Android Studio Gradle sync sesa heba ku diantu (internet darkar heipare).
4. Build > Build Bundle(s) / APK(s) > Build APK(s) click karantu.
5. APK app/build/outputs/apk/debug/app-debug.apk re miliba.

Important:
- Ehi project source package; compiled APK nuhe.
- Ei environment re Android SDK/Gradle build tools nahi, tenu APK compile ebam real phone test kara jaiparinahi.
- Play Store release pain alaga signing, privacy policy, screenshots, testing ebam Play Console submission darkar.

V111 CHECK / FIX (2026-12-25):
- AndroidManifest.xml re INTERNET permission add kara jaichi, karana game re OpenStreetMap iframe/map links achhi. Eha bina WebView re online map load heiparibani.
- 20 inline JavaScript blocks Node.js syntax check pass karichhi.
- Android SDK/Gradle build tools ebam real Android phone test ei environment re available nuhen; APK build success ba gameplay stability confirm kara jaiparinahi.


V114 RURAL HIGHWAY UPGRADE (2026-12-25):
- Added low-poly Indian village homes, verandas, doors and courtyard details.
- Added palm/banana-style roadside vegetation, tea-stall details and water tower.
- Added a lightweight animated opposing-lane mini-truck and direction board.
- Scenery uses guarded drawing calls so a scenery error does not stop the main driving loop.
- Source-only update: Android APK build and real-device visual/performance testing are still required.

V117 REAL ROAD MATCHING SYSTEM (2026-12-25):
- Added a multi-stop OSRM driving-route request using OpenStreetMap road data for Jeypore, Koraput, Sunabeda, Pottangi, Salur and Visakhapatnam.
- Converts returned route coordinates into a cumulative-distance corridor and offsets 3D scene drawing calls laterally so the simulated road corridor follows broad mapped route bends.
- Shows route-data status in the Real Route panel and uses an approximate waypoint fallback if the routing service or internet is unavailable.
- This is broad route-shape matching, not lane-level reproduction, exact terrain/elevation, exact building placement or live GPS navigation. The public routing endpoint requires internet and may have availability/rate limits.
- 23 inline JavaScript blocks passed Node.js syntax validation. Android APK build and real-device gameplay/visual testing remain outstanding.

V119 TRUCK SUSPENSION, GHAT CLIMBING & DOWNHILL BRAKING (2026-12-25):
- Added a stylised ghat grade profile with an uphill section and a downhill section.
- Heavy-load uphill acceleration is reduced; high gears lose more speed on the climb, encouraging low-gear selection.
- Downhill gravity adds controlled speed, with gear-dependent engine braking when the accelerator is released.
- Downhill speed is capped in this short demo section; service brake response remains active.
- Suspension telemetry now reports UPHILL / DOWNHILL / LEVEL, vibration and selected-gear engine braking. Ghat roughness increases chassis movement.
- This is a gameplay physics approximation, not measured vehicle dynamics or real surveyed road gradients.
- All 24 inline JavaScript blocks passed Node.js syntax validation. Android SDK/Gradle build and real-device gameplay testing are still required.


V120 UPDATE: Accident ପରେ body scratch/dent visual ଦେଖାଯିବ। Garage ରେ Bodywork (55 tokens), Headlight Service (35 tokens), ଏବଂ Full Repair (80 tokens) in-game services ଯୋଡ଼ାଯାଇଛି। ଏଗୁଡ଼ିକ simulated game currency ମାତ୍ର।

V121 UPDATE – TRUCK SHOWROOM & CABIN
-----------------------------------
- Showroom now has three selectable visual truck paint packages:
  Hill Cargo 6x4 (green), Long Haul 10-Wheel (blue), and Premium Transport (amber).
- Selecting a package updates the live 3D truck body and cab colors.
- Added Classic, Blue, and Amber cockpit dashboard preview themes.
- All showroom selections are simulated game features and use no real payment.
- Existing V120 damage and garage repair systems remain in the project.
- Validation: all 25 embedded JavaScript blocks passed Node.js syntax checking.
- Android APK build and on-device visual/gameplay testing have not yet been performed.


V123 UPDATE:
- Cabin view-ରେ steering input ଅନୁସାରେ driver arm/hand animation ଅଧିକ ଚଳନଶୀଳ।
- Gear up/down କଲେ synthesized gear-shift sound cue।
- Driver/gearbox status feedback।
- Existing tap-to-start engine audio ଅବିକଳ; V123 gear-aware RPM response ଯୋଡ଼ିଛି।
- Audio browser support ଓ user tap ଉପରେ ନିର୍ଭର କରେ।


V124 INDIAN HIGHWAY TRAFFIC AI (2026-12-25):
- Improved the existing mixed traffic generator for cars, trucks, buses, bikes and tractors.
- Added smoother lane movement and overtaking indicators, traffic slowdowns, close-gap response and a red-signal approach slowdown.
- Added brake-lamp feedback and a compact nearby-traffic / overtaking / braking status badge.
- Existing collision detection and mobile controls are retained.
- All 27 embedded JavaScript blocks passed Node.js syntax validation. This is a gameplay AI approximation; Android APK build and real-device visual/performance testing remain outstanding.


V125 UPDATE (25-12-2026): Added periodic police speed-checkpoint warning (65 km/h), railway crossing status panel, and safe following-distance feedback. This is a source project update; APK build and real-device gameplay testing are still pending.


V126 WEATHER SYSTEM (25-12-2026):
- Added an on-screen weather switch cycling CLEAR, RAIN and FOG.
- Rain uses a lightweight screen-space particle layer; fog uses a subtle visibility overlay.
- Weather is a visual gameplay effect, not live meteorological data.
- APK build and real-device visual/performance testing remain outstanding.

V127 APK BUILD WORKFLOW
- Added GitHub Actions workflow: .github/workflows/android-apk.yml
- Upload this project folder to a GitHub repository.
- Open the repository Actions tab and run "Build Android APK" (Run workflow).
- After a successful run, open the workflow run and download the artifact named
  ITS-Indian-Offroad-Truck-Simulator-debug-APK.
- The artifact contains app-debug.apk, which can be installed on Android.
- This workflow has been added but has NOT been executed here. APK creation,
  Android build success, and real-device testing are not yet verified.


V127 APK BUILD WORKFLOW FIX
- GitHub Actions workflow now builds from the Android project folder.
- APK artifact path points to the nested app/build/outputs/apk/debug/app-debug.apk.
- To build: upload the extracted project contents to a GitHub repository (the Android project folder contents should be at repository root), open Actions, select “Build Android APK”, and run workflow.
- When successful, open the workflow run's Artifacts section and download ITS-Indian-Offroad-Truck-Simulator-debug-APK.
- This workflow has not been executed in this environment; APK output is not yet verified.

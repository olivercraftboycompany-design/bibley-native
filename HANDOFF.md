# Bibley native — handoff (2027-01-01, 19:10 CST)

Snapshot of `feature/bibley-native` at 7aa8158. **main is untouched (bcff9e6).** Nothing native has been released.
Plan: fully native Android with Kotlin + Compose, written Kotlin-Multiplatform-ready. Desktop (Windows/Mac/Linux via KMP) is being built separately by Instinct from this code.

## Merged into feature/bibley-native
| Feature | PRs | Latest merge |
|---|---|---|
| Skeleton / native shell | #63 | c186c64 |
| Reader (151 versions, compare, search, highlights) | #65 | efcd5f4 |
| Account (sign in, Cloud Sync, backup, Friends) | #66 | 668f302 |
| Settings + More (rounds 1–3: offline, AI engine, modes, widgets, data, themes, wallpaper, Time with God, Focus mode, What's new, verse wallpaper maker, own background photo) | #67 #82 #86 | 09326e1 |
| Notes + My Bible | #68 | 8731905 |
| Study tools / reference (dictionary, Strong's, family tree, Fathers/Summa, Lost Books, wisdom, maps, timelines, alphabet quiz) | #69 #75 #78 #80 #83 | f536bf1 |
| Plans, Today, memory verses (+ plan maker & quiz, reading progress, recaps & stories, image maker, old Memorize) | #70 #87 | adcf0d2 |
| Fellowship (rounds 1–3: actions, friends, discover, admin, WebRTC calls, avatars, native account settings, call notes) | #71 #77 #85 | 925f831 |
| AI chat (cloud, on-device Shepherd, calls, study, write helper, Bibley 3.0 offline assistant, insert into note) | #72 #79 #88 | 7aa8158 |
| Read-aloud (narration, drama, hymns, Bibley Voice/Kokoro arm64) | #73 #76 | a896330 |
| Study Notebook + Writings (locked notes, books, exports, dictation, live edit, multi-select, import, rich text) | #74 #81 #84 | 20791ca |

## Still on the web
- Bibley 3.0 full language-model chat ("Ask in the web chat") and the web model manager.
- Settings help tips (progress, Recap, wallpapers), classic reading sheet, full chat history view.
- Calendar and fasting.
- Reader red letters and study tiles.

## Known issues
- Nothing has run on a real phone. Calls only tested against fake WebRTC; Bibley Voice not heard on device.
- Flaky Robolectric screenshot tests ("performMeasureAndLayout called during measure layout", e.g. lexiconWord, fathers). Re-run.
- Two native verse image makers (plans `imagemaker`, settings `settings:verse-wallpaper`) share `bibley_imagemaker_v1`; merge into one. `art/Canvas2D.kt` duplicated in plans and settings.
- Notebook list preview shows raw table pipes.
- Notes/notebook share duplicated data/markdown code.

## Next steps
1. Build a debug APK and test on a real phone.
2. Optional: `abiFilters` in app/build.gradle.kts to shrink APK (WebRTC adds 6–12 MB per ABI).
3. Kotlin Multiplatform conversion: modules to commonMain; desktop implementations for each platform seam (TTS/audio, WebRTC, llama.cpp engine, storage, file pickers, photo picker, Do Not Disturb); dedupe Canvas2D/image makers and notes/notebook code into core.
4. Desktop packaging: exe/msi, dmg, AppImage/deb.
5. Merge to main only with Oliver's go-ahead (merging android/ publishes a signed release to all users).

## Rules
- Merge into feature/bibley-native only; never main without approval. Never force-push main.
- Never remove a Bibley feature; unported screens fall back to the web.
- Bibley names in UI; vendor credit only in Settings > About. Bibley-styled dialogs.
- Keep the web's storage keys; keep unknown JSON fields.

Docs: android/NATIVE.md, android/PARITY.md, android/feature/*/README.md.

**SWHub v2026.12.22**

- [Highlights](#highlights)
- [Study and Training](#study-and-training)
- [Profile and Progress](#profile-and-progress)
- [Play Page](#play-page)
- [Visuals &amp; Controls](#visuals--controls)
- [Troubleshooting and Notes](#troubleshooting-and-notes)

## Highlights

A quick tour and a place to start.

### Why SWHub?

One place to solve puzzles, review games, study offline and play Go with others.

### Where do I start?

Start with Puzzles, then explore the other tabs when you feel like it.

- Puzzles: practice, exams, collections, Topics, Favourites and SRS. Find full Statistics and Leaderboards here too.
- Tools: Local Board, KataGo, Game Focus, Joseki, Pattern Search, Pro Records and KataGo Contribution. Select + for Local Tsumego Collections and related websites. Import SGF puzzles there to practise offline. Collections stay on this device. Solving them does not affect training statistics. Use C[RIGHT] on the final move to mark a correct solution. Choose Import Folder to keep subfolders as nested sections. Use a collection’s menu to add SGFs or folders and to rename it. Correct solves are saved on this device and count toward each section’s completion ring. Use the Remove button beside a puzzle to remove it from the collection.
- Play: online servers, Career Mode, Variant Server, Tsumego Battles and Teaching Rooms.
- Me: your progress, public playing profiles, sharing and stats sync.
- Need a hand? [Get in touch](https://soumyak4.in/#socials-n-stuff)

## Study and Training

Review games, solve puzzles and study positions.

### BadukTube lectures

Open Lectures and download the catalogue once to search lecture titles offline.

- Filter by topic, tag, rank or channel. Collections follow their curated order. Use the download button to check for catalogue updates. Use the pattern icon between Clear and Download to open lecture-only board search. New searches start in Shape with the top-right 10×10 corner highlighted and empty points required. Select a different area or choose Full board. Choose Move sequence to match played moves inside the search area. Click a matching timestamp to watch. Pattern search works offline after downloading data that includes video positions. The first opening after starting SWHub or updating the data may show a short preparation step. After you close pattern search, SWHub keeps the index ready for up to 60 seconds. If memory runs low, it may need to rebuild the index sooner. Only indexed videos are searched. Unknown points, cropped boards and gaps can limit matches. On wide screens, editing controls and search options are in the left sidebar. On narrow screens, open Filters below the title search or above the pattern board. Drawing tools and Reset stay below the board. Tap Shape · Corner to change the mode, placement or matching options. The options control required empty points, rotations and reflections, colour swaps and uncertain points. Hover over controls for help. Use the wheel over the lecture board to step backward or forward. Hold Shift for ten positions or Ctrl for the start or end. Navigation buttons also restore captures, the player to move and the drawn sequence. Scroll over the matches to browse videos. Timestamps are shown in time order. Move sequence also searches corrected variations when they are included in the downloaded data.
- Select a lecture to open its yout-ube.com video page inside SWHub. Playback needs internet. The YouTube button opens the original video. If embedded playback is unavailable, including videos with embedding restrictions, SWHub shows a message with Open on YouTube. If the page cannot load, the error view offers Open in browser. Use the player’s fullscreen control to fill the display without the toolbar. Press Escape or Back to return to the dialog. Closing the dialog with Close or by clicking outside stops playback and releases the player. On the Linux AppImage, install WebKitGTK 4.1 and GStreamer playback plugins for in-app video. Restart SWHub after installing them. If WebKitGTK is unavailable, a lecture opens on YouTube in your default browser at the selected time. On Linux, the player also offers Open in browser if playback fails to start or stalls for 30 seconds.
- Requires Android 7+, macOS 11+ or Windows 10 1809+ with the Edge WebView2 Runtime.

### Breakthrough and Subjects

Open Puzzles &gt; Star. Missing a mode? Install the offered puzzle-data update and restart.

- Breakthrough alternates Best move and Who is ahead: 60 seconds per puzzle, three failures per run. The leaderboard tracks your highest level. Me counts unique solves across regular puzzles, Breakthrough and Subjects. Older Breakthrough runs saved only your level. When an estimate is available, you get 20 more seconds to guess the lead after choosing the winning side. The win probability and estimated score appear after that step. Only the winning-side answer counts toward the run.
- Subjects: finish every puzzle in a rank to unlock the next. Attempts and unlocks save locally and can sync. There is no leaderboard.
- In Puzzles &gt; Statistics &gt; Charts, select Subject from Type for saved results and recent pass rates. On By type, switch to Subjects for category success rates. A radar chart appears with at least three categories and enough space, otherwise progress bars show counts and percentages. Subjects is not included in Recent.
- Subjects needs regular KataGo and HumanSL. Use the practice-page cog to set them up. Opponents use a HumanSL profile three ranks below the displayed upper rank. On Android, test and enable Local KataGo in Settings to practise offline.
- You get three 60-second byo-yomi periods. Pass with at least 90% estimated human win rate after 40 more moves counting both players, or after both pass in Endgame. Results show win rate and estimated score, even after a timeout.

### KataGo analysis and setup

Open Tools &gt; KataGo to review games with suggestions, score, win rate and ownership.

- Desktop: use Auto Setup, your own local engine or a remote WebSocket server. Android supports downloaded local engines and remote engines. Setup compares compatible CPU and OpenCL GPU downloads. On compatible Snapdragon devices, setup also tests the experimental Qualcomm NPU engine for the model you choose. Smallest is the default for speed. Choose a larger analysis model for stronger analysis. For an existing installation, use Repair or update downloads to get the current model. Android local KataGo is experimental. Run the top Open control panel block, then use its buttons and fields without editing code. All code blocks are collapsed by default. Deploy Modal servers from their setup notebooks in Colab with a CPU runtime. Select your Modal workspace before deploying. You can close Colab afterward. Modal requires a valid payment method for GPU use, even with free credits. During setup, the panel shows the current step, elapsed time and three recent log lines. Full logs remain below. Remote WebSocket connections wait up to 90 seconds. Modal analysis servers get a separate wait of up to five minutes to start. If connecting fails, check the server logs and the copied WebSocket address. SWHub wakes Modal analysis servers automatically when connecting.
- Desktop Auto Setup checks the engine and models, tries compatible GPUs, then falls back to CPU. Cancel stops setup. Failed setup keeps your old settings. For certificate errors, check your system date, time and trusted certificates. You can set SSL\_CERT\_FILE to a trusted PEM certificate bundle before restarting SWHub. Tap the running engine indicator to see the version and loaded models for a desktop or remote engine.
- On Mac, install KataGo as instructed in the installation dialog, then choose Detect and tune. Keep the engine outside SWHub.app. SWHub saves writable configuration copies in its application support folder. On other desktops, Auto Setup finds a compatible engine. TensorRT needs manual setup.
- Use Benchmark to retest your current desktop engine. On Android, open Settings &gt; Local KataGo, create or open a profile, then choose an analysis model and download and test it. Turn on Use this profile after the test to use local KataGo. You can switch between tested profiles. Turn the active profile off to return to remote engines. Delete a profile to remove all of its engines, models, and test data. Deleting the active profile turns off local KataGo. Use Repair or update downloads to fix damaged files or check for new engine downloads. Setup keeps the screen awake. Locking the phone or leaving SWHub cancels the test. Android Local manages visits, threads, batching and search time automatically. The ordinary board uses up to 48 fast visits and 96 maximum visits. The test results show the board search and HumanSL speeds for the selected profiles. Quick retest rechecks saved engine profiles. On an objective-only board, local KataGo can load just the analysis model and use the faster profile for short searches. Enable Continue Game Focus in the background to keep a local review running when you switch apps or lock the screen. Setup tests three positions from the opening, middle game, and endgame of a 19×19 game. Phones with 4 GiB or less use one search thread. When available, it also compares an MNN HumanSL profile. Faster local searches caps ordinary searches at half the active engine’s measured peak visits per second. A peak of 120 visits per second gives a cap of 60 visits per search. Lower limits still apply. Large uses up to 8 visits for ordinary board searches. Select a downloaded model and choose Delete model download to remove its files and test data. Deleting the active model turns off Local KataGo. Smallest CPU board analysis can start with 768 MiB available. HumanSL needs at least 1 GiB and a successful test. If local HumanSL is unavailable, switch the engine to Remote to use ranked features. Test results show average visits per second and time per 19×19 position with and without ownership.
- Load a record by file picker, drag-and-drop or clipboard. Save or copy SGF with notes and optional analysis. Load/save folders are remembered. Opening several SGFs from your file manager shows a chooser. When an SGF contains several games, Save asks for a new file for the game you opened. SGFs with recognized saved analysis open without starting the engine. Analysis shows the saved data from KaTrain, Lizzie, LizGoban, AI Sensei, Sabaki and supported OGS AI Review exports. Review comments stay in Details and variations stay in the game tree.
- New Game lets you choose size, rules, handicap, komi, players and timers. Teaching Mode can warn about point losses or undo them automatically. Use the A/P button and choose Black or White to play KataGo from the current position. The recorded continuations stay in the move tree.
- Use deep analysis, Analyze all moves, Find alternatives or an area of interest for a closer look. Green suggestions are strong moves. Red marks possible blunders. Desktop and remote engines default to 500 Max visits and 200 Fast visits. Max time defaults to 8 seconds, Wide root noise to 0.04, and Request ownership is enabled by default. Saved custom values take precedence. Visits are per-position search budgets, not a minimum visits-per-second speed. In Analysis Options (⋮), choose Focus move and select an empty legal point to give it extra search. Focus clears when you leave the position.
- Analysis explains the next recorded move, or the current move at the end of a line. Empty and setup-only positions show recommendations. Details shows game metadata and SGF comments. Mistake buttons and report rows jump to just before the mistake. Turn on Offer mistake practice on SGF load in Analysis Options (⋮) to choose a side when opening a file. The drill opens when analysis is ready. Choose Skip to just review the game. With Rank Guide on, guesses are compared with moves in its rank band. KataGo searches legal guesses that have no usable score. In regular analysis, Top and Ranks also mark the next recorded move when its evaluation or rank data is available.
- Drag an inner sidebar edge to resize both sidebars. When the left sidebar is visible, use General Settings to choose its comparison boards. Set them to None to show the game tree. Preview main board variation toggles the main preview. In a sidebar, drag the divider below the KataGo graph to change its height. The height is remembered. In narrow windows, use the button at the top right of the graph to switch between the line graph and horizontal bars for Black’s win rate and score lead. KataGo restores the last view you chose. The K button opens Display options. The rightmost three-dot button opens the Analysis Options dialog. Analysis, Details and Notes are below the board. With Rank guide on, both players’ moves in Suggested previews follow the selected rank range. Full-game analysis covers positions in the record. KataGo checks any extra positions as it builds the suggested line. Analysis shows the line when it’s ready.
- Ordinary analysis works without HumanSL. For rank tools, enable the Human-like Model and restart or reconnect if the status message asks you to. On Android, set up board analysis in Settings &gt; Local KataGo first. Then choose Download and test HumanSL if you want to use rank-based features locally.

### KataGo Contribution

Open Tools &gt; KataGo Contribution to help train KataGo and watch its games. Turn on Stone animation in Settings &gt; Appearance to animate stone placement.

- Use local KataGo on a supported desktop or connect to a secure contributor endpoint. Android uses a remote endpoint. Colab and Modal guides help you host one. Run the top Open control panel block, then use its buttons and fields without editing code. All code blocks are collapsed by default. Deploy Modal servers from their setup notebooks in Colab with a CPU runtime. Select your Modal workspace before deploying. You can close Colab afterward. Modal requires a valid payment method for GPU use, even with free credits. During setup, the panel shows the current step, elapsed time and three recent log lines. Full logs remain below. SWHub wakes Modal contribution servers automatically before connecting.
- Closing SWHub on desktop stops local contribution. Finish &amp; stop shuts down after current work finishes. Buffered games is the number kept in the viewer, not your total uploads. The Displayed game dropdown shows the board size beside each game number, including for rectangular boards. Open viewer settings from the top-right settings button. Drag either inner sidebar edge to resize that sidebar. Drag the gap below the graph to change its height. These sizes are remembered. Enable Show evaluation bars for win-rate and score-lead bars on opposite edges of the board. Both numbers use Black’s perspective: win rate is Black’s winning probability, a positive score favours Black and a negative score favours White. Hover a bar for the evaluated move number. This choice is remembered and can be changed while contributing. In wide layouts, + or − appears above the score number, and % above the win-rate number.
- Colab contribution stops after four hours, including paused time. After four hours, Modal finishes and uploads active games before stopping. Provider disconnects can end either session sooner. Colab contribution requires an eligible paid runtime with a positive compute-unit balance.
- Colab analysis and contribution notebooks can reuse models and releases from Google Drive. Temporary downloads and credentials stay out of that cache.

### Rank guide and Performance Report

Rank guide filters suggestions. Performance Report estimates how the moves in a game fit HumanSL ranks.

- Choose a guide from 20k to 9d for suggestions and unranked practice. Changing it keeps existing analysis. The move likelihood peak and board rank labels compare the full range. In Teaching settings, Follow selected rank shows the active point-loss cutoffs. Select Manual to use your saved values.
- Suggestion style can favour simple, local, territorial and other moves. It changes suggestions, not the opponent. Simple and Settle Stones need ownership analysis. Styles are unavailable in live Career and offline saved reviews.
- Performance Report compares both players, point losses and mistakes across the whole game and each phase. It uses SGF names and declared ranks when available.
- The radar shows Opening, Middle game, Judgment, Consistency and Endgame. Consistency is a percentage. The other axes show estimated ranks. Select a category for details, rank stability and moves to review. Hollow markers indicate limited rank evidence. Missing categories stay blank.
- Style describes choices in this game as Territorial, Influential or Balanced. The marker shows the balance. A dash means insufficient evidence. This describes choices, not adaptability, and does not change suggestions or the opponent.
- Consistency is the percentage of adequately analyzed non-pass moves below the Mistake point-loss threshold in KataGo settings. It needs ten scored moves and does not require HumanSL. Higher percentages mean fewer mistakes. This is a descriptive statistic, not a kyu/dan rank.
- Select Consistency for scored-move coverage and average point loss. Details shows consistent moves, mistakes and blunders using your KataGo Mistake and Blunder thresholds. Blunders are included in the mistake count. Changing these settings updates the percentage and counts from saved losses without reanalysis. Missing or shallow analysis is excluded. Game Focus combines your scored moves across saved analyzed games.
- Fits need at least ten informative moves and every 20k–9d profile. Nearly indistinguishable probabilities and evidence below numerical precision do not enter the fit. Rare moves above that limit can contribute when they distinguish ranks. Stability checks grouped resampling, removal of individual decisions and alternative ranks. Broad ranges or fewer than three blocks remain ambiguous. This measures model sensitivity, not calibrated rank accuracy or a server rating. Full estimation fetches missing comparisons.
- The likelihood charts below the whole-game estimate describe the displayed move. Move likelihood peak shows which rank profile would choose it most often. Even at that rank, the move can be rare. A score comparison uses the scores of typical moves at the stated rank.
- New Game Focus reviews save evidence for offline reports. Older reviews may need reanalysis for newer charts. Only ranked Career games change Career progress.

### Game Focus

Import finished games, review your mistakes and turn them into full-board drills.

- Import local SGFs or supported server archives. KGS and Pandanet need credentials saved through Me or Play. Archives may cover less history than requested. Stored games are skipped. Game Focus imports only 19×19 games. Enter the Tygem nickname and save your Tygem login in Play.
- Automatic analysis scans every position at 100 visits, then deepens likely mistakes and the counting position up to 1,000 visits. Max time and ownership follow Engine settings. Shallow results can miss mistakes. Set regular KataGo, HumanSL and a recorded or selected rank in Imports / Games. HumanSL comparisons use one visit. Reanalyze to update saved reviews. Analysis shows progress separately for scanning, deepening, HumanSL checks and practice continuations. Pause and retry keep completed positions. Local Android analysis can take a long time.
- In Imports / Games, the Problem threshold can follow the game’s analysis rank, use the 1.5-point default, or use a manual value. Changes apply when you analyze or reanalyze a game.
- Dashboard combines your side from every saved analyzed game in the selected profile, independently of game-list filters. The radar center shows only the overall rank estimate. Select an axis for evidence, point loss and Consistency statistics. Stability resamples whole games. Individual game ranges show variation where each game has ten informative decisions. Charts work offline and refresh when saved analysis changes.
- New analysis compares every non-pass move on your side across the full 20k–9d range. Reanalyze older games to replace the former phase sampling. Rare moves can contribute when their probabilities meaningfully differ by rank. Missing, nearly identical or negligible evidence remains unavailable. Broad or boundary matches show No clear style match. This compares move choices, not measured playing strength.
- The style label combines strategic choices across analyzed games as Territorial, Influential or Balanced. The marker shows their balance. At least six choices with enough combined evidence are required. A dash means insufficient evidence. This describes choices rather than adaptability and is independent of rank fits.
- Weaknesses groups mistakes by phase, region and severity, with accuracy for Last 10 games or All time.
- Saved reviews open offline without starting KataGo. Reports, suggestions and stronger-rank overlays use stored evidence. Fresh engine queries are unavailable. On wide screens, choose Mistakes in Menu &gt; General Settings &gt; Upper-left panel and select a move to jump to its position. On compact screens, the graph is above the board and the review details are below it. In Drills, Guess uses saved analysis to grade moves on your side. The recorded move and suggestions appear after you answer. The quiz uses the rank saved with the game and only evaluates candidates available offline.
- Move drills have accepted moves, continuation lines, optional hint areas and their own review schedule, capped at two weeks. Answers fit one to four ranks above your target, capped at 9d, and need searched scores improving on your recorded move by more than half a point. Positions without a suitable answer are skipped. Reanalysis adds missed-chance drills, saved improvement feedback and rank-based continuations of the primary answer. Counting drills use saved score estimates, accept errors within 2.5 points and share the drill schedule. Unknown answer evaluations remain unknown. All drill review stays offline. Endgame mistake drills with enough searched alternatives offer Compare endgame moves. Choose which to play first, optionally estimate the score gap, and review the saved replies.
- Open a drill and use the download icon to save it as an SGF. In Drills, Export drills as ZIP saves one SGF per selected drill, without duplicates. All active drills groups counting and missed chances in their own folders and move mistakes by phase and board region.
- Successful reanalysis refreshes that game’s drills, preserves matching drill history and retires positions that no longer qualify. Pausing or failing keeps the previous review and drills. Deleting a game removes its analysis, drills, drill history and contribution to the Dashboard comparison. It can then be imported again.
- On every supported platform, open Settings &gt; Backup and restore. Game Focus includes every profile, the selected profile, imported games, analysis, drills and review history. Close Game Focus before restoring its library. You can include other sections in the same file.

### Import a board photo

Use Local Board &gt; Scan board &gt; Scan position or KataGo &gt; Image to SGF.

- Choose an image and set the board size. The app looks for the four outer grid corners on a full-board photo. Drag the handles if they need adjustment. For a partial board, set its rows, columns and destination corner on a 9x9, 13x13 or 19x19 board.
- Adjust sensitivity, fix any stones, choose who plays next and check the preview before replacing the board. Orange dots mark unclear intersections.
- Detection runs on your device. For a numbered diagram, choose Kifu to SGF under Scan board. The app reads move numbers automatically when it can align the grid. Review the numbers before saving. Orange marks identify unread or duplicate numbers. Choose Next unclear number to review the marked intersection with a close-up of the photo.
- In Tools, use Video to SGF to record a live board or open a video. When clear frames show two consecutive placements of the same color, the app records the other player’s pass between them. Use Record pass for a pass with no following placement. For a shared browser tab, draw a rectangle around the board on the sharing page and choose Share selected area. The app finds the grid automatically, including after seeking in a video. Drag the handles for manual alignment, or choose Use automatic detection to let the app find the grid again. Review the starting position before recording moves. During alignment and recording, the live camera shows a grid over the detected board. On Android, the live view follows screen rotation and shows the front camera without mirroring. The saved moves use the starting board orientation as tracking follows the corners. Press and hold the recorded board to see the top-down camera view with room around its edges. If the grid is lost, holding shows the last detected board. The starting position review uses a still frame. Orange rings on the camera feed mark uncertain intersections. Camera vs KataGo lets you choose your color, rank and playing style and use your local or cloud engine. Both tools keep the Android screen awake while open. Before starting Camera vs KataGo, use Spoken coordinates to choose a letter and number (D16) or two numbers (4, 16). Both start at the bottom-left intersection (A1 or 1, 1) and read the column first. The app repeats the coordinate in English every five seconds until it sees the stone. Camera vs KataGo marks the requested move with a ring in KataGo’s stone color. If your reply is already visible, the app can confirm the two moves in order. During capture, tap Undo to go back to just before your last turn, including any KataGo reply you placed. Match your physical board to the position shown. Choose Keep move to cancel the undo. Adjust Voice in Sound settings to change its volume. A confirmed takeback in Video to SGF keeps the earlier continuation as a variation. A visible last-move ring can identify who plays next. You can change the turn before starting. During recording, tap the graph icon to show the KataGo score bar and move history. Positive values on the bar favour Black. For a video file, the app checks nearby frames before pausing for an unclear move order. If moves were missed, choose Add missing moves, tap the board in the order played, then resume capture. A steady view can correct the last recorded move and add the reply when both are clearly visible and the board matches the corrected sequence. While paused, select any recorded move and choose Correct move. If the final video frame contains an unconfirmed move, check it and use Add missing moves before saving. Use Broadcast to OGS with a demo board you control. Corrections made during the broadcast delay replace queued moves. Opening a move correction holds unsent moves until you finish or cancel. In Camera vs KataGo, check Reactions to hear Jeff react to costly moves. If Follow selected rank is on in KataGo’s Teaching settings, the thresholds follow the opponent rank. Teaching Game shows feedback on screen. Teaching Game with auto-undo can ask you to retry. In auto-undo mode, a recording says “Undo” every five seconds until you restore the previous position or choose Keep move. Higher sensitivity makes it easier to recognize stones with low contrast. Adjust it while reviewing the starting position, before editing stones.  Use Pass and Resign on the Camera vs KataGo game screen. After the game, choose Open in KataGo to see the saved evaluations. KataGo starts only when the played line has gaps, fills those positions and stops. On Android, pause recording to switch between available cameras. Zoom out for a wider view when the camera supports it. Check the grid before resuming. When the board returns to view, Video to SGF can recover up to two legal moves. Use Add missing moves for longer sequences. While capture is paused, choose Result. The result is saved in the checkpoint and in the exported SGF. On Flatpak, choose Open camera and allow access in the desktop prompt.

### Joseki

Download the Joseki dictionary from Tools &gt; Joseki, then browse offline.

- Explore corner joseki, fuseki and full-board lines on a 19×19 board. Colours show move assessments where available. Available lines and categories depend on the installed dictionary.
- Use the move controls or mouse wheel. Pass is available only for a documented pass/tenuki continuation. Move sounds follow Settings &gt; Sound.
- Filter sources and tags, read position notes and follow related positions or source/video links. Source filters list books, videos and other resources. Player-only credits remain in position details. Unbundled OGS links open in your browser. Coordinates in notes use matching board labels, reusing move numbers or adding letters.
- Use Check for data updates in the toolbar to refresh the dictionary. Partial dictionaries mark entries whose notes or continuations are still missing. If Joseki asks for a download after an update, download the current dictionary.

### Pattern Search

Build a local SGF library and look up shapes offline.

- Create or import a database, then place stones to search. Selected Area matches the exact shape, including rotations and reflections. Choose alternating or manual black/white placement.
- Import SGFs or folders. Only valid 19x19 games are supported. Duplicates and malformed, illegal or out-of-board games are skipped. Completed import batches are kept if interrupted. Use Manage Databases &gt; Merge databases to combine libraries into a new database. Sources stay unchanged. Duplicate games keep the first database’s values, fill missing fields and combine tags. Snapshots stay in the source libraries. Cancelling discards the new database. If a stored game cannot be fully indexed, the error identifies its source and game ID. Choose Retry and skip invalid games, or enable Skip games that cannot be fully indexed before starting. The completion message reports skipped games. This never removes games from the sources. Missing first moves are restored only in the new database when the original SGF files are available and reproduce the source search data. Choose Annotated when creating a database to keep original files and show comments below the date filters during exploration. Export original SGF saves the whole source file, including any other games in the same collection.
- Use an exported .db bundle to move or back up a database. A raw .ps file is incomplete without its companion files. Export before bulk deletes, cleanup or large rebuilds. Exports include every game and the required search indexes, regardless of current filters. They do not carry your active search to another device. Invalid or failed imports keep your existing database. Open an interrupted database once before exporting it so recovery can finish. Damaged companion indexes are rejected during import. If an old database or search snapshot is incompatible, keep the originals and import the SGF files into a new database.
- Pattern Management lets you edit names/ranks and preview changes. Rebuild Search Index uses stored SGFs. Reimport games if that source data is missing or damaged. Board size is read-only. Max moves counts moves and passes on the main line, ignoring comments and other variations. A reversed rank range or a range with no available ranks matches no games. Use Create database from selection in Manage Games to copy checked games, or all filtered games when none are checked. This includes matching games beyond the loaded page. You can explicitly skip games that cannot be fully indexed. The completion message reports any skipped games. Rank Normalise keeps recorded ranks. It fills blank or ? ranks on dated games only when the closest earlier and later rank records agree. Review the preview. Automatic name/rank cleanup and the ? action preserve verified repairs. Manual edits remain available. The missing-rank filters include games whose rank is marked with ?.
- Results reopen the matching branch, orientation and colours, including setup stones and passes. An outline marks the matched area. While exploring a game, a circle shows the next stone’s color and position. In Regular databases, the match count follows the current position. The game list loads in batches as you scroll. Board continuations, counts and win rates always use all matching games. Searching is shown while results refresh. Selected-area continuation labels follow the current player to move. To try a different move, play it on the board, then use Return to mainline to resume the recorded game.
- Explore position stats, date charts and player profiles, or try Guess the Next Move. Estimate gives an approximate lead using the record’s rules and komi. Open KataGo for engine analysis. Enable Show lecture matches in Pattern Search’s three-dot menu to see lectures for the displayed board and selected area. Turn it off to hide them. Your choice is remembered. The pattern icon opens the dedicated lecture search with that pattern. Lecture results are independent of game-player and date filters. Drag either sidebar edge to resize it. The resize areas are invisible and show a resize cursor on hover. Double-click an edge to reset its width. Both widths are remembered and adjust to keep space for the board in narrower windows.
- Save pattern snapshots to revisit later. Search History is local and expires after seven days. Snapshots restore the search area and saved filters. Deleted games no longer contribute continuation moves. Snapshot statistics follow current game metadata. Damaged snapshots leave the current search intact.

### Local Board

A free board for trying ideas, editing positions and saving SGFs.

- Build variations in the game tree and step through them with the controls or mouse wheel. SGF imports keep setup stones and who plays next. Comments and markers are saved as you edit. SGF imports and exports retain each node’s annotations and notes. Open SGF Tools to see saved analysis and move comments. Open Guess the Next Move in SGF Tools to practice offline. Saved AI candidates give move-quality feedback. In a plain SGF, matching the recorded move earns one point. Use Previous and Next to revisit guesses. Open the performance report to retry positions, then go back or choose Resume to continue the session.
- Use Edit history to undo or redo moves, comments, markers, drawings and branch edits. Move navigation remains separate. Right-click or long-press a tree node to copy its branch or paste a copied branch there. Imported SGF metadata is retained when saving.
- Choose New game in the board menu to select 9×9, 13×13 or 19×19, set a handicap and enter any game details you want to save. Add markers, liberty labels, status marks or pen drawings. Save SGF through the desktop file dialog or mobile share sheet. Game info edits player names, ranks, rules, komi and result. Changes are saved with the study and used by Save SGF and Open in KataGo.
- Estimate runs locally without KataGo. Click a stone to toggle its whole group dead/alive, or an empty point to cycle Black, White and neutral ownership. Manual ownership survives dead-group changes.
- Drag the estimate window to move it. Its position is remembered. It keeps the position you opened it on, so close and reopen it to estimate a different one.

### Pro Records

Browse professional Go games from public archives.

- ALL is selected on first use. The app remembers the source, List or Grid view, and Show results setting. Choose ALL to browse and search across the available archives. Choose a source and search by tournament or player name using that archive’s spelling. Games load by recorded date, starting with the newest day. Grid shows each opening, and on wide screens you can hover over a list row to preview it. Results start hidden. Turn on Show results in the browser or reveal the result during review. At least one player must be identified as professional. Open a game to replay it, download its SGF or analyze it in KataGo. Choose Live games · FoxWQ to watch professional games inside FoxWQ. Sign in if prompted. On a Fox record with a live room link, Watch live opens that room directly. Recognized outcomes use the app language. In English and the other app languages except Chinese, known player names use their published Roman spelling. Hover or long-press a romanized name to see the archive spelling. Professional ranks appear as a number followed by P, for example 9P. Use Date range to look for games by their recorded dates. The app loads matching games automatically. Choose Stop to pause the search or Load more to continue. Use the calendar arrows to change months.
- On compact layouts, open the three-dot menu on the game board and choose Autoplay. It shows one recorded move per second. If you are at the latest move, playback starts from the beginning.

### Teaching Rooms

A shared board with chat, teacher voice and one student speaker.

- Open Play &gt; Teaching Rooms and enter the access password once per device. Create or join a room. Rooms may have their own passwords too.
- The teacher controls SGF tools, voice, the student speaker, estimation, colours and room membership. SGF comments, markers and the player to move are preserved. Territory corrections are shared.
- Teachers can use Edit history to undo or redo their board edits and use the tree menu to copy or paste branches. Student moves start a new edit history. Imported SGF metadata is shared and retained when saving.
- Assigned students play their colour on turn. Observers can watch, listen and chat.
- Rooms close after the teacher has been absent for five minutes, including when the teacher never joins. Keep SWHub up to date on every participant’s device for compatible board sharing and voice.

### SRS Review and Ghost Mode

SRS brings back missed puzzles. Ghost Mode trains you to picture hidden stones.

- Missed puzzles enter SRS automatically, except Custom Exam &gt; From SRS. Time Frenzy uses your mistake-tracking setting.
- Press Play in SRS Review for untimed due reviews. Tapping a preview starts ordinary practice instead.
- Correct answers increase the interval based on speed, up to 30 days. A wrong answer resets the streak and returns after one minute. Five correct reviews in a row graduate the puzzle.
- Stop whenever you need to. Answered puzzles keep their stats. Unanswered ones stay due. Leaving before any answer saves no history. Partial sessions show Stopped. Completed sessions show Reviewed with no overall pass/fail grade. Older SRS history also shows Reviewed without changing its counts.
- Saving or removing a favourite leaves SRS alone. Graduating from SRS keeps the favourite.
- Sync keeps newer local reviews when the cloud schedule is unchanged. If both devices changed a schedule, the earlier review wins.
- Ghost Mode hides stones after a delay you choose in Settings.

### Puzzle controls and timers

On wide screens, drag the sidebar divider to resize it. The width is remembered.

- Exams show how many more mistakes a passing result allows. Time Frenzy starts with three lives. SRS and practice have no mistake limit.
- Leaving an exam before any answer saves no history and does not count as a failed exam. Partial sessions show Stopped with only answered puzzles counted. Completed exams use their normal pass/fail rule, even if you leave after the final answer. A timeout counts as a wrong answer.
- Previous stops at the first exam question. Reviewing or retrying an answered puzzle keeps its original result and statistics. Reset also works for Status and Breakthrough’s Who is ahead.
- Ranked Mode saves rank changes as soon as you answer. Leaving or reviewing earlier puzzles keeps those changes.
- Timed puzzles speak the last nine seconds using your voice settings. Count-up timers stay silent.
- After an attempt or while reviewing, supported shape/technique tags link to Sensei’s Library. Links stay hidden while answering, retrying or finding another solution.

### Custom exams

Pick your puzzle source, filters and count, up to 10,000 puzzles.

- From SRS includes matching registered puzzles, even future reviews. It records exam stats when enabled but leaves SRS schedules and streaks alone.
- From Favourites uses your saved puzzles. SRS and favourite pools are fixed when the exam starts, with each selected puzzle used once.
- Unique puzzles only excludes anything you have ever solved correctly, even if you later got it wrong. Each remaining puzzle appears at most once.
- If the pool is smaller than your request, the exam is shorter. Widen your filters for more puzzles. Presets keep your options. Redo reuses the original pool.

### Favourites

Save puzzles you want to come back to.

- Choose Save to favourites in a puzzle’s menu. Use the same menu to remove it.
- Open Puzzles &gt; Favourites. Sort by Recent or Rank, tap to solve, or remove puzzles from their menus.
- Favourites save locally and sync with training stats. Solving a puzzle does not remove it. Custom Exam can use them as a source.

### Collections and Topics

Collections are puzzle sets. Topics lets you practise a type or technique.

- Preview a collection, then start or continue a run. Best results compare accuracy first, then time. Leaving after the final answer saves the completed result. Continue also recovers a previously saved fully answered run.
- Collection and section rows show average rank and the share of distinct puzzles solved correctly. Solves from other modes count too. This is separate from a run’s score.
- In Topics, choose a tag or subtag and a rank range. Status puzzles are included.

### Find a puzzle by pattern

Open Find Puzzle from Puzzles and choose pattern search.

- Place at least three black or white stones to enable Find.
- Choose black or white, then click or drag to place stones or replace their colour. Empty erases stones by clicking or dragging.
- Choose puzzle types and ranks to narrow the results. Required stones must fit inside the matching board. On wide screens, controls and Find are in the left sidebar beside the board. On narrow screens, controls sit below the board and Find stays at the bottom.

## Profile and Progress

Your ranks, stats, streaks and results.

### Me page

Your progress at a glance.

- Tap your avatar to change it. Your name and best solved-rank badge sit beside it.
- Check unique solves, Today/Week/Month/All-Time activity and Personal Bests.
- Share your stats as an image, including playing-profile charts, or use Sync Stats with your username and key.

### Playing profiles

Find your public server charts below the heatmap on Me.

- Edit profile identities to add server usernames or an EGD PIN. Profile logins are stored separately from Play, so enter credentials here when needed. EGD only needs a PIN. Fox and OGS only need a username. Tygem uses the player’s nickname and a separate sign-in username and password.
- Filter sources to compare rank history and wins/losses over the past year. Coverage varies: KGS game results cover only the latest six months. Check each source’s coverage notes.
- Graphs stay cached across tab switches and app restarts for up to seven days. After six hours, reopening Me refreshes public sources silently in the background. Existing charts stay visible until new data arrives, including while a changed account loads. Each server updates independently. A loading indicator appears only when no previous chart exists. Refresh fetches new data without KataGo.
- KGS signs in only through Refresh or Save and refresh, never just by opening Me. Use a separate KGS account if another client is connected: signing in to the same ordinary account can disconnect that client.
- Server charts are separate from training stats and Game Focus’s HumanSL style comparison.

### Leaderboards and sync

Compete in Time Frenzy, Ranked Mode, Grading Exam, Endgame Exam and Breakthrough.

- Choose the last 1, 7, 30 or 365 days, or all time. Attempts use their original dates.
- Breakthrough ranks your highest level. Ranked Mode uses highest solved difficulty. Exams use highest passed level, then correct answers. Equal rank-and-score results share a place.
- Time Frenzy picks one best run by correct answers, then difficulty. Its rank and count come from that run.
- Results refresh when you open or return, change filters, refresh manually or receive an update while the page is active.
- Set a unique name and keep your password/sync key. Use the same pair on every device, with compatible app and puzzle-data versions. A lost key cannot be recovered.
- Attempts save locally first. Sync runs after supported training modes, at launch or through Me &gt; Sync Stats. Outages and quota limits do not stop local saving.
- Sync covers supported training stats and leaderboard identity. See Data and backup for what to save separately.
- Cloud backups expire after 365 days without a successful sync. Your username, sync key and leaderboard history remain. Local stats stay on your device and can be uploaded again. If you lose the device after expiry, the cloud backup cannot be restored. Older app versions must be updated before syncing an account whose backup has expired.

### Activity heatmap

See your practice days and streaks on Me.

- For more detail, open Puzzles &gt; Statistics: Recent, Charts, By Rank, By Type and SRS.

## Play Page

Online games, Career Mode and puzzle battles.

### OGS, KGS and Pandanet (IGS)

Sign in from Play with your server account. OGS supports browser sign-in and username/password. SWHub reconnects with your saved sign-in when you open the server. Use Logout to pause automatic sign-in until you sign in again.

- Each server controls its rules, clocks and available actions. Resume ongoing games where supported. On small screens, navigation and game tools move into drawers. Long OGS About, Ratings, Activity and Honors sections start collapsed. Tap a heading to expand it. Game history shows 20 entries per page. Active games starts collapsed and lists every game when expanded. Ongoing includes every game, with your turns highlighted and listed first. OGS correspondence games show the time on your own clock, including while you wait for your opponent. When you view a pass in an OGS correspondence game, Passed appears by the player’s name, including when you reopen the game.
- On Android, enable Correspondence turn notifications on the OGS sign-in screen or in Ongoing, then approve access in your browser. Android checks for turns periodically, roughly every 15 minutes, and may delay checks to save battery. Tapping an alert opens the game in your browser. If authorization expires, turn the alerts on again.
- OGS and Pandanet profiles include rank-history graphs, including Pandanet profiles opened from games. Hover or tap for rank and date. Retry if loading fails. Graphs stay visible while refreshing and when you scroll back to them.
- KGS summaries hide email. Pandanet summaries hide email and birth dates. KGS account email editing is still available.
- Drag the right sidebar edge or below Players to resize wide game rooms. Both sizes are remembered. OGS Watch board cards show each player’s remaining time beside their name. A dash means the time is unavailable or the game is untimed. In byo-yomi, the number in parentheses shows the periods left. SD marks the final period. Games with no time limit hide the clock in the game room.
- Records offer Review in SWHub, Open in KataGo and Download SGF. KGS can fetch records from the server if a public link fails. In a finished OGS game or record, open OGS AI Review to see the current position’s score lead. Tap the graph to jump to a move. On wide screens, the graph opens in the right sidebar. Select Players to bring the player summary back. Once loaded, the graph stays ready while the game is open. When you step through an OGS record, saved move comments appear with the board.
- Return to the live position before playing and wait for pending moves to be confirmed. Review and analysis follow the server’s restrictions. OGS undo is available after you have played a move and is unavailable in Rengo. SWHub remembers your last submitted settings for OGS custom games, direct challenges and bot games on this device. OGS offers Cancel game during eligible opening moves. Once that window closes, use Resign.
- KGS Community includes Mailbox for reading, replying to and deleting offline messages. Write to an exact username. If the recipient is online, your text opens as an unsent direct-chat draft. Temporary connection failures retry with increasing delays. Resuming the app checks the existing session. If another client signs in or the session expires, sign in again. Pending moves and messages are never resent automatically.
- Open Kibitz in Play → OGS to watch games, demos and reviews together. Use Game chat or Review chat for the watched board. Use Kibitz chat to talk to other viewers. Choose New variation on the board, play out your idea, then choose Share variation. Use Create room to host a board by its OGS ID or link. On wide screens, the game sidebar has Players above chat and board controls below it. Drag the divider to resize it. Open Users in chat to see avatars and open OGS profiles.
- On desktop, sign in from Play → OGS, then click Simuls in the top bar to open the full-page grid for two to six games. Use Choose games to add ongoing games. Use Challenge to invite an OGS player. You can keep playing while you wait, and an accepted game opens in the grid. Each board shows the opponent’s name, your clock in timed games and whose turn it is. Removing a board from Simuls leaves the game active on OGS. Simuls hides board coordinates and plays silently.
- On compact layouts, open the three-dot menu on the game board and choose Autoplay. It shows one recorded move per second. If you are at the latest move, playback starts from the beginning.

### OGS shared reviews

Open a review link or create a review from an OGS game. The Game reviews list also includes reviews for that game shared in the main chat when your OGS account can open them.

- Follow the presenter or explore branches yourself, with comments, setup stones, marks, territory and pen drawings. On wide screens, Pass is with the tools on the right.
- The controller’s moves and edits are shared automatically. The owner or current controller can pass control to someone in the room. Viewers can explore locally and choose Follow presenter to return to the shared board.
- Use the review menu to copy its link, download its SGF or share a named variation in Review chat. Select a move in chat to jump to it. The review tools show saved position clocks, which the controller can edit.

### Tygem

Experimental Tygem play, watching and Go records from Play &gt; Tygem.

- Choose a server and sign in. Remember me lets SWHub reconnect automatically. Use Logout to sign out, then use the saved-account menu if you want to switch accounts.
- Choose Create Room for a standard 19×19 room, optional title/password and reviewed game terms, or join a waiting room. You can also invite a player. Rated and friendly play, handicap 2–9, moves, passes and resignation are supported. Resume opens your confirmed playing seat. Terms support byo-yomi and Fischer increments. Supported Global accounts also have 9×9 invitations and ordinary rooms. Handicap 2–9 requires 19×19. Confirmed rank changes show a message. Loading a profile alone does not trigger a rank-change notice.
- Watch shows the received room list, including waiting, active, ended, review and broadcast rooms. Search room number, title, player or rank, then filter or sort. Watch opens a room before its game starts. Enter a password for protected rooms. A dash means the remaining clock time is unknown. Review rooms follow the host’s record navigation and temporary variations, including after the game ends. Room creators can start shared review from their waiting room after server approval. The owner can assign a presenter or allow variations. When your Global account has server permission, Review/comment room creates an empty 19×19 board. The host can publish stones and marks or invite a guest to alternate moves in paired review. Relay game is available from an eligible public 19×19 watched game when your Global account has server permission and two free room places. It follows the source on a separate shared board. Temporary variations pause forwarding until you return. Closing the source tab keeps its feed active until the relay closes. Open source room returns to that watched board.
- Player profiles open as dialogs with portraits, 19×19 statistics and recent results. Room presence updates live. Use the room button to watch, or Join for an available standard 19×19 seat. Game records opens a movable, resizable popup on desktop, with My games, All games and player history. Go records offer Download SGF, Open in KataGo and review. Omok and Score offer read-only replay and SGF export, without KataGo. Their replay boards use your saved appearance and coordinates. Replays start at move zero. Use the move controls or slider to show the game. Mobile entries show the same actions. Score estimation requires known komi. Room actions are available only on the connected server. Hover over CJK usernames to see a local romanized reading. The original name and account stay unchanged. Room player cards and the room user list show the same portraits when available. Room avatars load only when visible, with at most one lookup every two seconds. Downloaded portraits are cached on this device across launches. Game records has 19×19, 9×9, Omok and Score tabs. Each tab retains its page and filter when switching. Edit profile opens Tygem’s website in your browser. Mini-game and Omok boards show a ring on the last placed stone. Initial positions and passes have no last-move marker.
- Counting starts after both players pass. Undo and draw requests need your opponent’s agreement. Undo is enabled only when the current position and game state allow it. Counting offers manual marking and automatic counting in supported 19×19 games. Both players review the score and the server confirms the result. Standard games use Korean territory scoring. AI judgement remains unavailable until free access or its virtual-point cost is verified for your service. Eligible ordinary 9×9 and 19×19 games offer Rematch while both seats remain occupied. Review the previous terms and swapped colours, then wait for agreement and server confirmation.
- Automatch offers the native 19×19 choices: 5 minutes with three 20-second periods, 10 minutes with three 30-second periods, or negotiate time. A pairing opens its room automatically. Negotiate time requires reviewing a proposal in the room. Use Cancel Search to leave the queue, or Leave in a waiting room. Open Switch server from the left rail on wide screens, or from More on compact screens. The sign-in form and switcher show online counts when Tygem reports them. Decline matches controls incoming invitations. Automatch temporarily turns it off and games turn it on. The choice from before search or game entry returns afterward, unless you change it yourself. Global accounts also offer 9×9, 19×19 Score and 15×15 Omok in the same Automatch panel, using their standard preset. Only zero-stake rooms are accepted. Mini-game boards share the four-place room limit. A disconnected mini-game stays visible without automatically replaying moves or restarting its queue. If Tygem restores an existing game room, finish or leave that game before starting another. Leaving a mini-game waits for the server to confirm resignation and room exit. If confirmation times out, the room stays open and the request is not sent again automatically. Score shows a card countdown and chooses the last card if you do not choose in time. The board displays the server’s candidate points as A–D. HP, turns and the final result come from the server. In 15×15 Omok games using Renju rules, forbidden Black moves are blocked with an explanation. An exact five takes priority under Tygem’s rules. If Tygem ends a search without a match, select Find opponent to try again. You can accept direct invitations once automatch ends.
- Use the remembered-account menu beside Username to fill a saved login, then Connect. Only one Tygem account is connected at a time. Supported Global accounts can retain up to four ordinary rooms, with relay rooms using two places. Numbered room tabs are centered in the top bar on wide screens and retain boards and chat while you browse. Messages and Logout are in the left rail on wide screens. Watched-room sounds play only for the selected room. An unfinished game you are playing can still sound in the background. Messages contains private chat, friends, blocked players and Inbox. Profiles offer watch invitations. Translate is available in lobby, room and private chat. After a lost connection, SWHub tries three fresh logins and restores retained rooms from server state. Pending actions are never resent. Player profiles offer zero-stake Omok invitations. Its separate board uses Renju rules and has its own chat. Open it with the Omok button in Play. Inbox sending is available on Global only after the server approves a free allowance. SWHub never retries it as a paid memo. Virtual points opens in eligible watched games. Refresh the balance before each confirmed 10,000 PT bet or rose. Bets are available through the 50th stone placement, and a rose requires your accepted bet. Purchases and recharge are unavailable. Switching servers or signing out during a game asks for confirmation.
- On compact layouts, open the three-dot menu on the game board and choose Autoplay. It shows one recorded move per second. If you are at the latest move, playback starts from the beginning.

### FoxWQ

Open Play &gt; FoxWQ and use your Fox account. It connects directly, without Wine. Controls follow the app language. Player messages keep their original text. Choose Remember me to reconnect automatically. Use Logout to sign out or switch accounts.

- Play finds matches, Watch lists broadcasts, Users has players/friends and Chat opens the Hall. Look in the bottom bar and overflow on small screens, or the side rail on wide screens. The bottom bar is hidden while a room is open in compact layout. Fox controls daily fast-match allowances. Play explains when that allowance is used up. Other board sizes and capture queues appear when Fox advertises them. Each card shows its board size and rank limits. Options outside your rank remain visible but unavailable. Received broadcast announcements offer Close and Don’t remind me again today, and can close automatically after a countdown. While you’re playing, SWHub automatically declines new standard challenges.
- Open profiles from Users, rooms or chat names. Membership dates show the expiry and subscription period when available. More info shows extra details. My Games and profile records offer review, SGF download and Open in KataGo. Go and Feidao promotions received while Fox is visible show a short animation. Its voice follows the main sound setting and your selected voice. Use Invite to play on a profile to send a direct invitation. Challenge opens the rules editor.
- Switch between up to four rooms with the room tabs. Watched boards and chat keep updating in the background. Return to Live after browsing history or local variations. Focus-game announcements are retained in System chat. Watch opens the announced room when available. Announcement sound has its own setting. During an active Flying Knife burst, the last-move marker follows each of the three stones and stays visible between placements. Ordinary passes clear it. Broadcast and Championship show Fox’s move-quality label when it is available for the selected move. If a game is running on another device, choose Continue on this device when FoxWQ offers it. If you continue the game elsewhere, the playing view closes on this device.
- On compact layouts, open the three-dot menu on the game board and choose Autoplay. It shows one recorded move per second. If you are at the latest move, playback starts from the beginning.
- Open or refresh Regular Tasks, FineArt Tasks, Season Pass or Welfare for current rewards. Failed refreshes can disable Claim until fresh data arrives.
- Treasure’s Sound button and Welfare’s successful-claim sound setting are remembered.
- Ring’s room and Bet Info show the support countdown. Zero on your device does not confirm closure. Wait for the server. Scythe Brawl shows its entry amount, ticket fee and any free games Fox reports.
- Check the amount and cost. Pending wagers or rewards are not automatically resent. Wait for confirmation, or use Reopen if offered after a session fails. During a game, connection recovery tries up to four fresh logins while showing the last confirmed board with controls disabled. If recovery fails, you return to Play. Pending actions are never resent.
- Estimate helps review a position. It never submits a result.

### Career Mode

Climb an 18K–9D ladder against HumanSL opponents.

- Start at 18K or choose another starting rank. Games randomize colours and opponent style, save SGFs and open a review when finished.
- Promotion and demotion use Fox’s recent-game thresholds, including double-rank changes. Styles can repeat. The homepage tracks your window, peak and results.
- Keep regular KataGo and HumanSL configured. HumanSL chooses moves and passes with rank/style adjustments. Regular KataGo handles resignation, scoring and review.
- The opponent starts two HumanSL ranks weaker than the displayed rank, then adjusts within limits based on results.
- For unranked practice, use Tools &gt; KataGo &gt; Rank guide.
- v0.2.11 resets old Career progress to 18K once. Later updates keep the new progress. Ordinary training stats are unaffected.

### Tsumego Battles

Race through the same puzzles with friends in a shared lobby.

- Create a named room, optionally with a password, or pick one to join. Your nickname is remembered.
- The host chooses puzzle count, time, rank range and types/tags. Chat and ready up before starting. Status puzzles have answer controls. If puzzles are missing, update puzzle data before joining.
- New players cannot join mid-battle. Reopen the same room on this device to reconnect while the room remains available. Accepted answers are retained. The host can start a rematch after the round.
- Rooms expire one minute after everyone disconnects. Keep SWHub up to date on every participant’s device so battle results work correctly.

### Variant Server

Play on variant.baduk.club from Play &gt; Variant Server.

- Set a display name in Profile. Your guest identity stays on this device and is separate from your browser. Games &gt; Ongoing brings you back to your seats.
- In Create, select several variants to mix them. Incompatible choices are disabled. Custom boards support 2 × 2 through 52 × 52, six presets, Land/Water/Star tools, drag painting and copy/paste. Drafts save automatically. Large boards have small intersections on phones. New games default to 19 × 19 with 5 minutes plus 20 seconds per move. Boards hide unused outer water and label columns AA, BB, CC after Z.
- Join an open seat or share an invitation. Hidden setup, Joseki cards, multiple colours, Zen and Team Go/Rengo follow the server’s rules. Katachi lets you select a private shape card, place its stones or discard it. Whole-card mode adds rotate and mirror controls. Undo stone and Cancel card apply while placing a card. Magnetic stones slide according to the server’s rules.
- After passing, mark dead groups and no-score points, then accept. History is available to spectators and finished players. Active players cannot reveal hidden stones through history.
- Review opens a local copy with variations and Estimate. For special variants, edit with a colour or Erase. Special rules and captures are not simulated. Edits last only until review closes.
- Leaving the screen keeps your seat. Reconnecting pauses moves until a fresh position arrives. In the room menu, Board controls changes the last-move marker and Katachi mouse and keyboard controls. Board appearance, stone animation and sound use the app settings.

## Visuals &amp; Controls

Make the app look, sound and work your way.

### App colours and layout

Choose a dark palette in Settings &gt; Appearance &gt; App color palette.

- Pick Forest Green (default), Ocean Blue, Violet, Amber or Rose. Changes apply right away and are remembered.
- Layouts adapt to your window and text size. Wide puzzle and KataGo sidebars can be resized. Android tablets switch automatically to a compact layout in portrait and a wide layout in landscape when space permits. Narrow split-screen windows use layouts that fit the available space.
- Linux uses a compact native title bar. Your desktop settings and font size can affect its height.
- Open SWHub once. Then touch and hold its icon in a supported Android launcher to jump to Puzzles, Tools, Play or Lectures.

### Board and stone themes

Change them across the app in Settings &gt; Appearance.

- Choose Custom and expand Custom board and stones. You can add one board image and several images for each stone colour. SWHub copies the images and picks a variant for each intersection, so stones keep their look as you navigate a game.
- Custom black and white stones can be sized separately from 50% to 200%. Reset returns each to 100%.

### Fuzzy placement and animation

Give stones a less rigid look without changing where they play.

- Fuzzy placement adds small, stable offsets that adjust around neighboring stones to prevent overlap. In online games that use this placement animation, your stones enter from the lower right and your opponent’s from the upper left, whichever color you play. When watching or using an offline board, Black enters from the lower right and White from the upper left. A ring expands and fades when the stone lands. With both settings on, stones can also nudge each other on contact. Turn either setting off separately.
- BadukTV turns off stone shadows but keeps your cursor, fuzzy placement and animation choices.

### Board coordinates

Choose inside, outside or hidden coordinates in Appearance.

- Inside labels can leave less board space on small screens. Your choice is saved. Simuls always hides coordinates.
- Enable the App-wide coordinate shortcut to cycle the options.

### Puzzle behaviour

Adjust practice in Settings &gt; Behaviour.

- Randomize colours and orientation, or always play Black.
- Set Auto-Next, mistake tracking and error display.
- The board blocks stone placement by default in Status and Breakthrough’s Who is ahead.
- In Settings &gt; Behaviour, turn on Confirm moves and choose All sizes under Confirm board size to require two taps even on small or cropped puzzles.

### Language

Choose the app language in Settings &gt; Language. Choose the language of spoken announcements separately in Settings &gt; Sound.

### Sound

Set stone, UI and voice volumes, with buttons to try them out.

- Choose from two sets of randomized stone sounds. Game and study boards share these sound settings. If audio is unavailable, the app continues silently. Restart the app after restoring your audio device.
- Voice prompts support English, Chinese, Spanish, Japanese, Korean and Russian. In Play, running clocks count aloud from 10 seconds down to 1 using your selected voice and volume. In byo-yomi, the voice also announces when two periods or the last period are left. Simuls clocks are silent.

### Keyboard shortcuts and mouse gestures

Set desktop keys in Settings &gt; Keyboard shortcuts. Mouse gestures work without enabling keyboard bindings.

- Press F1 to find and edit shortcuts by name, group or key. F2 opens Settings. Both start enabled and can be remapped or disabled. Other suggested bindings start disabled.
- Enable a suggestion or record a key combination. Each action has one binding. Clear removes it. Reset restores defaults, or the shared binding for a page override.
- Shortcuts pause while typing, except shortcut search and an enabled Return focus to board action in online rooms. Normal text editing and focus keys still work. Board shortcuts pause while a dialog covers the board.
- Global includes dialog actions and Open Joseki/Open Pattern Search. Study tools has Local Board tools. KataGo includes Game Focus import and pause/resume actions. Search for Breakthrough, Video to SGF, KataGo Contribution, Pattern Search, or Simuls to find their bindings. In Simuls, an outline marks the board with keyboard focus.
- Show/hide move navigation bars under Global (suggested Ctrl+Shift+N) frees board space and remembers your choice. Keys and mouse navigation still work. Online Pass/Resign stay available. KataGo hides its whole bottom strip, including Pass and engine status. Contribution also hides its whole bottom strip. Pause remains available in the session controls.
- Global Go back suggests Alt+Left. Escape handles the current dialog or page action, including stopping KataGo work. Puzzle and Pattern Search exits keep their confirmation rules. Saved custom keys stay as you set them.
- Online play suggests P for autoplay and Ctrl+P for Pass across OGS, KGS, Pandanet and Fox. Autoplay steps through recorded history. It never plays moves for you. Enable or change these keys in Keyboard shortcuts.
- Gestures below work where the page allows them. Live play, scoring, previews and editing permissions can limit navigation or changes.

#### Board and history

- **Alt + left-click a stone** — Jump to where that visible stone was placed on the current branch. Setup stones go to setup. Empty points do nothing. Release on the same stone. Drills allow this after answering or revealing.
- **Mouse wheel** — Step through history over a board or its move controls.
- **Ctrl + mouse wheel** — Up: mainline start. Down: mainline end. In previews, jump within that line. Ctrl takes priority over Shift.
- **Shift + mouse wheel** — Step ten moves back or forward, within available history.
- **Click a tree node** — Go to its position. Right-click for branch actions where available.
- **Click a graph or move row** — Jump to that move. Mistake rows go to just before it.

#### KataGo and saved review

- **Hover a move or variation link** — Preview its line. Click a Details link to pin it.
- **Wheel over a preview** — Step through its moves without changing the selected position.
- **Middle-click the KataGo board** — Save the active preview as a variation where editing is allowed. Saved reviews stay read-only.
- **Click, drag or wheel a slider** — Change its value. KataGo numeric sliders accept wheel steps.

#### Editing and layout

- **Right-click a board point** — Remove Local/Teaching Board marks. Place White in Pattern Search manual mode. Toggle a no-score point in Variant scoring.
- **Drag on the board** — Use the selected tool: paint black/white stones on Local/Teaching Board, select an area or draw with the pen.
- **Click in a score estimate** — Toggle a whole group dead/alive, or cycle empty-point ownership.
- **Drag a panel edge or divider** — Resize a supported panel. In online rooms, drag below Players to change its height.
- **Drag an estimator window** — Drag to move it. Its position is remembered. The window sizes automatically.
- **Right-click a puzzle preview** — Open its menu where available. On touch screens, long-press.
- **Drop a game file** — Load a supported SGF/GIB/NGF on a board that accepts files.

- Fox dialogs can be dragged and resized. Table columns can be resized too. Hold supported bet-amount controls to repeat, or click outside a dialog to close it.

## Troubleshooting and Notes

Backups, updates and help when something goes wrong.

### App updates

Release builds with the built-in updater check at launch. Update Flatpak installations in your software center or with flatpak update.

- Read the release notes, then choose Update, Later or Release page for a manual download. Downloads can be cancelled. Notes appear again after updating. Date-based versions use YYYY.MM.DD.
- Save your work first. Desktop updates may restart the app. An AppImage must be writable. Windows keeps your installer or portable format. Android asks for permission and installation confirmation.
- Existing data is checked before opening. Fresh installations do not need an intermediate version. If Puzzles asks you to download data after updating, download it again to keep practising with your saved progress. On macOS, if you still use the old sandboxed app, install and open [v0.2.20](https://github.com/SoumyaK4/SWHub/releases/tag/SWHub-v0.2.20) once to carry your library into the current app. Open [2026.12.22](https://github.com/SoumyaK4/SWHub/releases/tag/SWHub-v2026.12.22) before upgrading further. On Mac it copies your previous library to the standard folders and keeps the originals. To use an older progress backup later, restore it here and create a new ZIP.

### Data and backup

Back up before reinstalling, clearing app data or doing large database work.

- On Windows, Linux, macOS and Android, open Settings &gt; Backup and restore. Create a single ZIP with all sections or choose which sections to include. Each section also has its own backup and restore buttons.
- Settings includes appearance, custom board and stone images, language, sound, shortcuts and portable KataGo preferences. Study and Career includes the Local Board, Career progress, custom exam presets and Puzzle Battle progress. Statistics includes training history, Favourites, SRS, Star progress and your linked username and sync key. Keep backups private. Local Tsumego Collections includes your imported puzzles, folder sections and solved progress.
- Restore from file shows the sections in the backup. Pick the sections you want to restore. Settings, progress and Game Focus replace the selected local data. Pattern databases and game files are added alongside existing files. To restore an older standalone Statistics database or Game Focus ZIP, import it in SWHub 0.2.18 and back up that section as a new SWHub ZIP before updating. Restoring Local Tsumego Collections replaces the library on this device.
- Game files includes records saved in SWHub’s folders and saved screenshots. Keep separate copies of files saved elsewhere. Saved passwords, device-specific engine setup and downloadable data stay on the original device. On Linux, unlock your desktop keyring before opening SWHub.
- Keep a backup before reinstalling, switching devices or clearing app data. Normal updates keep your local data. Reopen study and game screens after restoring, and restart the app to apply startup settings.
- Game Focus uses Game-Focus/&lt;profile&gt;/game\_focus\_v2.db. Check the selected profile if games look missing. Keep legacy game\_focus.db as a backup and reimport source games. Do not rename it to the new format.
- Pattern Search import logs end in \_import\_log.md beside the databases and can be filtered in Management.

### Import trouble and bug reports

Give large database imports and index builds time to finish.

- Check the import log for skipped games or errors. Unusual SGFs may need cleanup or reimport.
- For a repeatable crash, send the steps, app version, operating system and the SGF that triggers it.

### OpenCL setup and tuning

OpenCL can speed up compatible GPUs, but the first start may take a while to tune.

- On desktop, use Auto Setup, or choose Local &gt; Download KataGo in KataGo Settings and select an OpenCL build.
- Watch the status line for tuning and Ready. If it seems stuck, check logs for progress or OpenCL errors.
- A successful tune is cached, so later starts should be faster.

### Black screen after an update

The first launch can take longer. If it stays black, close and reopen the app.

- If it repeats, report it with startup logs if available.
- Back up your data before reinstalling or resetting. A black screen does not mean the stats database is damaged. Deleting it or clearing app data removes local progress.

### Feature availability

See what works offline and what needs an internet connection.

- Downloaded puzzles and Joseki, Local Board, Pattern Search and saved Game Focus reviews work offline. Local KataGo works after setup. On Android, test and enable it in Settings &gt; Local KataGo first. Setup compares compatible downloaded local engines. Android local KataGo is experimental.
- Online play, profile imports, sync and remote engines need a connection. Personal Pattern Search databases are not bundled.
- Puzzle and Joseki setup shows download, unpacking and checking progress with elapsed time. First setup may take a few minutes. Keep SWHub open until it finishes. On Android, the screen stays awake while setup is open.

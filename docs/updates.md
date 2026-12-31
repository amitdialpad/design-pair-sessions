# Updates

Changes in Beacon, the weekly Beacon Brief, and news from Claude. For the current workflow, start with [Start here](/start-here).

## What's new in Beacon

Auto-synced from Beacon changes merged into [`apps/beacon` in the `dialpad/design` monorepo](https://github.com/dialpad/design/tree/main/apps/beacon).

<!-- BEACON_RELEASES_START -->

<!-- beacon-change:e9516fb46b60e425aa52dd54b7e797f122269612 -->

**Match Salesforce record and activity flows across Sidebar and Dialpad Everywhere**

Agents can search, rematch and create records in dialogs, see related records and keep an activity draft when moving between the Sidebar and Dialpad Everywhere. Canceling an edit restores the saved notes and dispositions. Returning through Recents preserves the selected sample match for the same call. The compact task form keeps the contact in view. The wider layout uses two columns. Activity titles open inside Salesforce. Ada opens from the Sidebar, with Side by side available when both panels fit.

<span class="release-meta">[dialpad/design#625](https://github.com/dialpad/design/pull/625) · 30 December 2026</span>

---

<!-- beacon-change:f873973f3806c29c4a7659ed522c5edbac90dcf4 -->

**Migrate the refreshed AI Receptionist setup into Beacon, core flow**

**Layer 1 of 2.** #323 grew to 350 files, past what CodeRabbit will review, so it is split in two. This PR is the core: the wizard, publish modal, receptionist pages, archive, duplicate and rename. The appointments, knowledge, lead capture and history skills are held back: the wizard offers only Transfer calls, and their pages say "not available yet". They arrive in the second PR, which targets this branch. The second PR is #400. Beacon's AI Receptionist setup was still the old creation wizard, while Overlord had moved to a refreshed flow with scanning, per-skill setup and a go-live step. Beacon could not show the new experience, so design and product could not review or demo it.

<span class="release-meta">[dialpad/design#399](https://github.com/dialpad/design/pull/399) · 30 December 2026</span>

---

<!-- beacon-change:1c1ee29b88b06bbc1676f379f3538872375a50cd -->

**Keep one call bar across contacts and align the Salesforce Sidebar**

Use Beacon’s existing call bar for eligible direct calls in the Salesforce handoff experiment. The sample contact controls the renewal data and label. Calls to coworkers use their own identity and retain the same bar in Dialpad Everywhere.

<span class="release-meta">[dialpad/design#624](https://github.com/dialpad/design/pull/624) · 29 December 2026</span>

---

<!-- beacon-change:2f326ee0b5cad69508aa4f502a946cc14a32b76f -->

**Start the billing office filter on an office admin's own office**

On Credits &amp; Usage in Beacon:

<span class="release-meta">[dialpad/design#623](https://github.com/dialpad/design/pull/623) · 29 December 2026</span>

---

<!-- beacon-change:01fdd2c9659b296fdff69a57b43a06254d3817a2 -->

**Restore contact calling, the sample handoff and Sidebar resizing**

<span class="release-meta">[dialpad/design#622](https://github.com/dialpad/design/pull/622) · 29 December 2026</span>

---

<!-- beacon-change:ff8a50c4d84b27cdc74beeae930cb9235640ce32 -->

**Keep Ada and Salesforce together during a call**

An agent taking over from Ada needs the caller’s request while recording the next step in Salesforce. Switching windows or resizing the conversation can hide that context. This Beacon experiment keeps the same activity open across the Sidebar and Dialpad Everywhere.

<span class="release-meta">[dialpad/design#620](https://github.com/dialpad/design/pull/620) · 29 December 2026</span>

---

<!-- beacon-change:7c104afa34de6746febbe5eb8079d254917c8b7a -->

**Bill Tidewater usage and give its offices credits**

Tidewater's Credits &amp; Usage page was empty. The company build now writes its billing rows from the company's own history, plus Calling Credits wallets and included texts. **What the build writes** (347 rows)

<span class="release-meta">[dialpad/design#618](https://github.com/dialpad/design/pull/618) · 28 December 2026</span>

---

<!-- beacon-change:836185a84fbf694850dd9ca7e01f1eb600269a69 -->

**Move billing rows and screens to the spec's BillingTransaction shape**

Beacon's billing rows and billing screens used their own field names, so they did not match the data model spec's BillingTransaction. They now do. Screens look and add up the same. **Merge order**

<span class="release-meta">[dialpad/design#614](https://github.com/dialpad/design/pull/614) · 27 December 2026</span>

---

:::details View older updates

<!-- beacon-change:304ea68a3fe1b470ab246550a9fa668c5fa1263d -->

**Perf(beacon): NO-JIRA refresh the unread state of many threads in one pass**

<span class="release-meta">[dialpad/design#615](https://github.com/dialpad/design/pull/615) · 27 December 2026</span>

---

<!-- beacon-change:84bf098c5773a0dbddd8bbe963bc775b945cb11d -->

**Perf(beacon): NO-JIRA draw the Channels page and contact-center History in steps**

<span class="release-meta">[dialpad/design#616](https://github.com/dialpad/design/pull/616) · 27 December 2026</span>

---

<!-- beacon-change:466a7baaf42b527a9ddf6c2f217840954eb0a9c8 -->

**Perf(beacon): NO-JIRA find unread mentions without reading everyone's**

<span class="release-meta">[dialpad/design#613](https://github.com/dialpad/design/pull/613) · 27 December 2026</span>

---

<!-- beacon-change:dfaddb9330dc3b52c3205cb21fc0df364ad06dc2 -->

**Perf(beacon): NO-JIRA read records by id in one go instead of one at a time**

<span class="release-meta">[dialpad/design#612](https://github.com/dialpad/design/pull/612) · 27 December 2026</span>

---

<!-- beacon-change:bebd32f0a178bd7b6eba1c45fe68ee8ad2cbbad3 -->

**Perf(beacon): NO-JIRA look channels up by id instead of searching the list for every row**

##

<span class="release-meta">[dialpad/design#611](https://github.com/dialpad/design/pull/611) · 26 December 2026</span>

---

<!-- beacon-change:4d7087977f380a6f8f974ddcc2dfe2dd19609035 -->

**Perf(beacon): NO-JIRA find a linked or pinned message without reading them all**

<span class="release-meta">[dialpad/design#610](https://github.com/dialpad/design/pull/610) · 26 December 2026</span>

---

<!-- beacon-change:cdcf0d1ed0b1c55b4f03014e821fe9527555f785 -->

**Perf(beacon): NO-JIRA send and delete a channel-wide mention without a long wait**

When you write @channel, Beacon saves a few records for every member: their notification, their unread mark, and one record each for the desktop alert, the pop-up and the sound. The rules for what gets stored moved to readAttentionRows.ts, so one member and 2,000 members go through the same code.

<span class="release-meta">[dialpad/design#609](https://github.com/dialpad/design/pull/609) · 26 December 2026</span>

---

<!-- beacon-change:32abb8d28ca68051c5df3c46cc8e227f8b3a5289 -->

**Perf(beacon): NO-JIRA open and send in very large channels without a wait**

In a channel that holds a whole company, Beacon did work for every member, one member at a time.

<span class="release-meta">[dialpad/design#608](https://github.com/dialpad/design/pull/608) · 26 December 2026</span>

---

<!-- beacon-change:2fde1ebd68a221ec0f267a5965668693cc614a02 -->

**Perf(beacon): NO-JIRA update relationship scores without freezing the page after a send**

After each message you send, Beacon works out again how closely people work together. For that it read every channel in the same sidebar section, about 11,900 rows here, whichever channel you were in. It scored them in one go, and nothing on the page responded until it was done.

<span class="release-meta">[dialpad/design#607](https://github.com/dialpad/design/pull/607) · 26 December 2026</span>

---

<!-- beacon-change:cd2fcf6b9a2d920530d0cfe2a649d674038d1304 -->

**Perf(beacon): NO-JIRA draw long settings tables in steps**

The shared data table drew every row at once: 2,000 users made 68,615 page elements. This covers Users, Phone Numbers, Groups, Offices, Coaching Teams and Usage History.

<span class="release-meta">[dialpad/design#606](https://github.com/dialpad/design/pull/606) · 26 December 2026</span>

---

<!-- beacon-change:8b76c49ac11c35df9847b367323f635cc6fc1c3d -->

**Perf(beacon): NO-JIRA index calls once for New Call's last used numbers**

New Call shows the number you last used for each person. To find it, the page went through every call again for every person: 8,000 people times 3,000 calls.

<span class="release-meta">[dialpad/design#605](https://github.com/dialpad/design/pull/605) · 26 December 2026</span>

---

<!-- beacon-change:538f66834bef9ea1a57ee694462a72800d9a0d17 -->

**Perf(beacon): NO-JIRA show at most 50 people in the mention list**

Typing @ in a message drew every person in the company: 9,983 list items and 113,816 page elements, drawn again on every letter.

<span class="release-meta">[dialpad/design#604](https://github.com/dialpad/design/pull/604) · 26 December 2026</span>

---

<!-- beacon-change:10bb187d197c707d91650928534f27e35268e107 -->

**Perf(beacon): NO-JIRA draw people picker options 50 at a time**

The people picker drew every person it could offer. On a big account that is 10,031 options and 71,386 page elements, drawn at once each time the list opened. This covers every place that uses the picker: "Send message", new group, add participants, add members, channel settings and New Call.

<span class="release-meta">[dialpad/design#603](https://github.com/dialpad/design/pull/603) · 26 December 2026</span>

---

<!-- beacon-change:4700bde3c39ebc87f15a754f85d28436ffc5a034 -->

**Perf(beacon): NO-JIRA draw the loading animation's blur on a small canvas**

The loading screen blurs its colors across the whole window on every frame. A graphics card does that in a few milliseconds. Without one, each frame takes over 100 ms, and Beacon has to start in the gaps. | One frame | Before | After | | --- | --- | --- | | Chrome, no graphics card | 134 ms (281 ms at 2x pixel density) | 4 ms (13 ms) | | Firefox | 1,133 ms (2,060 ms) | 5 ms (17 ms) | | Chrome with graphics | 5 to 6 ms | 1 ms |

<span class="release-meta">[dialpad/design#601](https://github.com/dialpad/design/pull/601) · 26 December 2026</span>

---

<!-- beacon-change:08161b51f35f5788fddf4ad2d36a0780eacc00ad -->

**Perf(beacon): NO-JIRA look up only the people who reacted**

Every message in a conversation copied the whole contact list and worked out every contact's name, in case the message had reactions. With 10,000 contacts, opening a conversation did that 25 times, once per message.

<span class="release-meta">[dialpad/design#598](https://github.com/dialpad/design/pull/598) · 26 December 2026</span>

---

<!-- beacon-change:52822e18d30b1bb8f2c091387ed830dc55830f22 -->

**Perf(beacon): NO-JIRA rebuild relationship scores without freezing the page**

Beacon scores how closely people work together. On every start it rereads all activity and rebuilds those scores. That work ran in long stretches, and it usually ran twice, because voicemail loading reported changes partway through.

<span class="release-meta">[dialpad/design#596](https://github.com/dialpad/design/pull/596) · 26 December 2026</span>

---

<!-- beacon-change:c35cf3cfccf124df3ae283d3fa2d99c2df536cf7 -->

**Perf(beacon): NO-JIRA skip startup database reads that aren't needed**

Three reads at startup did a lot of work for an answer that was already known.

<span class="release-meta">[dialpad/design#595](https://github.com/dialpad/design/pull/595) · 26 December 2026</span>

---

<!-- beacon-change:4524de876a91cc1aa855112b5252a9a2d48448f3 -->

**Perf(beacon): NO-JIRA load the emoji picker when it is first opened**

The emoji picker brings the data for every emoji with it, and all of that was in the main file that every visit downloads. Now it is a separate file.

<span class="release-meta">[dialpad/design#594](https://github.com/dialpad/design/pull/594) · 26 December 2026</span>

---

<!-- beacon-change:c8eeafece5e325a00b41708ec380e20f21704216 -->

**Perf(beacon): NO-JIRA ship only the icons Beacon uses**

Every visit downloaded all 621 Dialtone icons and 29 illustrations, though Beacon uses only some of them. Dialtone's &lt;DtIcon name="..."&gt; and &lt;DtIllustration name="..."&gt; look an icon up by name, so they carry the whole set with them.

<span class="release-meta">[dialpad/design#593](https://github.com/dialpad/design/pull/593) · 26 December 2026</span>

---

<!-- beacon-change:b43e5103a43bbb324f97d2ff7657fc158ec08227 -->

**Perf(beacon): NO-JIRA load Dialtone's styles once**

Beacon loaded all of Dialtone's CSS twice. It imported the base file and then the default theme file, and the theme file already contains every line of the base file.

<span class="release-meta">[dialpad/design#592](https://github.com/dialpad/design/pull/592) · 26 December 2026</span>

---

<!-- beacon-change:e18f2c647e7f11a5345501ea423b94dbb0823810 -->

**Perf(beacon): NO-JIRA look up contacts by id instead of searching the whole list**

Sidebar rows, conversation titles, avatars and hovercards each found their contact by searching the full contact list, one contact at a time. With 10,000 contacts and hundreds of rows, that kept the page busy for seconds after it looked ready.

<span class="release-meta">[dialpad/design#591](https://github.com/dialpad/design/pull/591) · 26 December 2026</span>

---

<!-- beacon-change:55460ed9e0195b2485ca40667b4939407e940752 -->

**Perf(beacon): NO-JIRA download sounds when they play, not at startup**

Beacon downloaded all 16 sound files (678 KB) on every visit, even when nothing ever rang. Now a sound downloads when it is first played.

<span class="release-meta">[dialpad/design#590](https://github.com/dialpad/design/pull/590) · 26 December 2026</span>

---

<!-- beacon-change:a523d01bccf9f71bec87984faa73df0e91e8eb84 -->

**Perf(repo, beacon): NO-JIRA keep only theme preview colors in the main file**

The theme pickers show two colors per theme: an accent and a surface. To get them, Beacon imported the full light and dark token files of all 49 themes into its main file. Now a script copies just those two colors. All theme colors are the same as before: 0 differences in 110 cases, including unknown themes.

<span class="release-meta">[dialpad/design#589](https://github.com/dialpad/design/pull/589) · 26 December 2026</span>

---

<!-- beacon-change:86ea7702275032f315a798a0fa41944016ebd2bf -->

**Perf(repo): NO-JIRA compress company data when it is published**

Production serves files exactly as they are stored, and company data is stored uncompressed. So a first visit downloads all of it at full size. The publish workflow now stores the data compressed, and browsers unpack it as usual.

<span class="release-meta">[dialpad/design#588](https://github.com/dialpad/design/pull/588) · 26 December 2026</span>

---

<!-- beacon-change:f44ed523de40c0466da2e522a064f5d6ea2d0b77 -->

**Perf(beacon): NO-JIRA hide the loading screen as soon as the app is ready**

Beacon kept its loading screen up for at least 4 seconds, even when the app behind it was ready much sooner. This PR removes that minimum. The loading screen still waits until the app is ready, then does its usual fade.

<span class="release-meta">[dialpad/design#585](https://github.com/dialpad/design/pull/585) · 26 December 2026</span>

---

<!-- beacon-change:eb468a7f7be870073f008b25b9feda115411f5dd -->

**Perf(beacon): NO-JIRA start downloading the app file with the page**

Beacon's largest file is imported only after the company settings have loaded, so the browser finds out about it late and starts that download late.

<span class="release-meta">[dialpad/design#597](https://github.com/dialpad/design/pull/597) · 26 December 2026</span>

---

<!-- beacon-change:31d361446adff8c8e64ad6b62be9c0f7b9f9993d -->

**Replace useDensity with a scoped layout density reader**

Beacon read the density through useDensity and pickByDensity, which only knew one app-wide value. A pane could not have a density of its own, and the old pickByDensity(a, b, c) positional call hid which value belonged to which density. This PR replaces them with a scoped reader: provideLayoutDensity and useLayoutDensity(), which exposes current, is() and pick().

<span class="release-meta">[dialpad/design#578](https://github.com/dialpad/design/pull/578) · 21 December 2026</span>

---

<!-- beacon-change:610480e45ece5d9eb25f26876aefa4912071ce73 -->

**Let any member archive a channel and keep every channel with an admin**

Archiving was limited to admins, an archived channel could not be found again, and when the last admin left, the channel was stuck with nobody who could manage it. The last-admin rule also blocked that admin from leaving at all. This PR changes who can archive, makes archived channels findable and restorable, and hands the admin role on when the last admin leaves:

<span class="release-meta">[dialpad/design#577](https://github.com/dialpad/design/pull/577) · 21 December 2026</span>

---

<!-- beacon-change:a7d8769c207b7a94a2243fdd006a57948137b89c -->

**Let every composer get draft updates and keep typed text**

When another tab saved a draft, only the last composer that mounted heard about it, so in the Threads view most composers never updated. The one that did hear could also replace text the user was typing with the other tab's draft. Every composer now registers its own sync callback and ignores updates for other conversations. An update from another tab never replaces text being typed:

<span class="release-meta">[dialpad/design#572](https://github.com/dialpad/design/pull/572) · 19 December 2026</span>

---

<!-- beacon-change:60e216f8a45456ddfd70201c7f5d13385f2b438b -->

**DDT-2549, DDT-2484 run conversations on an items table, shared lane and typed sender**

Beacon's conversations were read from rows that did not match the data model's spec, and a message's sender was a display name. This PR moves them onto the spec's shapes. Beacon keeps working as before, and conversationIndex stays as a bridge until read attention moves to items (the next slice).

<span class="release-meta">[dialpad/design#568](https://github.com/dialpad/design/pull/568) · 18 December 2026</span>

---

<!-- beacon-change:2c37918b6919b5ab98adb0573787a59aa5634630 -->

**Reject incomplete CallGPT streams**

Local validation passed across 31 focused tests, Beacon app and test type checks, lint, and formatting. Three loopback checks also passed for completion, malformed frames, and a dropped connection.

<span class="release-meta">[dialpad/design#561](https://github.com/dialpad/design/pull/561) · 17 December 2026</span>

---

<!-- beacon-change:998e1c82b55812b0e4ff454721a3571797df47ab -->

**Restore collapsed Home hover preview**

Verified both Beacon layouts in local Chromium. All 20 focused tests, app and test type checks, scoped lint, and formatting passed.

<span class="release-meta">[dialpad/design#570](https://github.com/dialpad/design/pull/570) · 17 December 2026</span>

---

<!-- beacon-change:12165c3f3a50e91b7a9f1afe1ad75339bd371827 -->

**Generate billing transactions in mock:world**

mock:world now derives billingTransactions from the generated calls and call journey events, so the Beacon Billing credits and usage screen has rows to show. The derivation is pure and deterministic: ids come from deterministicUuidV2, and the same calls always produce the same rows. The rates (4 cents per minute,

<span class="release-meta">[dialpad/design#569](https://github.com/dialpad/design/pull/569) · 17 December 2026</span>

---

<!-- beacon-change:61161dc0368e077e473d4499f6d0d7603ac449fc -->

**Reload the offices list when another tab changes an office**

When one tab changes an office, every other tab runs the office sync handler in normal-main.ts. The handler cleared the organization and settings caches but never reloaded the list, so a screen that was already mounted kept showing the old office rows until the user reloaded. The handler now calls useOrganization().getAllOffices() after clearing the caches. The cleared list cache makes that call read the table and assign the shared offices ref the mounted screen holds.

<span class="release-meta">[dialpad/design#567](https://github.com/dialpad/design/pull/567) · 16 December 2026</span>

---

<!-- beacon-change:f15f6297e83f65bd1823058d1f55c1b152fbe7bd -->

**Keep Inbox composer drafts across returns, reloads and threads**

Since the composer moved to rich text in March, a draft typed in the Inbox was lost whenever you left the conversation and came back, or reloaded the page. The composer handed the editor an empty string instead of the saved rich-text document, and the editor then saved that empty state over the draft. Three narrower cases from the ticket also lost text: coming back within the 300ms save delay, reloading within it, and a thread composer saving its AI state under the channel's key. This PR gives the editor the saved document as is, and makes saving safe around loads, remounts and page unloads:

<span class="release-meta">[dialpad/design#553](https://github.com/dialpad/design/pull/553) · 8 December 2026</span>

---

<!-- beacon-change:433a032a18cd024009b19c5bc0ba0b99aad70ef4 -->

**Show shared-line texts, team unread, and My and All conversations in Contact Centers**

#527 brought Tidewater's text sessions and team read and handling records into Beacon. This PR shows them. Records change in two places only: marking things read, and the conversation header's Call button, which saves a call record (as calling from a hovercard does).

<span class="release-meta">[dialpad/design#535](https://github.com/dialpad/design/pull/535) · 5 December 2026</span>

---

<!-- beacon-change:555cdc8bea23103fe4ab82832aa9772ea7a3f292 -->

**Bring shared-line text records into Beacon and fix center voicemail access**

The text sessions, seen records and handling records that #525 added to Tidewater's spec records now reach Beacon. Nothing on screen reads them yet; the screens come in the next PR. This one also fixes which contact-center voicemails load. Before, only people with an active membership got them, so an admin opening a center's History saw no voicemails. The rule now lives in one place, contactCenterAccess.ts, used by both the list and the voicem

<span class="release-meta">[dialpad/design#527](https://github.com/dialpad/design/pull/527) · 2 December 2026</span>

---

<!-- beacon-change:062160fe8ea354deb2f11f56a61586d90d16ff1b -->

**Write Tidewater's shared texts and team inbox as spec records**

Tidewater's two shared text lines now have real spec records, written from the text plan that #524 added. Contact centers gain their team-inbox state: who has seen each item, who listened to each voicemail, and who has each item. The new records grade clean against the shared-line rules from #522.

<span class="release-meta">[dialpad/design#525](https://github.com/dialpad/design/pull/525) · 2 December 2026</span>

---

<!-- beacon-change:3c6611bfd89cfc61abf5a4c0b9b77c46738c9761 -->

**Plan Tidewater's shared-line texts, deliveries and inbox state in a dry run**

The generator can now plan customer texts on Tidewater's two shared text lines, Ticket sales and Ticket service. It plans each text's delivery and the team inbox's seen and handling state, and a dry run prints the plan. No records, Beacon rows or cloud writes yet; those are the next slices.

<span class="release-meta">[dialpad/design#524](https://github.com/dialpad/design/pull/524) · 1 December 2026</span>

---

<!-- beacon-change:ed6732fe1717ebd38031abb78c2bf20c03b80abd -->

**Contact-center History tab lists each center's finished calls**

A contact center's History tab was a placeholder, so finished calls showed nowhere: the queue lists only waiting calls, and people's histories hide contact-center calls on purpose. This builds the tab to the design you approved on the shaping cards, with the changes from your live review.

<span class="release-meta">[dialpad/design#516](https://github.com/dialpad/design/pull/516) · 30 November 2026</span>

---

<!-- beacon-change:114fc196bdb6c16c95d7a3c21dfb3f52c766927e -->

**Perf(beacon, world-firestore): DDT-2681 count a published company's tree per collection instead of walking it**

A round publish counts every document under a company three times: in the plan, before erase and after erase. The count walked the database one call at a time, one call per document and per collection, so on Tidewater's real tree it took 10 to 30 minutes each time. Only the after-erase check guards correctness; the other two are for the person reading the plan.

<span class="release-meta">[dialpad/design#518](https://github.com/dialpad/design/pull/518) · 30 November 2026</span>

---

<!-- beacon-change:04968ecd81029f73d44fddf5efab8d399c66d5eb -->

**Record how a customer session started (Session origin)**

A customer session on a shared line starts in one of two ways: the customer reached the line directly, or a staff member passed them in from their own line. The spec didn't record which. The only trace was a parentCall on the session's first call, so a screen had to follow that link to say "Transferred from". The README listed Session.origin as planned.

<span class="release-meta">[dialpad/design#517](https://github.com/dialpad/design/pull/517) · 30 November 2026</span>

---

<!-- beacon-change:7aa1ee8fa835514b4b9b03e70d24be1aa1348249 -->

**Record which operator a missed shared-line call rang**

Tidewater's generated shared-line calls named who answered, but for a missed call the plan recorded no one, even though the README says a missed call reached a person. So the call's journey said "a phone rang" without saying whose. Beacon's call row needs a person, so all 10 unanswered calls fell back to the center's first operator. One Ticket service operator showed as the receiver of 4 calls they never had.

<span class="release-meta">[dialpad/design#515](https://github.com/dialpad/design/pull/515) · 27 November 2026</span>

---

<!-- beacon-change:091da72434f2e7b17303ac47b90c4a7ba99a9ee7 -->

**Carry Tidewater call outcomes into Beacon contact-center rows**

#513 loaded Tidewater's contact-center calls into Beacon but left out each answered call's outcome. The spec records have it (Engagement.outcome from the company's outcome list). This carries it into Beacon's rows the same way Aerolabs's rows hold it, so the contact-center History tab can show an outcome when it differs from a center's usual one.

<span class="release-meta">[dialpad/design#514](https://github.com/dialpad/design/pull/514) · 27 November 2026</span>

---

<!-- beacon-change:ba2ce41e1e4796c90d0b6eca9ec5c90930773ede -->

**Load Tidewater contact-center calls and sponsor voicemails into Beacon data**

Round 5 wrote Tidewater's shared-line calls as spec records (#512). This turns them into Beacon's contact-center rows, the same shape Aerolabs's contact centers use, and rebuilds Tidewater's committed data. No view changes in this PR. Beacon has no screen for a contact center's finished calls yet, so the user chose a real History tab as its own ticket, prototyped next.

<span class="release-meta">[dialpad/design#513](https://github.com/dialpad/design/pull/513) · 26 November 2026</span>

---

<!-- beacon-change:39b19b3a7115b74cd67c28f3ef9f691d7abc3635 -->

**Write Tidewater contact-center line calls, sessions and engagements as spec records**

Round 5's calls half planned Tidewater's shared-line calls in a dry run (#510, #511). This slice writes that plan as spec records, beside round 4's staff-line calls. Beacon rows don't change; showing these in Beacon is the next slice. Tidewater's build preview (as of 2026-11-09), before → after: Call 133 → 214, Conversation and ConversationSummary 104 → 185, Participant 272 → 424, ReadPosition 242 → 245 (staff legs only), Session 0 → 78, Engagement 0 → 68, CallJourneyEvent 0 → 169, Company 0 → 1. Every record passes checkCompanyRecords, every call and session ends before the run date, and two builds are byte-identical.

<span class="release-meta">[dialpad/design#512](https://github.com/dialpad/design/pull/512) · 26 November 2026</span>

---

<!-- beacon-change:7d36e4cb148467036664034b77f9726a606a713e -->

**Entry-problem calls as ticket transfers, a partnerships line, box office hours**

This applies the user's answers to the "three small gaps" review on top of the merged shared-line call plan (#510).

<span class="release-meta">[dialpad/design#511](https://github.com/dialpad/design/pull/511) · 26 November 2026</span>

---

<!-- beacon-change:74c8f5828d2db33964b4aa3daf1f5d6db3db1138 -->

**Plan Tidewater shared-line calls in a dry run**

Round 5 gives Tidewater its shared lines, the numbers a team answers together. This is the first slice of the calls half. It brings in the content pack the user approved on 2026-11-25 and plans the calls in a dry run. Nothing is written yet.

<span class="release-meta">[dialpad/design#510](https://github.com/dialpad/design/pull/510) · 25 November 2026</span>

---

<!-- beacon-change:9f0932fd262ab5a9ad1c5c65d52390c446c87da1 -->

**Specify contact-center routing and call outcomes**

The first slice of contact-center operations. Until now the spec didn't say how a contact center rings its operators, how long callers may wait, or what an operator records when a call ends. Round 5 generates calls on Tidewater's contact centers, so these fields have to exist first. Most centers use a queued mode. The limits are README facts and aren't checked, because agents are role assignments. The planned routing field on the phone line is removed. - **Queue settings, on the contact center:** wrap-up time, longest wait, and a service level (percent answered within a number of seconds). Queue depth, recording, surveys, callback, overflow and alerts stay planned. - **Call outcomes (disp...

<span class="release-meta">[dialpad/design#503](https://github.com/dialpad/design/pull/503) · 25 November 2026</span>

---

<!-- beacon-change:5932fa9f046494f273091ed6510dad66672b0ef6 -->

**Show Tidewater staff calls with sponsors in Beacon**

Beacon now shows the calls and voicemail between Tidewater's partnership staff and their sponsors that #494 writes as spec records. **One fix that also touches Aerolabs.** When Beacon loaded a voicemail, it set the conversation's last activity to the voicemail's time, even when later calls existed. That sorted the conversation too far back in Recents. It now only moves last activity forward. Aerolabs' data is unchanged. Only how one conversation sorts changes: the default user Talia Tran's conversation with Akira Nakamura, whose voicemail is from Oct 8 with later activity on Nov 5, now sits first in Recents after a reload.

<span class="release-meta">[dialpad/design#495](https://github.com/dialpad/design/pull/495) · 25 November 2026</span>

---

<!-- beacon-change:cd2972fbefee115e9cd8f1c1d0662d5580b48668 -->

**Write Tidewater staff calls with sponsors as spec records**

Tidewater's spec output now includes the sponsor calls that #493 plans. These are calls between partnership staff and sponsor contacts on each staff member's own direct line. Every record is graded and passes the company record rules from #491.

<span class="release-meta">[dialpad/design#494](https://github.com/dialpad/design/pull/494) · 25 November 2026</span>

---

<!-- beacon-change:e21f75574629203a3afac21ea407531dca234699 -->

**Plan Tidewater staff calls with sponsors in a dry run**

This adds the reviewed sponsor and travel call pack to Tidewater's sports-club content, and a planner that turns it into a month of calls between partnership staff and their sponsors on each staff member's own direct line. A dry run prints the plan; it writes no spec records, bundle files or Beacon rows.

<span class="release-meta">[dialpad/design#493](https://github.com/dialpad/design/pull/493) · 25 November 2026</span>

---

<!-- beacon-change:7334ea4334e0b4578d114dd5dc6830be3b5aa9e2 -->

**DDT-2624, DDT-2635, DDT-2636, DDT-2637 start line, Recents, offline ring, scroll**

A direct conversation in Beacon now opens with "This is the start of your conversation with X." instead of "This is a private conversation between X and you." A conversation between two people exists before either says anything, so its top reads as a starting point. Reviewing that line turned up four more things, fixed here one commit each:

<span class="release-meta">[dialpad/design#490](https://github.com/dialpad/design/pull/490) · 23 November 2026</span>

---

<!-- beacon-change:ba48f5e6fd7f6ac67d40466a9a242fb37a2de1a2 -->

**Remove six functions nothing calls**

Removes six Beacon functions that nothing calls. Four lost their last callers when the test cleanup deleted the specs that used them; one never had a caller. git grep over the whole repo (apps, packages, docs, rules, stories, mocks) finds no other use, no spread of these composables' return values, and no mock that stubs these names.

<span class="release-meta">[dialpad/design#479](https://github.com/dialpad/design/pull/479) · 20 November 2026</span>

---

<!-- beacon-change:061d90be2ebbf2a07b84569d8ef01969c96b72e6 -->

**Grow the Tidewater chat with direct chats and call talk**

Tidewater, the generated sports club, now has chat that reads like a working club. All wording and reply rhythm come from a committed log of Jev's choices. A build replays that log and refuses to run if any step has no recorded answer, or if Jev judged that no line fits.

<span class="release-meta">[dialpad/design#471](https://github.com/dialpad/design/pull/471) · 19 November 2026</span>

---

<!-- beacon-change:39b073e6ef8cd9e180784d4636eb736eef45ee45 -->

**Coworker calls in direct conversations**

Tidewater, the generated sports club, now has phone calls between coworkers. Over its 30 days there are 66 calls: answered, missed and declined, some with a voicemail. Each call sits in the two people's direct conversation, the same place their messages go. Most go to 40 pairs of coworkers in the same office who had not messaged each other; the two direct chats that already held messages get two calls each after their last message. The data model's README now says when a direct conversation exists: any two staff have one before anything happens, and a first message or call only adds its first row. The record checker gains two rules: two people have at most one direct conversation, and a d...

<span class="release-meta">[dialpad/design#464](https://github.com/dialpad/design/pull/464) · 18 November 2026</span>

---

<!-- beacon-change:e0a0f4e039bba4685c872e8fc1d76f41a66df6c0 -->

**Open Tidewater as Mara Kettering**

Beacon now opens Tidewater as Mara Kettering, the event operations manager, so a plain ?company=tidewater lands on someone with chat instead of an empty Inbox. Mara is also a company admin, so the Users and Offices settings pages are there on first open.

<span class="release-meta">[dialpad/design#459](https://github.com/dialpad/design/pull/459) · 17 November 2026</span>

---

<!-- beacon-change:2c9a82fc753ea660406c01c1ccdca1f28b910022 -->

**Show Tidewater chat in Beacon from its data model records**

Tidewater's month of internal chat now shows in Beacon. The chat records from the data model become the rows Beacon reads, a check compares those rows with the records, and Tidewater's bundle ships them. Nothing is written to Firestore.

<span class="release-meta">[dialpad/design#457](https://github.com/dialpad/design/pull/457) · 17 November 2026</span>

---

<!-- beacon-change:b3c196ab88d994236d8cf5ad19cc1d18f42b58ea -->

**Check conversation records and emit Tidewater chat as spec records**

Tidewater's planned month of internal chat now becomes data-model records, and the data model checks conversations across records. Nothing is written to Beacon or Firestore yet.

<span class="release-meta">[dialpad/design#455](https://github.com/dialpad/design/pull/455) · 17 November 2026</span>

---

<!-- beacon-change:3c3141209fc7e0e9896063b811aba0f22cedcfc8 -->

**Add the Tidewater chat pack, catalog and dry run with recorded Jev choices**

Tidewater, the generated sports club, gets its internal chat planned from the reviewed content pack. Nothing is written to Beacon or Firestore yet: this adds the pack, the club's chat catalog, a planner and a dry run that prints what the month of chat would look like. At the bundle's run date the month holds 611 messages. Exact and near duplicates are 0.3% each and the largest opener or closer is 0.5%, inside the engine's limits. Chat stays routine: no escalations in the month.

<span class="release-meta">[dialpad/design#439](https://github.com/dialpad/design/pull/439) · 16 November 2026</span>

---

<!-- beacon-change:22ea5dee7cf67803acf53c8c5d30cc0dbab0f728 -->

**Move both callbars to callbarkit 3.0.0-next.3**

Moves Beacon's call bar and meeting bar to callbarkit 3.0.0-next.3, the version released today.

<span class="release-meta">[dialpad/design#430](https://github.com/dialpad/design/pull/430) · 15 November 2026</span>

---

<!-- beacon-change:320406f842a1aa1a612b3d8bca6deb0620382d05 -->

**Give the Settings lists one shared table layout with a docked header**

All five Settings lists (Users, Offices, Coaching Teams, Groups and Phone Numbers) now share one layout. The title, the filter strip and the column header stay docked together as one block, each list scrolls once, rows are 56 px tall, and the table sits in the page with no bordered box.

<span class="release-meta">[dialpad/design#429](https://github.com/dialpad/design/pull/429) · 14 November 2026</span>

---

<!-- beacon-change:6a1395611d88d833d3a66c6d47e41dde23d1379c -->

**Add Groups and Phone Numbers tables to Settings**

Settings &gt; Groups and Settings &gt; Phone Numbers were placeholders. They are now read-only tables in the style of the Users list. Groups lists every group with its handle, type (Department, Coaching team, Skill routing, Contact center), how many people are in it now, its supervisors and its office. Phone Numbers lists every company number, formatted the way Beacon formats numbers elsewhere, with its label, type, who or what it belongs to (a person, a contact center, an office main line, or unassigned), office and status.

<span class="release-meta">[dialpad/design#416](https://github.com/dialpad/design/pull/416) · 13 November 2026</span>

---

<!-- beacon-change:66c912ee08a2fbc9fe9de15fd03a2a6be37e1e40 -->

**Give Tidewater regions, department groups and memberships**

The sports-club test company (Tidewater) gets its groups, generated from the data-model spec: two regions, the 12 departments as groups, a membership for everyone in a department (department leads as supervisors, players in no group), and one new person, the game-presentation producer. Adding the producer changes nobody else: every existing person, customer and phone number keeps its name and number. The producer reports to the VP of arena operations and has a number from a neighbouring area code, because the local fictional number ranges are full.

<span class="release-meta">[dialpad/design#418](https://github.com/dialpad/design/pull/418) · 13 November 2026</span>

---

<!-- beacon-change:ea37b4fcd81170bb26f8a666f185200d31d47aba -->

**Name the round checker and row check for every round**

Renames the spec package's record checker and the mock engine's Beacon row check so their names cover every round, not only people. checkPeopleRecords is now checkCompanyRecords (with CompanyRecordRule, CompanyRecordFinding and the README section "Checking company records"), and peopleRowCheck.ts is now roundRowCheck.ts (with BeaconRoundRows and checkRoundRows). The output label "People rules" reads "Company record rules". Names only: no behavior or test logic changes.

<span class="release-meta">[dialpad/design#413](https://github.com/dialpad/design/pull/413) · 13 November 2026</span>

---

<!-- beacon-change:d31e06862f5811bc4794fb2360acc2adfaf2582d -->

**Give Tidewater phone numbers, contact centers and customers**

Tidewater Gulls, the fictional company built from the prototype data model, now has phone numbers, three contact centers and 600 customers. They are spec records, graded in the build like the people round. A temporary converter (the shim) writes the rows Beacon reads today, and the row check fails the build if the rows and the records differ in any way. Every person gets a direct number, players and part-time staff included. The build fails if anyone has none. A person's number now lives only on its channel, not in their contact info.

<span class="release-meta">[dialpad/design#407](https://github.com/dialpad/design/pull/407) · 13 November 2026</span>

---

<!-- beacon-change:6950ab39bbf5ef70a9b31da3ddf8a2742ab69c4b -->

**Publish a round's rows and spec records one gated step at a time**

Adds pnpm round:publish, one command per step for publishing a generated company to the generated-companies database: check, plan, erase, provision, rows, records, verify. It also adds a store for spec records under companies/{id}/specRecords/{Kind}/records/{id}. Each record carries a reserved _store.run key and is written only under a promoted run from the approved bundle. How a real write is gated:

<span class="release-meta">[dialpad/design#406](https://github.com/dialpad/design/pull/406) · 12 November 2026</span>

---

<!-- beacon-change:bae9531cf5761631fc1312e3a082458fe9568a6d -->

**Offer Tidewater's Firebase twin**

Beacon's company picker now offers Tidewater's Firebase copy, next to Aerolabs's. Opening ?company=firebase:tidewater loads the fictional sports club from the shared generated-companies database instead of the bundled files. The publishing runbook says so in one sentence.

<span class="release-meta">[dialpad/design#398](https://github.com/dialpad/design/pull/398) · 11 November 2026</span>

---

<!-- beacon-change:7b5bed52ccd921ad90c6f6c318a6e3b390b33b18 -->

**Require --company for real publish writes**

The generated-company commands take --company &lt;key&gt; and default it to aerolabs. Someone publishing another company's world who forgets the flag, for example pnpm firebase:generated:run --real --apply while working on Tidewater, would target Aerolabs. The drift and source-revision checks would probably refuse it, but they were not built as a guard for this. A real write now has to name its company, even --company aerolabs. Without it the command stops with Name the company: add --company &lt;key&gt; (for example --company aerolabs) and writes nothing.

<span class="release-meta">[dialpad/design#397](https://github.com/dialpad/design/pull/397) · 11 November 2026</span>

---

<!-- beacon-change:18d83213560c229f41a6ea19ceca3d602cf6b877 -->

**Publish a named company, including a people-only one**

The generated-company commands could only publish Aerolabs. A company with no message or call history, such as Tidewater, could not build a publication at all. This PR lets the commands take a company and builds a publication for a company that has people but no history.

<span class="release-meta">[dialpad/design#396](https://github.com/dialpad/design/pull/396) · 11 November 2026</span>

---

<!-- beacon-change:be7eadc004992f0f4e965eeecd496e6bd1b52dc2 -->

**Restore inbox jump to conversation**

Restore **Inbox → ••• → Jump to conversation** for calls whose conversation ID differs from the contact ID. Validated locally: - Beacon lint, including app and test type checks: passed. - Production build: passed. - Focused navigation and contact-helper tests: 8 passed. - Formatting and diff checks: passed. - Manual browser testing: navigation works.

<span class="release-meta">[dialpad/design#393](https://github.com/dialpad/design/pull/393) · 11 November 2026</span>

---

<!-- beacon-change:345ed6c083c75af51a499d49e3e1e354b069a950 -->

**DDT-2577, DDT-2578 tidy the data model spec and add the Company record**

Four reviews of the prototype data model spec found decisions that were never written into it, one unread-count bug, names that meant two things, and tests that checked the checker instead of the spec. This fixes all of it while nothing outside the package reads the spec. It also delivers DDT-2578, the Company record and the planned-list additions. No new rule: each change is a decided item, a bug fix, a rename or a test cut.

<span class="release-meta">[dialpad/design#394](https://github.com/dialpad/design/pull/394) · 11 November 2026</span>

---

<!-- beacon-change:0c0fd4f007628bf6e7b3a8f112aae8b1a307b51a -->

**Run the meeting room controls on the callbarkit bar**

The meeting room's footer was a Mic button, a Camera button and a Leave button, built by hand. It had no room for the tools a meeting needs and looked unlike the call bar, which already runs on callbarkit. This PR puts the room on the same kit bar, laid out like the uc_client meeting bar:

<span class="release-meta">[dialpad/design#384](https://github.com/dialpad/design/pull/384) · 10 November 2026</span>

---

<!-- beacon-change:bac7c4b94bca282e6202fa79b5ec390e9d796158 -->

**DDT-2562, DDT-2564 add built-in roles as data and the cancelled-call pointer**

Every company has two built-in roles, Company admin and Member, but nothing in the data model package said what they are. Beacon's generator kept its own copy with fixed ids and permission keys, and the next generator would have needed another. Separately, a caller who hangs up before a call connects had no way to see that call on their sidebar list row: the shared conversation summary skips cancelled calls on purpose, so the row could not show it. The built-in roles now live once in the package, and the spec requires a system role to match one of them. ReadPosition gets an optional private lastCancelledCall for the caller's own row.

<span class="release-meta">[dialpad/design#380](https://github.com/dialpad/design/pull/380) · 10 November 2026</span>

---

<!-- beacon-change:b98bc7b1562d8cefce5fea03a52320c53f31a249 -->

**Add Tidewater Gulls, a people-only company from the spec**

Beacon's mock companies grew one entity at a time, so the same idea carries different names on different records. The data model spec fixes the vocabulary, but no company was made from it yet. People come first because everything else refers to them. This PR adds Tidewater Gulls, a fictional basketball club, as the first company made from the spec. It has offices and people only: 4 offices, 132 staff in 12 departments and 26 players. It has no conversations, calls, contact centers or billing yet. The mock engine makes its records in the spec's shape and grades them. A temporary converter then turns them into the rows Beacon reads today, and the build checks those rows against the records...

<span class="release-meta">[dialpad/design#378](https://github.com/dialpad/design/pull/378) · 10 November 2026</span>

---

<!-- beacon-change:79b34d4eca6e884544352fcf17481e6329b5a0ba -->

**Adopt callbarkit 3.0.0-next.2 in the call bar**

Beacon's call bar runs on callbarkit 3.0.0-next.1 and carries its own copies of things the kit did not have: a keypad, a directive that copies the bar's mode onto menus, and a jsdom layout helper. next.2 ships all three. Using them exposed three problems. The keypad was clipped at the kit's 210px menu height and changed size as its digits shrank. Keypad in the More menu opened as a submenu instead of swapping into the bar. And when the bar got narrow, the contact area's number and timer row painted under the AI button. This PR moves Beacon to next.2 and deletes the copies the kit now covers.

<span class="release-meta">[dialpad/design#376](https://github.com/dialpad/design/pull/376) · 10 November 2026</span>

---

<!-- beacon-change:4f723bed4f5f23b20a9d35dc7c6d5765a6b03db5 -->

**Add @here and @channel group mentions to channels**

A channel on its default notification level only badges people for messages that mention them by name, so there is no way to get a whole channel's attention without naming every member. Muted channels are worse: nothing short of a personal mention reaches them. This PR adds @here and @channel to channels. @channel reaches every active member except the sender. @here reaches active members whose contact status is active or busy at send time. A reached member gets the @ badge and an Inbox row, and a popup, sound or browser notification unless they muted the conversation or thread explicitly or have global mute on. A channel can restrict who may use the tokens. A sender without permission ca...

<span class="release-meta">[dialpad/design#355](https://github.com/dialpad/design/pull/355) · 6 November 2026</span>

---

<!-- beacon-change:89b77ab46db0eca6571b8d87df83fbcd91cd9544 -->

**Rebuild the Aerolabs bundle at a pinned clock and retire the customer text owner**

The committed Aerolabs mock bundle predates the customer text conversations and call scores added in earlier DDT-2213 slices, and the legacy-capture audit still carried an owner entry for contactCenters/*/messages that excused the family from capture. PR #357 added --as-of, so the bundle can now be rebuilt reproducibly. This PR rebuilds apps/beacon/data/aerolabs (93 files) and its data/registry.json entry at 2026-11-06T05:00:00.000Z (New York local midnight), removes the owner entry because the family is now captured, and recounts the corpus pins against the new bundle.

<span class="release-meta">[dialpad/design#359](https://github.com/dialpad/design/pull/359) · 6 November 2026</span>

---

<!-- beacon-change:82d0434470919456656773f25c1c2c30b07e56a5 -->

**Add --as-of to mock:world and mark alert-event and integration tables as kept, empty**

The mock-world parity census listed the contact-center alert-event and integration tables as owed generator work (contact-center-enrichment, missing_owned, owner DDT-2213). Nothing in Beacon seeds, writes or reads either table, and no product surface needs them, so the row sent people looking for work with no consumer. Separately, pnpm mock:world always builds at the real clock, so a rebuilt Aerolabs bundle cannot be reproduced: two builds made at different times end at different times and differ. The census now records the two tables as kept, empty and not generated, and build and generate accept --as-of to pin the command clock.

<span class="release-meta">[dialpad/design#357](https://github.com/dialpad/design/pull/357) · 6 November 2026</span>

---

<!-- beacon-change:297172f2e45fd509a9f6d8da1095053b572737c4 -->

**Add customer texts to generated Aerolabs contact centers**

Generated Aerolabs worlds had only internal chat. Customer texts to contact centers were missing from generated data, so the 30 texts in the legacy seed had no generated replacement. Traveler Care customers also had no chats with staff at all (0 of 21), so those centers could not text. mock:world now produces customer texts through the existing chat planner. A company declares a texting setting (campaigns with approved sender numbers), centers opt in, and an agent-to-customer chat in a text-enabled center becomes a text: an sms conversation with delivery fields, a 160-character body cap, and a per-day link row to the center.

<span class="release-meta">[dialpad/design#352](https://github.com/dialpad/design/pull/352) · 5 November 2026</span>

---

<!-- beacon-change:82a42f6ed526956ee437bb7692d9071df486be6e -->

**Filter Inbox mentions by projection counts and seed voicemail avatars from the caller**

The Inbox Mentions filter kept any row whose latest message text contained @. An email address matched, and a row with an unread mention that was not its latest message was hidden. Separately, a voicemail conversation showed the wrong avatar color in the Inbox header and no large avatar in the intro, because both looked the contact up from the row instead of the voicemail caller. This PR filters on the read-attention projection's mention counts and resolves a voicemail's contact from its caller.

<span class="release-meta">[dialpad/design#348](https://github.com/dialpad/design/pull/348) · 4 November 2026</span>

---

<!-- beacon-change:c30d98549d19fc1d61729aedee77eeeb28cfec13 -->

**Read offices live from Firestore through the existing controller**

A Firebase company in Beacon showed the same bundled offices as the plain company, so nothing proved that Beacon can read a real table from Firestore and show it on screen. The live-data work needs that proof before other tables move over. The browser cache label also still followed the bundle fingerprint, not the snapshot the data came from. This PR reads the offices table live for a Firebase company. The sign-in gate keeps its gateway, a lazy service follows the active snapshot's offices and writes them into the browser table, and the existing office controller shows them with no component change. A bundled company never loads any of it. A failed or empty read keeps the last rows, and D...

<span class="release-meta">[dialpad/design#346](https://github.com/dialpad/design/pull/346) · 4 November 2026</span>

---

<!-- beacon-change:639fc7928f7f8e958fe85c85dc5efc2b9e43a949 -->

**Add scores, sentiment and notes to generated contact-center calls**

Generated Aerolabs contact-center calls had no CSAT, no sentiment and no disposition notes, although Beacon's Call already has csat, sentiment and disposition_notes. mock:world now writes all three, with scores that agree with each call's planned outcome.

<span class="release-meta">[dialpad/design#347](https://github.com/dialpad/design/pull/347) · 4 November 2026</span>

---

<!-- beacon-change:545fc5150f6bab6b2714ae45723eea8cecb46d03 -->

**Show mentions older than the loaded feed window and land Jump to latest at the bottom**

Open a channel far from where you last read it and the Feed pill can say there are no mentions while an unread @mention sits above the loaded messages. The loaded window cannot place the read cursor, so its counts are unknown, and the Feed turned unknown into zero. "Jump to latest" also only scrolled to the first unread message, so a user returning to a channel after months could not skip the stale history and read the newest page. This PR takes the pill counts from the shared durable attention summary when the loaded window cannot prove them, and makes each pill action load what it points at. "Jump to latest" loads the newest page and lands at the bottom. The mention and first-unread pil...

<span class="release-meta">[dialpad/design#343](https://github.com/dialpad/design/pull/343) · 3 November 2026</span>

---

<!-- beacon-change:c841f7cd31d8b22157c317f753bda1519648e959 -->

**Add a legacy-capture audit that lists legacy seed documents the generator lacks**

The legacy seed tree (apps/beacon/src/data) can only be deleted once the generated Aerolabs bundle carries everything in it. Nothing measured that. The count of missing documents came from a one-off comparison by file name, so "all captured" was a claim, not a number. pnpm mock:audit legacy-capture replaces the claim with a count. It reads the seed tree, the generated bundle and the source-family ledger, and writes nothing. Each legacy family is captured, replaced, empty, not_needed or uncaptured. An uncaptured family needs an owner in legacyCaptureOwners.ts, or the command exits 1. Zero uncaptured is the gate for deleting the legacy data files.

<span class="release-meta">[dialpad/design#339](https://github.com/dialpad/design/pull/339) · 3 November 2026</span>

---

<!-- beacon-change:4521498a1e524d5229110440a0ecbe9c996f921d -->

**Offer Mark thread read on the Inbox thread detail**

The Inbox thread detail never offered Mark thread read or Mark thread unread on the thread's first message, although the Threads view does. The Inbox item dropped the viewer's subscription, and nothing passed the thread's unread state or the two menu events through the feed list, so the menu item that already exists stayed hidden. The first message's menu now offers one of the two actions to a subscribed viewer: Mark thread read while the thread has unread replies, Mark thread unread once it is read. It writes through the same useThreadReadActions as the Threads view, so the change shows at once, rolls back with a message on failure, and syncs across tabs.

<span class="release-meta">[dialpad/design#337](https://github.com/dialpad/design/pull/337) · 3 November 2026</span>

---

<!-- beacon-change:4958f640957c181e68223239887d9f12ab5e24dd -->

**Perf(world-engine, beacon): DDT-2404 cut the 30-day Aerolabs build from 27 to under 2 minutes with identical output**

Building 30 days of Aerolabs history took about 27 minutes, and each day cost more than the last. Planning checked every draft already placed for every candidate message option, and built every candidate even when it could not win. That made rebuilds and appends too slow to iterate on. This PR removes the repeated work without changing any choice the planner makes. On one machine the 30-day build now takes about 100 seconds and a one-day append about 15. The generated files are byte-for-byte the same as before: 162 of 162 for the 30-day build and 163 of 163 for the one-day and three-day appends.

<span class="release-meta">[dialpad/design#335](https://github.com/dialpad/design/pull/335) · 3 November 2026</span>

---

<!-- beacon-change:9b4a5b58456c24009b39d4ea06b9ec67a98c0f82 -->

**Match the conversation header avatar size to the feed avatar**

The avatar for a person in the conversation header was always 32px, while the same person's avatar in the feed grew with density: 32px compact, 40px default, 48px comfortable. At the default and comfortable densities the header avatar was smaller than the feed avatar it stands for. The feed row, the feed header and the Inbox detail header now read one size from useConversationAvatarSize(), so they match at every density. The feed header's icon box grows with the avatar, so the header stays the same height (78px at each density).

<span class="release-meta">[dialpad/design#334](https://github.com/dialpad/design/pull/334) · 3 November 2026</span>

---

<!-- beacon-change:d9970fadd797f7c3201d8b968f5e4b0a76783ea5 -->

**Keep the call bar clear of the sidebar and composer**

Since the callbarkit swap, the in-call bar floats over the whole window. It covers the left rail's bottom controls, the sidebar's last conversations and the composer, and it sits off-center because its 100%-width container leaves the kit's capped bar left-aligned. During a call, parts of the app are unreachable. The bar now sits centered, 64px in from each side and 16px above the bottom. While it is open, the home left sidebar and each composer at the bottom of the window pad their bottom edge by the bar's height, so nothing sits under it, and the padding eases in and out with the bar. A feed that was at the bottom stays there.

<span class="release-meta">[dialpad/design#332](https://github.com/dialpad/design/pull/332) · 3 November 2026</span>

---

<!-- beacon-change:aa724aed921ba0b01c89ca509a1be35d24cb0e4e -->

**Show archived state on the channel profile and fold archive notices**

An archived channel's profile looked like an active one: the same hash or lock icon, and nothing saying who archived it or when. In the feed, every join, archive and reactivate notice was its own row, so archiving and unarchiving a channel a few minutes after joining it stacked three rows of system text. The profile header now shows an archive icon labeled "Archived channel" and an "Archived by &lt;name&gt; on &lt;date&gt;" line next to "Created by". A reactivated channel goes back to its normal icon and shows "Reactivated by &lt;name&gt; on &lt;date&gt;" until it is archived again. A missing or unknown actor reads "Unknown". Archive and reactivate notices fold into a join, leave, archive or reactivate notice po...

<span class="release-meta">[dialpad/design#331](https://github.com/dialpad/design/pull/331) · 3 November 2026</span>

---

<!-- beacon-change:deeb5be6c90c5c54c32932ddf2cb4ba085ca94aa -->

**Hide archived channels from the sidebar**

Archiving a channel never touched the sidebar. An archived channel stayed starred, in a custom group or under Channels, and was still there after the user navigated away. The sidebar now skips archived channels when it draws. Archive and Unarchive write no sidebar rows, every member's sidebar changes, and a reactivated channel returns to the group that stored it, or to Channels when that group no longer exists.

<span class="release-meta">[dialpad/design#327](https://github.com/dialpad/design/pull/327) · 2 November 2026</span>

---

<!-- beacon-change:1e0f430415f3a3ab829da1d69c10f056a28a2d83 -->

**Replace the legacy calling bar with callbarkit**

Beacon's legacy calling bar was built by hand: its own control buttons, overflow measuring, More menu and popovers. It broke below 640px, where the bar became a stacked card with no controls. Between about 640px and 1000px it lost the More button, so controls that did not fit could not be reached. No control had an accessible state: no aria-pressed, no toolbar role, no name on the bar. Maintaining that code meant re-solving what @dialpad/callbarkit already does. This PR replaces the legacy renderer (the one used when the unifiedCallbar flag is off) with @dialpad/callbarkit 3.0.0-next.1. The unified renderer, the incoming-call card and the voicemail card are unchanged.

<span class="release-meta">[dialpad/design#325](https://github.com/dialpad/design/pull/325) · 2 November 2026</span>

---

<!-- beacon-change:de1d37554de5af9f4c2a15ae21d52d382df3c767 -->

**Let channel members archive and org admins manage public channels**

Archiving was gated on the delete permission, which defaults to channel admins, so an ordinary member could not archive a channel. Channel settings controlled only posting, and a company, office or super admin could not manage a public channel they were not in without joining it by hand. This PR gives archiving its own permission, turns Channel settings into one choice, and lets those three org roles act on any public channel by joining it as part of the action.

<span class="release-meta">[dialpad/design#319](https://github.com/dialpad/design/pull/319) · 2 November 2026</span>

---

<!-- beacon-change:3ad41132732b935245b5be55655245aa7422ba43 -->

**Add read-only rules and indexes for the companies database**

The live companies database needs its own Security Rules and indexes before anything writes real company data to it. The only draft was a trial rules file that only the specs used. This PR replaces it with the rules file that deploys. The rules are read-only. A person is found through their access member document. A private conversation is visible only to the people on its own member list, so company admins, customer support and super admins read no private conversation they are not on. Staff (super admin and customer support) come from one global platformStaff record and read public conversations in every company. Message totals go to company admins and super admins, and contact permissi...

<span class="release-meta">[dialpad/design#315](https://github.com/dialpad/design/pull/315) · 31 October 2026</span>

---

<!-- beacon-change:4288a97439b160da503d2b1fe1832067df84dd34 -->

**Measure a function that keeps one sidebar row per person per conversation**

The sidebar has to show which conversations have something unread without querying each one. Nobody had measured whether a server function can keep that answer current fast enough, or how a channel with thousands of members avoids writing one row per member. This adds a Firestore-triggered function. When a tester message is created, it moves a small "newest message" row for each member of the conversation. In a large conversation it moves one shared document instead. I deployed it by hand to the real generated-companies database, measured it against throwaway probe- companies, and deleted it. The function, the code that measures it, and the results are in this PR.

<span class="release-meta">[dialpad/design#307](https://github.com/dialpad/design/pull/307) · 30 October 2026</span>

---

<!-- beacon-change:a462b443b0a89674dba5888cf586e58d82c9fc3b -->

**Add one shared hovercard for contacts, groups and channels**

The contact hovercard was a separate Dialtone popover per trigger. It opened only from a name or avatar, offered no way to message or call from it, and disappeared as the pointer moved between sidebar rows. Groups and channels had no hovercard at all, and starting a meeting with a person meant leaving the page. This PR replaces it with one card mounted in the app shell. Sidebar rows are hover targets as a whole, the card moves between rows without closing, and it summarizes a contact, a group or a channel. From the card you can call, start a meeting, or message in place.

<span class="release-meta">[dialpad/design#295](https://github.com/dialpad/design/pull/295) · 28 October 2026</span>

---

<!-- beacon-change:3a3dd29785c8f9acda8e430e061fb6fa8c03058f -->

**Sign in to Firebase before a published company opens from the DevTools picker**

Beacon only reads company data that ships inside the app. A company published to Firebase had no way into the normal app, and nothing checked that the person opening it is allowed to. This PR adds that first step: pick a published company, sign in with Google, and see which Firebase session Beacon opened. The data on screen is still the bundled copy of the company. Reading it from Firebase is separate work.

<span class="release-meta">[dialpad/design#294](https://github.com/dialpad/design/pull/294) · 28 October 2026</span>

---

<!-- beacon-change:377c9386acb4a76238fce3d29d1072d949e3e53a -->

**DDT-2482, DDT-2483 open customer history to the groups that deal with them**

Beacon's database rules only showed a customer's history to the person who owned it, or to everyone when a company-wide sharing setting was on. A customer who spoke to billing and later to sales was stored as two unrelated copies, so a sales rep could not see what billing had already told them. Now a member of a contact center that has dealt with a customer sees that customer's whole history across every contact center. Someone in none of those groups sees none of it. Private messages between staff stay private, and so do a rep's own calls and voicemails. The company-wide sharing setting is gone. Removing someone from a group takes effect on their next read.

<span class="release-meta">[dialpad/design#287](https://github.com/dialpad/design/pull/287) · 27 October 2026</span>

---

<!-- beacon-change:681a93059e556fb732181bcb30a73d4687001fc3 -->

**Keep Jira keys out of comments and doc prose**

Beacon's comment rules, reviewer packets and audit policies told authors to add a Jira key to TODOs and comments. Keys kept piling up in code and docs, readers without Jira access could not follow them, and nothing checked new ones. About 70 doc lines carried a key. This PR changes what authors and reviewers are told, adds a check for keys on added lines, and removes the keys from doc prose without dropping the facts beside them. Keys in existing source comments stay; later comment-audit runs handle them one area at a time. Schema version history and the census table rows in seed-family-parity.md keep their keys by design.

<span class="release-meta">[dialpad/design#283](https://github.com/dialpad/design/pull/283) · 26 October 2026</span>

---

<!-- beacon-change:03b7051a04fa7adfa4263063c6dc50c23eaeca5b -->

**Write the generator store to the real database, open reads to Dialpad accounts**

The generator's saved copy of a company bundle (the generator store) was never written to the real generated-companies database, so nothing had shown that a store of about 128 MB writes, reads back and cleans up there. Reading a generated company also needed a per-person member record that someone had to create by hand, and Aerolabs had to be wiped and republished because its history no longer matched the bundle. A wipe has no backup, so each of these needed a check before it and evidence after it. This PR turns the real store write on and adds those checks. The real database now holds Aerolabs as run run-0f0974818bab8d63595e0944. The store (143 chunks, 163 files) took 92.4 s to write, ag...

<span class="release-meta">[dialpad/design#276](https://github.com/dialpad/design/pull/276) · 23 October 2026</span>

---

<!-- beacon-change:72405028feef9ca3f5886d2a4b4534f601ed959e -->

**Write each run's company bundle to Firestore and pull it back to generate**

Generating more days of a company starts from the previous bundle, and that bundle is 160 MB of JSON tracked in git under apps/beacon/data. Moving it out of git needs somewhere the generator can read it from. The Firestore model already had a codec for a stored bundle, but nothing wrote one, read one or said which one was current. This PR makes each published run keep its bundle in Firestore and adds a command that turns the active run's bundle back into a folder the generator can append to. It writes to the emulator only. Beacon does not read any of it, and data/ stays the source until it is untracked.

<span class="release-meta">[dialpad/design#267](https://github.com/dialpad/design/pull/267) · 22 October 2026</span>

---

<!-- beacon-change:01841aa5ffb53a5dc5b4d3dab837ff971297cddc -->

**Show normalized direct profile details**

Direct-contact profiles only read the Contact record, so employee profiles omitted company-owned titles, offices, timezones, and assigned phone numbers. Populated profiles appeared incomplete even though Beacon already had the information. This PR composes the existing normalized records without copying fields back onto Contact.

<span class="release-meta">[dialpad/design#264](https://github.com/dialpad/design/pull/264) · 22 October 2026</span>

---

<!-- beacon-change:665d442fcbd5117a0af449ac7cdefbf5107e9969 -->

**Model the conversation list, message paging and generator store in Firestore**

The generated company bundles are 160 MB of JSON in git, and the Firestore model that will replace them could not yet serve what Beacon reads. A conversation list cost one conversation read per row and carried no title, route or preview inputs. Messages could not be paged back through equal timestamps. The generator had nowhere to keep its own copy of a bundle. The publication also dropped call and contact fields Beacon reads, and left customer ids in the participants of customer conversations. This PR extends the existing @dialpad/world-firestore model so Beacon can list conversations with one query, page a conversation's history, and keep the generator's bundle server-only. It writes to...

<span class="release-meta">[dialpad/design#263](https://github.com/dialpad/design/pull/263) · 21 October 2026</span>

---

<!-- beacon-change:058194f2f602869e526d7d6b01b82a8382609445 -->

**Add the Dialpad Copilot entry point and panel behind a flag**

Dialpad Copilot has no place in Beacon yet, so the V1 designs (entry point, empty state, conversation content types, composer states, @mention) can't be reviewed in the real product shell. This adds them behind the new dialpadCopilot experiment flag (off by default) with mocked responses, so design and PM can try the flow in Beacon before any backend exists.

<span class="release-meta">[dialpad/design#234](https://github.com/dialpad/design/pull/234) · 21 October 2026</span>

---

<!-- beacon-change:deb19abedadd750d135cd11a0a7200f0a1f3761a -->

**Make the generated-company data root configurable**

The generated company bundles live in apps/beacon/data, and every tool that reads or writes them assumes that folder. That blocks moving the bundles out of git, which this PR starts to prepare for. BEACON_WORLD_DATA_ROOT now names the folder. Unset or empty, nothing changes. When set, the variable moves the generator (mock:world), the Firestore and publication commands, mock:world:release, the Vite dev server, the pnpm build copy and the corpus specs to that folder. One plain-JavaScript rule, mock-engine/cli/worldDataRoot.js, decides the folder, so the native Node scripts and the TypeScript code agree. The data stays in git; this PR does not move it.

<span class="release-meta">[dialpad/design#254](https://github.com/dialpad/design/pull/254) · 21 October 2026</span>

---

<!-- beacon-change:660f43ad894b3ba023190ca165db8ed5cccba961 -->

**Keep the build run date when appending company history**

Appending days to a generated company gave the world a new run date (asOf) every time, the end of the day being added. Rows stamped with that date then came out different from what the build stored. The relationship affinity edges have no timestamp key for the merge to filter on, so all 1,909 Aerolabs edges were rewritten on every append. The other rows stamped with the run date stayed the same only because of how the interval boundary works. The append now uses the bundle's stored history.bootstrapEnd as the run date. The communication window still moves with each appended day, so the days are planned as before. A build is unchanged.

<span class="release-meta">[dialpad/design#252](https://github.com/dialpad/design/pull/252) · 21 October 2026</span>

---

<!-- beacon-change:8d7b9adc894c434fb2fed3213d04a29871bafcdd -->

**Connect a real GitHub app and sync its events into Beacon**

Apps in Beacon only existed as seeded data, so nothing a real service did could reach a user. This PR connects a real one end to end: a user connects GitHub from Beacon, and GitHub activity from the repositories they choose shows up as messages in that app's conversation. It stacks on the apps entity and read-only app conversations from DDT-2427.

<span class="release-meta">[dialpad/design#243](https://github.com/dialpad/design/pull/243) · 20 October 2026</span>

---

<!-- beacon-change:d67b9a1dfe612ecfd43cb146c532fc3756204faa -->

**Add the apps entity, read-only app conversations, and a protected Agents &amp; apps sidebar group**

Beacon had no model for an app (an agent or integration) that talks to a user. Anything an app produced would have had to pose as a person's message in a channel or DM, with no way to stop a user from replying into it or to find it in one place. This PR adds apps as a first-class entity and gives each one a conversation only that app can write to. Users see these conversations in a protected "Agents &amp; apps" sidebar group and as App rows in the Inbox.

<span class="release-meta">[dialpad/design#242](https://github.com/dialpad/design/pull/242) · 20 October 2026</span>

---

<!-- beacon-change:2261a8ab40642cbaef152a58dab1869bba1e026c -->

**Plan each append day from its own local day**

An append planned every missing local day over a re-planned 30-day trailing window and kept only the new interval's rows. On Aerolabs that cost about 15 minutes per interval. The two-day append through 2026-10-14 took about 31 minutes and then failed with message thread parent references unknown id, so no further append worked from the published bundle. Each day is now planned over its own local day, from the counters, group sessions and content usage the earlier days left. The same two-interval preview takes 53 s and passes the bundle audit. A six-day run takes 127 s. No stored message changes.

<span class="release-meta">[dialpad/design#246](https://github.com/dialpad/design/pull/246) · 20 October 2026</span>

---

<!-- beacon-change:4e082cddfbb2ce8d32169d215bda53d47cfcd4da -->

**Select append intervals as [start, end)**

An append selected each interval's rows with (start, end], but the planner plans [start, end). A row stamped exactly at local midnight belongs to the day it starts, so the previous day's candidate never holds it and the append skipped it. Seven day-only Aerolabs windows held seven such messages, and the stored build has twelve. A reply to a skipped message is left pointing at a parent that is not in the bundle. This PR selects [start, end). The Firestore incremental publisher has to agree, or the fix moves the failure: after a run that stops at local midnight (--through), the next bundle holds the row at that instant, but the publisher sent a row only when effectiveAt &gt; cutoff and digeste...

<span class="release-meta">[dialpad/design#239](https://github.com/dialpad/design/pull/239) · 19 October 2026</span>

---

<!-- beacon-change:42f5e3d7292415bf7e1d207cea7770a8b8c0f39d -->

**Keep stored conversations when appending Aerolabs history**

An append to the Aerolabs bundle rewrote conversations that were already published. The real-database incremental run then refused the new bundle: "the history in this bundle up to 2026-10-13T18:47:47.584Z is not the history that was published". mergeCompanyHistoryInterval replaced a stored conversation row with the candidate's row, and the candidate is rebuilt from the planning window. Eight continuing conversations (six direct, two channel) came back with a different created_at and source_episode_ids, which changes the history digest the run checks. This PR keeps a stored conversation exactly as it was and adds only conversations the bundle did not hold. The same append (2026-10-13T18:4...

<span class="release-meta">[dialpad/design#222](https://github.com/dialpad/design/pull/222) · 14 October 2026</span>

---

<!-- beacon-change:c51658f4aafe7bfef9fd417becd513e748387f06 -->

**Show copy result in devtools flags tooltip**

The "Copy all flags link" button in the DevTools Feature Flags panel is icon-only, so its tooltip is the only place the copy result shows. The tooltip only checked for success, so when the clipboard write failed it still read "Copy URL with all enabled flags" and the failure was invisible. Screen readers heard nothing in either case. This PR gives the tooltip a text for each state, announces the result to screen readers, and keeps each result up for its full time.

<span class="release-meta">[dialpad/design#180](https://github.com/dialpad/design/pull/180) · 13 October 2026</span>

---

<!-- beacon-change:d161577cdaf185242810852c23e32f833deb4883 -->

**Support relative world release URLs**

beacon.dialpad.design could not load remote company data because the deployed release root pointed at beacon-test.dialpad.design. That turned IAP-protected reads into cross-origin requests and stopped Beacon during bootstrap. This change allows /world-releases/ to resolve against the active page origin, so both Beacon hostnames use their own browser authorization boundary.

<span class="release-meta">[dialpad/design#216](https://github.com/dialpad/design/pull/216) · 13 October 2026</span>

---

<!-- beacon-change:528470ced4c3cb85b77b3621b8861afc0812f76f -->

**Re-project the support rows after an append instead of merging them by date**

Once appends stopped reusing stored message ids (DDT-2402), a full mock:world append on the synthetic fixture still failed the bundle audit. The merge keeps a candidate row when its date falls inside the new interval, but the per-user support rows (conversation subscriptions, read states, thread read states, notifications, sidebar groups) are functions of the whole merged history. Thread read states carry no date, so the merge kept every row of the re-planned window: after a 46-day append, 109 of 115 rows pointed at thread parents the merge had dropped. Notifications and read cursors drifted for the same reason, and the audit did not judge them. This PR re-projects the support rows from t...

<span class="release-meta">[dialpad/design#215](https://github.com/dialpad/design/pull/215) · 13 October 2026</span>

---

<!-- beacon-change:18d97404b031a79f8b3170662a9c24f4c71345f6 -->

**Show shared thread links as a read-only preview, never an access grant**

Opening a shared thread link loaded the thread for anyone who had the link. It worked the same way for a private channel, a group or someone else's DM. A non-member of a public channel got the full panel, including reply, reactions and edit. Opening a private channel's feed by slug showed its title, Join notice and sidebar entry, so a visitor could tell it existed. Each thread scope now gets one access decision, and every thread view and the feed route share the same access rules: - A public-channel non-member sees a read-only preview. - A private conversation shows nothing and is handled exactly like a slug that does not exist. - Losing access while viewing replaces the content in place.

<span class="release-meta">[dialpad/design#209](https://github.com/dialpad/design/pull/209) · 13 October 2026</span>

---

<!-- beacon-change:b7e4498fbe01121017f49be1aaa8fa2744a373c6 -->

**Continue the planner's ids when appending days to a generated company**

Appending days to a generated company (pnpm mock:world --company &lt;key&gt; --through &lt;day&gt;) failed at the overwrite guard. generate re-plans the trailing 30 days and restarts the planner's per-family id counters, so the new messages reuse the ids of stored ones. The guard from DDT-2366 correctly refuses, which is why a one-day append to the committed Aerolabs bundle stopped with "would overwrite 111 existing messages by reusing their ids". This PR stores the planner's ending counters, its Contact transitions and a planner version in the manifest history (history.planningHistory) and feeds them back to the planner on the next append. New ids continue the stored ones, so no stored message is re...

<span class="release-meta">[dialpad/design#210](https://github.com/dialpad/design/pull/210) · 13 October 2026</span>

---

<!-- beacon-change:f96f27d8b7e9bfcddd5c9a033d6d697a346e0781 -->

**Add mark all as read to Threads**

Threads had no way to clear the complete subscribed-thread set. People had to handle unread threads individually, and acting only on the loaded page would miss threads hidden by filters, pagination, or mute state. This PR adds a thread-only **Mark all as read** action to the /threads header. It updates the current view immediately, commits every eligible subscribed thread in one transaction, and converges Inbox, badges, and other open contexts without changing ordinary conversation read state.

<span class="release-meta">[dialpad/design#182](https://github.com/dialpad/design/pull/182) · 9 October 2026</span>

---

<!-- beacon-change:3ae8599a3f16189ec34c5f40913ec8ec97f8e2a8 -->

**Keep thread replies, notifications, and read state in sync**

Thread behavior in Beacon was inconsistent in five ways: - A user could not control whether they follow a thread. - A thread mute and a channel mute silenced a thread together, so a thread set to "all replies" could not override a muted channel. - A reply appeared only after its write finished. - A reply synced from another tab reloaded the open thread, which dropped pending replies and the scroll position. - A deleted reply still counted and came back after a reload. This PR makes 👀 the subscription switch, resolves notification settings most-specific first, and applies replies, edits and deletes in place.

<span class="release-meta">[dialpad/design#179](https://github.com/dialpad/design/pull/179) · 8 October 2026</span>

---

<!-- beacon-change:8e2aa6fa390847ad5045a73cfd84ab858d065c8c -->

**Refuse to overwrite existing messages when days are appended to a generated company**

pnpm mock:world generate can silently overwrite messages that are already in a stored bundle. A message id is derived from its interaction and a run id. An append re-plans a trailing window using only the sessions before it, so in a continuing conversation it can regenerate an id that an existing message holds, with different text, sender and time. The merge replaces rows by id, so the old message is gone and anything that pointed at it (notifications, read states, thread parents) now points at the wrong one. On the synthetic company-one fixture, 6 of the 133 original messages were changed or lost after two appends on the commit before DDT-2237. The bundle audit added in DDT-2237 only not...

<span class="release-meta">[dialpad/design#171](https://github.com/dialpad/design/pull/171) · 8 October 2026</span>

---

<!-- beacon-change:6fae6a0292f311e8f6193cae9b447722c91dd83f -->

**Recount read-state unread counts from the merged messages when days are appended**

Since DDT-2237 added the bundle audit, a second pnpm mock:world generate on a stored bundle fails with read state unread_count N disagrees with last_read_at (expected M). A read state's unread_count is the number of main-feed messages from other people after its last_read_at. Each append plans only its own window, so a count it carried was partial, and a read state whose last_read_at lies before the window was not carried at all and kept the count from before the append. Counts ended up off by one in both directions. This PR recounts every read state from the merged messages after each interval is merged, using the same counting helper the audit uses.

<span class="release-meta">[dialpad/design#170](https://github.com/dialpad/design/pull/170) · 7 October 2026</span>

---

<!-- beacon-change:b29b5d63d4147f992ff0c5d3029a53630c236ce7 -->

**Publish only what is new in later generated-company runs and refuse drift in older history**

After #160, every pnpm firebase:generated:run staged the whole company and compared every stored history document, about 30,800 reads to add one day, growing with the history. The run also had no way to tell that the history it was not resending had changed since it was published. This PR makes a run send only what is new since the company's generated-through cutoff, and refuses to run when the older history in the bundle is not the history that was published. The first run still sends everything.

<span class="release-meta">[dialpad/design#163](https://github.com/dialpad/design/pull/163) · 7 October 2026</span>

---

<!-- beacon-change:3e8ea72a2b35217e07b474c427e93f9ead49fe7d -->

**Move Beacon read state to the unified read-attention model**

Beacon tracked read state twice. Conversations kept the legacy last_read_message_id / last_read_timestamp fields on memberships, while threads, the Inbox and notifications each derived unread state their own way. The views disagreed: - Rows flashed read and then unread on load. - The Inbox badge read 99+ while rows showed a handful of unread messages. - Thread replies notified people who didn't follow the thread. - Every plain channel message created a notification. This PR removes the legacy fields and compatibility code and makes one cursor model the only source of truth: - Each conversation membership has read_through_index_item_id. - Threads have independent read states and an explici...

<span class="release-meta">[dialpad/design#166](https://github.com/dialpad/design/pull/166) · 7 October 2026</span>

---

<!-- beacon-change:300c18537d3adaf894065602d2e796e93132d1a0 -->

**Publish generated companies to the generated-companies database with one idempotent run**

After #151 and #154, publishing a generated company to Firestore meant running provision, publish and promote by hand. Nothing checked that the composite indexes existed before a run became active. The run id was typed, so a retry could publish twice. No record said who ran it or how it went. A publish that stopped part-way could exit with code 0. The only real database was data-engine-spike, which is not meant to be the final home of this data. This PR adds pnpm firebase:generated:run, which publishes a company as one run and refuses to promote it unless every check passes. It also moves the generated-company tooling to a new generated-companies database. The first real publish to that d...

<span class="release-meta">[dialpad/design#160](https://github.com/dialpad/design/pull/160) · 6 October 2026</span>

---

<!-- beacon-change:e758a3e6c00f12224713f3a80a7a41893224d135 -->

**Measure generated companies on a real database and deploy their indexes**

#151 proves the access rules in the emulator, but the emulator does not enforce composite indexes, bill the reads rules make, or show real latency. Until something runs against a real database, DDT-1899 cannot be told which indexes the gateway needs, what opening the app costs, or whether the model holds on Firestore. This PR measures the model in the emulator and on the real data-engine-spike database, derives the composite indexes from the gateway's own queries, and deploys them. The real run published all of Aerolabs, read 72 people through the deployed rules and indexes with no failed read, and was erased afterward.

<span class="release-meta">[dialpad/design#154](https://github.com/dialpad/design/pull/154) · 5 October 2026</span>

---

<!-- beacon-change:59ccf7bd840dd441092ee11c51e7a3805eabf8c2 -->

**Preserve live replies and read progression**

Two edge cases remained after #150: This follow-up stages failed direct transforms behind the existing pending-reply recovery path. It also resumes read advancement only when classification coverage proves the cursor is known, preserving fail-closed behavior across unclassified gaps.

<span class="release-meta">[dialpad/design#152](https://github.com/dialpad/design/pull/152) · 5 October 2026</span>

---

<!-- beacon-change:aeb7dea5f4a44403e695e980347e50ac5f7c3cb7 -->

**Secure generated companies with Firestore rules and a sharing policy**

#149 reads a promoted generated company through a browser gateway, but the emulator runs with open rules. Company isolation, who may read a person's own interactions, and who a sandbox message is attributed to were claims the proof made about itself. Until a rules file enforces them, the model is not shown to be safe for more than one reader. This PR adds Security Rules for the companies/ tree and specs that run against them. A member sees what their person may see, an admin tester can act as a person in a generated company, and the gateway and the proof run unchanged under the rules. The rules live in Beacon's firebase/firestore.data-engine-spike.rules, next to the tenants/ rules, becaus...

<span class="release-meta">[dialpad/design#151](https://github.com/dialpad/design/pull/151) · 4 October 2026</span>

---

<!-- beacon-change:e15de4acc86aa9eadbf2160d0c53d6e582a27c66 -->

**Open threads at the first unread reply**

Long threads opened without centering the first unread reply, so people could land at the wrong point and lose the boundary between read and unread replies. This PR uses the durable thread read cursor to load and position a bounded reply window without treating panel mount as a read action.

<span class="release-meta">[dialpad/design#150](https://github.com/dialpad/design/pull/150) · 3 October 2026</span>

---

<!-- beacon-change:ee491b5ad0b1100a980762caa77147beced25072 -->

**Promote generated companies and read them through a browser gateway**

#145 stages and validates a generated company in the Firestore emulator, but nothing can make a run active, undo it, or read it back. Until something does, there is no evidence that the model serves a company with bounded reads instead of downloading the whole corpus. This PR adds the missing half. A validated run becomes active in one transaction, the browser gateway reads a promoted company with bounded queries, and a member can write a sandbox message as a persona that a second member then sees. Everything runs against the emulator only.

<span class="release-meta">[dialpad/design#149](https://github.com/dialpad/design/pull/149) · 2 October 2026</span>

---

<!-- beacon-change:fe4f4d1e109df8d0f8cf4648e77844f8b11967ef -->

**Stage generated companies in the Firestore emulator**

Beacon, Studio and any other apps/* need one shared place to read a generated company's data, and the publication contract from gates 1 and 2 had no target to write it to. Without one, nothing can show that a publication survives a partial write, a repeat run or a bad record before the data is promoted for readers. This PR adds that target for the emulator. A new sibling package, @dialpad/world-firestore, owns the Firestore document model and an emulator-only staging target. Beacon gets three commands to provision, publish and discard a generated company. Staging never activates anything: reference records go under the run's own snapshot, history is written once in place, and the company...

<span class="release-meta">[dialpad/design#145](https://github.com/dialpad/design/pull/145) · 2 October 2026</span>

---

<!-- beacon-change:abdc3ebe6304363d875279911ddc72fd8954a154 -->

**Add durable per-user thread read state**

Thread read state followed the conversation's read watermark, so a thread had no position of its own. Reading a channel marked every thread in it read, the Threads Unread filter had nothing per-thread to project from, and an Inbox thread row could only show zero or one unread reply. This PR gives each user a durable cursor per thread and makes Global Threads and the Inbox read from the same projection. Marking a thread read or unread now moves only that thread, and the screen updates before the write finishes.

<span class="release-meta">[dialpad/design#140](https://github.com/dialpad/design/pull/140) · 2 October 2026</span>

---

<!-- beacon-change:c4810121b56bdc939173bada360eaf2baf1011a7 -->

**Add the Aerolabs source adapter and publication preview**

Gate 1 defined the generated-company publication contract, but nothing turned a real company into those records. The contract had never met real data, so there was no way to see what a publish would lose, duplicate, or expose. This PR adds an Aerolabs adapter under apps/beacon/mock-engine that reads the published bundle and builds canonical records for every source family except companies, which waits for the Firestore target. pnpm mock:publication:preview reports each family, the records built from it, the fields dropped and why, and a 77-record proof slice. On the real bundle it builds 34,865 records with no issues, and both the slice and the full build validate against the contract.

<span class="release-meta">[dialpad/design#139](https://github.com/dialpad/design/pull/139) · 1 October 2026</span>

---

<!-- beacon-change:0ea13173c14a4d71227875d839ba3078c9e24df6 -->

**Add generated-company publication contract and recording target**

Generated company data has no defined path into a database. The mock world engine produces records, but nothing states what a publishable record looks like, which references must resolve, or how a run is replaced or undone. The planned Firestore writer would otherwise have to invent those rules, and a bad run could replace a good one. This PR adds that contract to @dialpad/world-engine and an in-memory target in Beacon that follows it. No Firebase SDK, emulator, or IndexedDB code is involved, and no Beacon runtime uses the target yet.

<span class="release-meta">[dialpad/design#137](https://github.com/dialpad/design/pull/137) · 30 September 2026</span>

---

<!-- beacon-change:79dccd353e3406d5674a6460477b903c3da9ccfd -->

**Consolidate world-contract and world-core as @dialpad/world-engine**

The mock world engine was split across two workspace packages: @dialpad/world-contract, which held two release-contract modules and one test suite, and @dialpad/world-core, which held the deterministic planner, corpus, CLI support, and about 440 files in total. Beacon and Studio had to understand two package identities, each with its own manifest, config, and CI workflow. DDT-1894 is about to add a Firestore publication contract and source adapters on top of that boundary, so the split needed to go first. This PR merges both into one package, @dialpad/world-engine, with contract, core, corpus, cli, and testing areas and a single CI workflow.

<span class="release-meta">[dialpad/design#136](https://github.com/dialpad/design/pull/136) · 30 September 2026</span>

---

<!-- beacon-change:6f152821edfda93548784ee45574704df807d931 -->

**Extract portable world core package**

Beacon's portable company-world planning and reviewed corpus lived inside apps/beacon/mock-engine, which tied reusable generation code to Beacon aliases and left package-only changes without their own validation boundary. This PR creates the private @dialpad/world-core workspace package and moves the portable core and corpus into it. Beacon keeps command composition, projection, filesystem, and runtime concerns while consuming the package's supported entry points.

<span class="release-meta">[dialpad/design#134](https://github.com/dialpad/design/pull/134) · 26 September 2026</span>

---

<!-- beacon-change:9f889c243f7620a4c58e7ab826b313c72b9227f1 -->

**Migrate conversation read attention to a shared surface**

Conversation read state was split across Feed, Inbox, sidebar, membership, and notification paths. That let passive navigation mark conversations read, incomplete windows appear as zero unread, and delayed cross-tab events overwrite newer intent. This PR moves those surfaces onto one authoritative read-attention projection backed by durable membership revisions and IndexedDB state.

<span class="release-meta">[dialpad/design#130](https://github.com/dialpad/design/pull/130) · 25 September 2026</span>

---

<!-- beacon-change:4c02756f3f7a239de675ce6c6faa761610569daf -->

**Publish versioned world releases**

Generated company-world data currently grows alongside the Beacon source tree, increasing repository and bootstrap costs. This PR adds a verified immutable-release path so Beacon can load a selected remote world while retaining static data until deployment configuration is complete.

<span class="release-meta">[dialpad/design#131](https://github.com/dialpad/design/pull/131) · 25 September 2026</span>

---

<!-- beacon-change:571ba1f95a40086fd815a090f268cd6f024c691d -->

**Isolate generated world runtime contract**

Beacon currently loads generated company data through browser-runtime imports from the mock engine. That keeps the app tied to generator internals and prevents a neutral data-delivery boundary. This PR moves the browser-facing contract into Beacon and uses @dialpad/world-contract only for generic release semantics.

<span class="release-meta">[dialpad/design#129](https://github.com/dialpad/design/pull/129) · 25 September 2026</span>

---

<!-- beacon-change:03943189179b846bf762f4b0a55a7defde83ff05 -->

**Add Firestore live message proof**

Beacon needs a way to prove a real, tenant-scoped message exchange without loading its generated-data world or rebuilding IndexedDB. This adds an isolated live-mode proof for that path. **Pre-flight:** $pr-prep is Ready at 36b51fd689ee36bc32093698e8b0da4e9da007ca. corepack pnpm lint, corepack pnpm test (623 files; 5,828 passed; 6 skipped), and corepack pnpm firebase:rules:test (8 passed) succeeded. corepack pnpm build passed before the test-only follow-up commit.

<span class="release-meta">[dialpad/design#127](https://github.com/dialpad/design/pull/127) · 23 September 2026</span>

---

<!-- beacon-change:cfdd944021730b3f92266df0e833945c9902aa0d -->

**Add Firebase live access foundation**

Beacon had no isolated way to verify Firebase identity without starting its local demo-data runtime. That made it impossible to test the approved Firebase setup without also opening Beacon data. This PR adds a dedicated ?mode=live authentication screen and a default-deny Firestore membership boundary for the named data-engine-spike database.

<span class="release-meta">[dialpad/design#125](https://github.com/dialpad/design/pull/125) · 22 September 2026</span>

---

<!-- beacon-change:86360d70a6331d5a40b42b459359759bc7a2ca08 -->

**Enable sidebar devtools on dialpad.design production environment**

Shift+Cmd+Click on the Dialpad logo (and the ?dev=true URL param) updated the DevTools store and the URL, but the docked DevTools panel never rendered on any remote Beacon deploy in this repository. isDevToolsEnvironmentEnabled() (apps/beacon/src/config/devToolsEnvironment.ts) only treated a build as dev-tools-eligible when the hostname contained github, preview, or staging. Both Beacon's PR previews and its main deploy are actually served from beacon-test.dialpad.design (a GCS bucket via the Cloud Run proxy) — a hostname that matched none of those substrings, so the check silently returned false on every remote build. That gated out the entire docked-sidebar path (the dynamic @/plugins/d...

<span class="release-meta">[dialpad/design#122](https://github.com/dialpad/design/pull/122) · 18 September 2026</span>

---

<!-- beacon-change:2c94897bc6650e580a7789a6674a89fb124669f6 -->

**AI Receptionist analytics overview**

Migrates Beacon PR #907 (DP-203387) into the Design monorepo without product changes. The AI Receptionist Overview brings core conversation, containment, and handle-time metrics into one view, with trends, skill-specific cards, a containment breakdown, and a transfer-destination donut. It also supports clear zero-data states, a multichannel-only Digital handle time metric, and clearer outcome language and export feedback in History.

<span class="release-meta">[dialpad/design#107](https://github.com/dialpad/design/pull/107) · 14 September 2026</span>

---

<!-- beacon-change:1b671d4c38bb45d7936e89ab130e22e086a8a30e -->

**Converge read attention across tabs**

Read-position and unread changes could remain stale in another Beacon tab for the same user and company. That left Inbox badges, notifications, and conversation state out of sync until refresh. This adds a scoped read-attention@1 synchronization path that publishes changes between same-browser tabs while keeping IndexedDB mutations authoritative.

<span class="release-meta">[dialpad/design#114](https://github.com/dialpad/design/pull/114) · 8 September 2026</span>

---

<!-- beacon-change:f586a09239ed57104b8120740df4eb9c0c700d0b -->

**Add communication content foundation**

DDT-2216 brings the communication-content foundation from beacon-quint into the Design monorepo. Generated calls and messages previously lacked one reviewable, deterministic path from company policy through authored content to the published Beacon world. This PR establishes that path and republishes the real company bundles that use it.

<span class="release-meta">[dialpad/design#109](https://github.com/dialpad/design/pull/109) · 4 September 2026</span>

---

<!-- beacon-change:9fb36f6b79c155bc7eac12bf9a4235c95e1ef748 -->

**Add active-call keypad tones**

Active-call keypad entries had no audible feedback, so people could miss whether a digit, star, or pound input registered without watching the displayed value. This adds local DTMF feedback through Beacon's shared sound system while preserving the speaker-volume preference. It does not add RTP, SIP, or WebRTC DTMF signaling.

<span class="release-meta">[dialpad/design#106](https://github.com/dialpad/design/pull/106) · 2 September 2026</span>

---

**Receptionist voice selection expanded to 12 options**

The Voice Picker Widget and Voice Step now support a larger voice library with a show-more interaction pattern. A new Change Voice Modal lets you preview and switch voices across the receptionist setup flow, including the preview panel, settings, tools, routing, appointment, knowledge, and lead capture views.

<span class="release-meta">[v2026.8.35](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.35) · 24 August 2026</span>

---

**Contact Center queue filtering by scope**

The Contact Center section now supports scoped queue views, letting you filter and organize queues by specific scope parameters. This gives you more granular control when working with multiple queue configurations in your designs.

<span class="release-meta">[v2026.8.34](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.34) · 23 August 2026</span>

---

**Generated call content feature launches end to end**

The system now fully supports generating and displaying call content throughout the workflow. This means designers can test the complete call generation pipeline in Beacon and provide feedback to Josh on how the generated content appears and behaves across different contexts.

<span class="release-meta">[v2026.8.31](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.31) · 21 August 2026</span>

---

**Call interface components unified and restructured**

The call surfaces, overlays, and controls across incoming and active call views have been consolidated into a cleaner component architecture. ActiveCallControls, CallbarOverlays, and the new AdaptiveCallSurface replace the previous scattered implementations, making the calling interface easier to customize and maintain. Reach out to Josh if you need guidance on how these changes affect your design patterns.

<span class="release-meta">[v2026.8.29](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.29) · 20 August 2026</span>

---

**Contact Center detail navigation added**

The Contact Center section now includes dedicated views for agents, queues, history, and individual contact center details. Navigation and feature flag infrastructure were updated to support these new views, giving you more granular control over Contact Center design patterns in Beacon.

<span class="release-meta">[v2026.8.27](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.27) · 19 August 2026</span>

---

**Air appointment bookable hours editor added**

The Receptionist Appointment and Lead Capture views now support configurable booking windows through a new hours editor component and provider picker. This lets you set availability constraints directly in the appointment flow. Reach out to Josh if you need help integrating these into your designs.

<span class="release-meta">[v2026.8.25](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.25) · 17 August 2026</span>

---

**Meeting room participant cards and video grid redesigned**

The meeting room video layout now displays participants in organized card components with individual action controls, replacing the previous video panel structure. Mic and video button states have been refined alongside a new participant video grid. Check with Josh if you need details on the new participant card interaction patterns.

<span class="release-meta">[v2026.8.24](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.24) · 16 August 2026</span>

---

**AI Assistant panel added to contact conversations**

The right sidebar now includes a new AI Assistant panel (AiAssistantPanelV2.vue) with chat, insights, and composer features when viewing contact conversations. This adds AI-powered capabilities like call summaries, citations, message actions, and conversation history management directly in the conversation context.

<span class="release-meta">[v2026.8.23](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.23) · 14 August 2026</span>

---

**AI Receptionist gains preview, voice testing, and horizontal nav**

The AI Receptionist configuration now includes a capabilities preview panel, voice testing controls, and restructured horizontal navigation across setup steps. Check the updated GreetingStep, KnowledgeStep, LeadCaptureStep, and new ReceptionistIdentityHeader and ReceptionistDeployControl components for the new layout and interaction patterns.

<span class="release-meta">[v2026.8.22](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.22) · 14 August 2026</span>

---

**Read attention cursor contract added to conversations**

Conversations now track read state with a new cursor system. The read tracking logic in useReadState, useUserMemberships, and useReadTracking has been updated to support this. If you're designing conversation interfaces and need to understand how read position displays work, check with Josh.

<span class="release-meta">[v2026.8.21](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.21) · 13 August 2026</span>

---

**Shared communication content foundation added**

Beacon now includes a foundation for shared communication content and fixes Content C conformance selection to work correctly. Check with Josh if you need details on how this affects your design workflows.

<span class="release-meta">[v2026.8.19](https://github.com/dialpad/beacon-app/releases/tag/v2026.8.19) · 12 August 2026</span>

:::

<!-- BEACON_RELEASES_END -->

## Beacon Brief

Every Monday. The week's Beacon changes, in plain English.

<!-- BEACON_BRIEF_START -->

### Week of 21–27 Dec 2026

29 changes merged into Beacon this week: Move billing rows and screens to the spec's BillingTransaction shape; Perf(beacon): NO-JIRA refresh the unread state of many threads in one pass; Perf(beacon): NO-JIRA draw the Channels page and contact-center History in steps; Perf(beacon): NO-JIRA find unread mentions without reading everyone's; Perf(beacon): NO-JIRA read records by id in one go instead of one at a time; Perf(beacon): NO-JIRA look channels up by id instead of searching the list for every row; Perf(beacon): NO-JIRA find a linked or pinned message without reading them all; Perf(beacon): NO-JIRA send and delete a channel-wide mention without a long wait; Perf(beacon): NO-JIRA open and send in very large channels without a wait; Perf(beacon): NO-JIRA update relationship scores without freezing the page after a send; Perf(beacon): NO-JIRA draw long settings tables in steps; Perf(beacon): NO-JIRA index calls once for New Call's last used numbers; Perf(beacon): NO-JIRA show at most 50 people in the mention list; Perf(beacon): NO-JIRA draw people picker options 50 at a time; Perf(beacon): NO-JIRA draw the loading animation's blur on a small canvas; Perf(beacon): NO-JIRA look up only the people who reacted; Perf(beacon): NO-JIRA rebuild relationship scores without freezing the page; Perf(beacon): NO-JIRA skip startup database reads that aren't needed; Perf(beacon): NO-JIRA load the emoji picker when it is first opened; Perf(beacon): NO-JIRA ship only the icons Beacon uses; Perf(beacon): NO-JIRA load Dialtone's styles once; Perf(beacon): NO-JIRA look up contacts by id instead of searching the whole list; Perf(beacon): NO-JIRA download sounds when they play, not at startup; Perf(repo, beacon): NO-JIRA keep only theme preview colors in the main file; Perf(repo): NO-JIRA compress company data when it is published; Perf(beacon): NO-JIRA hide the loading screen as soon as the app is ready; Perf(beacon): NO-JIRA start downloading the app file with the page; Replace useDensity with a scoped layout density reader; Let any member archive a channel and keep every channel with an admin. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Move billing rows and screens to the spec's BillingTransaction shape](https://github.com/dialpad/design/pull/614)** (dialpad/design#614). Beacon's billing rows and billing screens used their own field names, so they did not match the data model spec's BillingTransaction. They now do. Screens look and add up the same. **Merge order**
- **[Perf(beacon): NO-JIRA refresh the unread state of many threads in one pass](https://github.com/dialpad/design/pull/615)** (dialpad/design#615). 
- **[Perf(beacon): NO-JIRA draw the Channels page and contact-center History in steps](https://github.com/dialpad/design/pull/616)** (dialpad/design#616). 
- **[Perf(beacon): NO-JIRA find unread mentions without reading everyone's](https://github.com/dialpad/design/pull/613)** (dialpad/design#613). 
- **[Perf(beacon): NO-JIRA read records by id in one go instead of one at a time](https://github.com/dialpad/design/pull/612)** (dialpad/design#612). 
- **[Perf(beacon): NO-JIRA look channels up by id instead of searching the list for every row](https://github.com/dialpad/design/pull/611)** (dialpad/design#611). 
- **[Perf(beacon): NO-JIRA find a linked or pinned message without reading them all](https://github.com/dialpad/design/pull/610)** (dialpad/design#610). 
- **[Perf(beacon): NO-JIRA send and delete a channel-wide mention without a long wait](https://github.com/dialpad/design/pull/609)** (dialpad/design#609). When you write @channel, Beacon saves a few records for every member: their notification, their unread mark, and one record each for the desktop alert, the pop-up and the sound. The rules for what gets stored moved to readAttentionRows.ts, so one member and 2,000 members go through the same code.
- **[Perf(beacon): NO-JIRA open and send in very large channels without a wait](https://github.com/dialpad/design/pull/608)** (dialpad/design#608). In a channel that holds a whole company, Beacon did work for every member, one member at a time.
- **[Perf(beacon): NO-JIRA update relationship scores without freezing the page after a send](https://github.com/dialpad/design/pull/607)** (dialpad/design#607). After each message you send, Beacon works out again how closely people work together. For that it read every channel in the same sidebar section, about 11,900 rows here, whichever channel you were in. It scored them in one go, and nothing on the page responded until it was done.
- **[Perf(beacon): NO-JIRA draw long settings tables in steps](https://github.com/dialpad/design/pull/606)** (dialpad/design#606). The shared data table drew every row at once: 2,000 users made 68,615 page elements. This covers Users, Phone Numbers, Groups, Offices, Coaching Teams and Usage History.
- **[Perf(beacon): NO-JIRA index calls once for New Call's last used numbers](https://github.com/dialpad/design/pull/605)** (dialpad/design#605). New Call shows the number you last used for each person. To find it, the page went through every call again for every person: 8,000 people times 3,000 calls.
- **[Perf(beacon): NO-JIRA show at most 50 people in the mention list](https://github.com/dialpad/design/pull/604)** (dialpad/design#604). Typing @ in a message drew every person in the company: 9,983 list items and 113,816 page elements, drawn again on every letter.
- **[Perf(beacon): NO-JIRA draw people picker options 50 at a time](https://github.com/dialpad/design/pull/603)** (dialpad/design#603). The people picker drew every person it could offer. On a big account that is 10,031 options and 71,386 page elements, drawn at once each time the list opened. This covers every place that uses the picker: "Send message", new group, add participants, add members, channel settings and New Call.
- **[Perf(beacon): NO-JIRA draw the loading animation's blur on a small canvas](https://github.com/dialpad/design/pull/601)** (dialpad/design#601). The loading screen blurs its colors across the whole window on every frame. A graphics card does that in a few milliseconds. Without one, each frame takes over 100 ms, and Beacon has to start in the gaps. | One frame | Before | After | | --- | --- | --- | | Chrome, no graphics card | 134 ms (281 ms at 2x pixel density) | 4 ms (13 ms) | | Firefox | 1,133 ms (2,060 ms) | 5 ms (17 ms) | | Chrome with graphics | 5 to 6 ms | 1 ms |
- **[Perf(beacon): NO-JIRA look up only the people who reacted](https://github.com/dialpad/design/pull/598)** (dialpad/design#598). Every message in a conversation copied the whole contact list and worked out every contact's name, in case the message had reactions. With 10,000 contacts, opening a conversation did that 25 times, once per message.
- **[Perf(beacon): NO-JIRA rebuild relationship scores without freezing the page](https://github.com/dialpad/design/pull/596)** (dialpad/design#596). Beacon scores how closely people work together. On every start it rereads all activity and rebuilds those scores. That work ran in long stretches, and it usually ran twice, because voicemail loading reported changes partway through.
- **[Perf(beacon): NO-JIRA skip startup database reads that aren't needed](https://github.com/dialpad/design/pull/595)** (dialpad/design#595). Three reads at startup did a lot of work for an answer that was already known.
- **[Perf(beacon): NO-JIRA load the emoji picker when it is first opened](https://github.com/dialpad/design/pull/594)** (dialpad/design#594). The emoji picker brings the data for every emoji with it, and all of that was in the main file that every visit downloads. Now it is a separate file.
- **[Perf(beacon): NO-JIRA ship only the icons Beacon uses](https://github.com/dialpad/design/pull/593)** (dialpad/design#593). Every visit downloaded all 621 Dialtone icons and 29 illustrations, though Beacon uses only some of them. Dialtone's &lt;DtIcon name="..."&gt; and &lt;DtIllustration name="..."&gt; look an icon up by name, so they carry the whole set with them.
- **[Perf(beacon): NO-JIRA load Dialtone's styles once](https://github.com/dialpad/design/pull/592)** (dialpad/design#592). Beacon loaded all of Dialtone's CSS twice. It imported the base file and then the default theme file, and the theme file already contains every line of the base file.
- **[Perf(beacon): NO-JIRA look up contacts by id instead of searching the whole list](https://github.com/dialpad/design/pull/591)** (dialpad/design#591). Sidebar rows, conversation titles, avatars and hovercards each found their contact by searching the full contact list, one contact at a time. With 10,000 contacts and hundreds of rows, that kept the page busy for seconds after it looked ready.
- **[Perf(beacon): NO-JIRA download sounds when they play, not at startup](https://github.com/dialpad/design/pull/590)** (dialpad/design#590). Beacon downloaded all 16 sound files (678 KB) on every visit, even when nothing ever rang. Now a sound downloads when it is first played.
- **[Perf(repo, beacon): NO-JIRA keep only theme preview colors in the main file](https://github.com/dialpad/design/pull/589)** (dialpad/design#589). The theme pickers show two colors per theme: an accent and a surface. To get them, Beacon imported the full light and dark token files of all 49 themes into its main file. Now a script copies just those two colors. All theme colors are the same as before: 0 differences in 110 cases, including unknown themes.
- **[Perf(repo): NO-JIRA compress company data when it is published](https://github.com/dialpad/design/pull/588)** (dialpad/design#588). Production serves files exactly as they are stored, and company data is stored uncompressed. So a first visit downloads all of it at full size. The publish workflow now stores the data compressed, and browsers unpack it as usual.
- **[Perf(beacon): NO-JIRA hide the loading screen as soon as the app is ready](https://github.com/dialpad/design/pull/585)** (dialpad/design#585). Beacon kept its loading screen up for at least 4 seconds, even when the app behind it was ready much sooner. This PR removes that minimum. The loading screen still waits until the app is ready, then does its usual fade. Reloading a tab does not change: it already skips the loading screen.
- **[Perf(beacon): NO-JIRA start downloading the app file with the page](https://github.com/dialpad/design/pull/597)** (dialpad/design#597). Beacon's largest file is imported only after the company settings have loaded, so the browser finds out about it late and starts that download late.
- **[Replace useDensity with a scoped layout density reader](https://github.com/dialpad/design/pull/578)** (dialpad/design#578). Beacon read the density through useDensity and pickByDensity, which only knew one app-wide value. A pane could not have a density of its own, and the old pickByDensity(a, b, c) positional call hid which value belonged to which density. This PR replaces them with a scoped reader: provideLayoutDensity and useLayoutDensity(), which exposes current, is() and pick().
- **[Let any member archive a channel and keep every channel with an admin](https://github.com/dialpad/design/pull/577)** (dialpad/design#577). Archiving was limited to admins, an archived channel could not be found again, and when the last admin left, the channel was stuck with nobody who could manage it. The last-admin rule also blocked that admin from leaving at all. This PR changes who can archive, makes archived channels findable and restorable, and hands the admin role on when the last admin leaves:

#### The bigger shift

This was a focused week with 29 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- [ ] #579 also updates Dialtone. Run its checks again after this merges, because the new test may ask for `pnpm generate:theme-tokens` there. **Pre-flight** | Check | Result | | --- | --- | | Theme specs | 89 of 89 pass | | `node --test .github/scripts/*.test.mjs` | 350 of 350 pass | | `pnpm type-check` (Beacon) | pass | | ESLint and Prettier on changed files | pass | | `pnpm build:beacon` | pass | - [ ] After the next publish, open Beacon and check in the Network panel that a file under `/world-releases/releases/` has `content-encoding: gzip`. **Pre-flight** | Check | Result | | --- | --- | | `node --test .github/scripts/*.test.mjs` | 351 of 351 pass | | Proxy tests | 80 of 80 pass | | `pnpm check:workflow-security` | pass | | Prettier on changed files | pass | - [ ] Only the animation fades today; its plain background stays until the end. Fading both would show Beacon up to 0.5 s sooner. - [ ] If the logo should always show, start it earlier in the animation instead of making people wait for it. **Pre-flight** | Check | Result | | --- | --- | | Changed specs | 50 of 50 pass | | `pnpm type-check` (Beacon) | pass | | `pnpm lint` (Beacon) | pass, zero warnings | | `pnpm build:beacon` | pass |

#### Try this

In a company with more than 100 users, open Settings &gt; Users and scroll down slowly. Rows keep coming, with no blank gap.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Move billing rows and screens to the spec's BillingTransaction shape, Perf(beacon): NO-JIRA refresh the unread state of many threads in one pass, Perf(beacon): NO-JIRA draw the Channels page and contact-center History in steps, Perf(beacon): NO-JIRA find unread mentions without reading everyone's, Perf(beacon): NO-JIRA read records by id in one go instead of one at a time, Perf(beacon): NO-JIRA look channels up by id instead of searching the list for every row, Perf(beacon): NO-JIRA find a linked or pinned message without reading them all, Perf(beacon): NO-JIRA send and delete a channel-wide mention without a long wait, Perf(beacon): NO-JIRA open and send in very large channels without a wait, Perf(beacon): NO-JIRA update relationship scores without freezing the page after a send, Perf(beacon): NO-JIRA draw long settings tables in steps, Perf(beacon): NO-JIRA index calls once for New Call's last used numbers, Perf(beacon): NO-JIRA show at most 50 people in the mention list, Perf(beacon): NO-JIRA draw people picker options 50 at a time, Perf(beacon): NO-JIRA draw the loading animation's blur on a small canvas, Perf(beacon): NO-JIRA look up only the people who reacted, Perf(beacon): NO-JIRA rebuild relationship scores without freezing the page, Perf(beacon): NO-JIRA skip startup database reads that aren't needed, Perf(beacon): NO-JIRA load the emoji picker when it is first opened, Perf(beacon): NO-JIRA ship only the icons Beacon uses, Perf(beacon): NO-JIRA load Dialtone's styles once, Perf(beacon): NO-JIRA look up contacts by id instead of searching the whole list, Perf(beacon): NO-JIRA download sounds when they play, not at startup, Perf(repo, beacon): NO-JIRA keep only theme preview colors in the main file, Perf(repo): NO-JIRA compress company data when it is published, Perf(beacon): NO-JIRA hide the loading screen as soon as the app is ready, Perf(beacon): NO-JIRA start downloading the app file with the page, Replace useDensity with a scoped layout density reader, Let any member archive a channel and keep every channel with an admin.

---

### Week of 14–20 Dec 2026

6 changes merged into Beacon this week: Let every composer get draft updates and keep typed text; DDT-2549, DDT-2484 run conversations on an items table, shared lane and typed sender; Reject incomplete CallGPT streams; Restore collapsed Home hover preview; Generate billing transactions in mock:world; Reload the offices list when another tab changes an office. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Let every composer get draft updates and keep typed text](https://github.com/dialpad/design/pull/572)** (dialpad/design#572). When another tab saved a draft, only the last composer that mounted heard about it, so in the Threads view most composers never updated. The one that did hear could also replace text the user was typing with the other tab's draft. Every composer now registers its own sync callback and ignores updates for other conversations. An update from another tab never replaces text being typed:
- **[DDT-2549, DDT-2484 run conversations on an items table, shared lane and typed sender](https://github.com/dialpad/design/pull/568)** (dialpad/design#568). Beacon's conversations were read from rows that did not match the data model's spec, and a message's sender was a display name. This PR moves them onto the spec's shapes. Beacon keeps working as before, and conversationIndex stays as a bridge until read attention moves to items (the next slice).
- **[Reject incomplete CallGPT streams](https://github.com/dialpad/design/pull/561)** (dialpad/design#561). Local validation passed across 31 focused tests, Beacon app and test type checks, lint, and formatting. Three loopback checks also passed for completion, malformed frames, and a dropped connection.
- **[Restore collapsed Home hover preview](https://github.com/dialpad/design/pull/570)** (dialpad/design#570). Verified both Beacon layouts in local Chromium. All 20 focused tests, app and test type checks, scoped lint, and formatting passed.
- **[Generate billing transactions in mock:world](https://github.com/dialpad/design/pull/569)** (dialpad/design#569). mock:world now derives billingTransactions from the generated calls and call journey events, so the Beacon Billing credits and usage screen has rows to show. The derivation is pure and deterministic: ids come from deterministicUuidV2, and the same calls always produce the same rows. The rates (4 cents per minute, 200 cents per AI session) are illustrative constants, exported from companyProjectionBilling.ts.
- **[Reload the offices list when another tab changes an office](https://github.com/dialpad/design/pull/567)** (dialpad/design#567). When one tab changes an office, every other tab runs the office sync handler in normal-main.ts. The handler cleared the organization and settings caches but never reloaded the list, so a screen that was already mounted kept showing the old office rows until the user reloaded. The handler now calls useOrganization().getAllOffices() after clearing the caches. The cleared list cache makes that call read the table and assign the shared offices ref the mounted screen holds.

#### The bigger shift

This was a focused week with 6 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- A world-release publish is needed on merge day. The deployed Beacon reads a published release that has no `spec/*` files, so it stops at the boot failure page until a release with them is published. - In the Beacon PR preview, run one short AI Writing prompt and confirm the response streams in and saves when complete. - After merge, verify the new reader is live on hosted Beacon before deploying the updated CallGPT handler. - [ ] In the Beacon PR preview, open Inbox, collapse the Home sidebar, and hover over Home. Confirm the menu opens, stays open as you move into it, and dismisses on Escape. - [ ] Confirm **Open menu** still expands the sidebar and hovering Contacts still opens its preview. - Decide how the publication ledger handles `billingTransactions`. It lists the family as unsupported (expects empty), so a rebuilt bundle with billing rows fails the publication reader audit with `unexpected_rows`. This PR leaves the ledger as is. - Rebuild and republish the committed company bundles once that decision lands. Nothing here writes to Firebase or publishes a bundle. - Generated data has no AI-agent journey events yet, so the `ai-agent` row is covered by the unit spec only.

#### Try this

Open Beacon in two tabs, open the Threads view in both with several thread composers, and save a draft in one thread's composer in tab A. Expect only the matching composer in tab B to show it.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Let every composer get draft updates and keep typed text, DDT-2549, DDT-2484 run conversations on an items table, shared lane and typed sender, Reject incomplete CallGPT streams, Restore collapsed Home hover preview, Generate billing transactions in mock:world, Reload the offices list when another tab changes an office.

---

### Week of 7–13 Dec 2026

Keep Inbox composer drafts across returns, reloads and threads was the only change merged into Beacon this week. Since the composer moved to rich text in March, a draft typed in the Inbox was lost whenever you left the conversation and came back, or reloaded the page. The composer handed the editor an empty string instead of the saved rich-text document, and the editor then saved that empty state over the draft. Three narrower cases from the ticket also lost text: coming back within the 300ms save delay, reloading within it, and a thread composer saving its AI state under the channel's key. This PR gives the editor the saved document as is, and makes saving safe around loads, remounts and page unloads:

#### What actually changed

- **[Keep Inbox composer drafts across returns, reloads and threads](https://github.com/dialpad/design/pull/553)** (dialpad/design#553). Since the composer moved to rich text in March, a draft typed in the Inbox was lost whenever you left the conversation and came back, or reloaded the page. The composer handed the editor an empty string instead of the saved rich-text document, and the editor then saved that empty state over the draft. Three narrower cases from the ticket also lost text: coming back within the 300ms save delay, reloading within it, and a thread composer saving its AI state under the channel's key. This PR gives the editor the saved document as is, and makes saving safe around loads, remounts and page unloads:

#### The bigger shift

This was a focused week with 1 merged Beacon change. No broader pattern is claimed beyond that source record.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

No follow-on work was explicitly announced in this week's merged Beacon changes.

#### Try this

In the Inbox, open a conversation, type a draft, open Launchpad, then come back. The draft is in the composer.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Keep Inbox composer drafts across returns, reloads and threads.

---

### Week of 30 Nov–6 Dec 2026

7 changes merged into Beacon this week: Show shared-line texts, team unread, and My and All conversations in Contact Centers; Bring shared-line text records into Beacon and fix center voicemail access; Write Tidewater's shared texts and team inbox as spec records; Plan Tidewater's shared-line texts, deliveries and inbox state in a dry run; Contact-center History tab lists each center's finished calls; Perf(beacon, world-firestore): DDT-2681 count a published company's tree per collection instead of walking it; Record how a customer session started (Session origin). The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Show shared-line texts, team unread, and My and All conversations in Contact Centers](https://github.com/dialpad/design/pull/535)** (dialpad/design#535). #527 brought Tidewater's text sessions and team read and handling records into Beacon. This PR shows them. Records change in two places only: marking things read, and the conversation header's Call button, which saves a call record (as calling from a hovercard does). ### Measured against the design
- **[Bring shared-line text records into Beacon and fix center voicemail access](https://github.com/dialpad/design/pull/527)** (dialpad/design#527). The text sessions, seen records and handling records that #525 added to Tidewater's spec records now reach Beacon. Nothing on screen reads them yet; the screens come in the next PR. This one also fixes which contact-center voicemails load. Before, only people with an active membership got them, so an admin opening a center's History saw no voicemails. The rule now lives in one place, contactCenterAccess.ts, used by both the list and the voicemail loader. - **Seed census.** The contact-center-inbox family is marked deferred to the screens PR, like contactNotes: seeded, with no reader yet.
- **[Write Tidewater's shared texts and team inbox as spec records](https://github.com/dialpad/design/pull/525)** (dialpad/design#525). Tidewater's two shared text lines now have real spec records, written from the text plan that #524 added. Contact centers gain their team-inbox state: who has seen each item, who listened to each voicemail, and who has each item. The new records grade clean against the shared-line rules from #522.
- **[Plan Tidewater's shared-line texts, deliveries and inbox state in a dry run](https://github.com/dialpad/design/pull/524)** (dialpad/design#524). The generator can now plan customer texts on Tidewater's two shared text lines, Ticket sales and Ticket service. It plans each text's delivery and the team inbox's seen and handling state, and a dry run prints the plan. No records, Beacon rows or cloud writes yet; those are the next slices.
- **[Contact-center History tab lists each center's finished calls](https://github.com/dialpad/design/pull/516)** (dialpad/design#516). A contact center's History tab was a placeholder, so finished calls showed nowhere: the queue lists only waiting calls, and people's histories hide contact-center calls on purpose. This builds the tab to the design you approved on the shaping cards, with the changes from your live review.
- **[Perf(beacon, world-firestore): DDT-2681 count a published company's tree per collection instead of walking it](https://github.com/dialpad/design/pull/518)** (dialpad/design#518). A round publish counts every document under a company three times: in the plan, before erase and after erase. The count walked the database one call at a time, one call per document and per collection, so on Tidewater's real tree it took 10 to 30 minutes each time. Only the after-erase check guards correctness; the other two are for the person reading the plan.
- **[Record how a customer session started (Session origin)](https://github.com/dialpad/design/pull/517)** (dialpad/design#517). A customer session on a shared line starts in one of two ways: the customer reached the line directly, or a staff member passed them in from their own line. The spec didn't record which. The only trace was a parentCall on the session's first call, so a screen had to follow that link to say "Transferred from". The README listed Session.origin as planned.

#### The bigger shift

This was a focused week with 7 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- Publish slice: erase and republish Tidewater with these records, with its own exact-command approval. - Follow-up tickets exist for call summaries from transcripts, transfers and bot lines, and customer profile data. - Screens PR: History texts, team unread, and the Conversations tab. - Publish slice: erase and republish Tidewater, with its own exact-command approval. - Beacon slice: the agent Conversations tab, texts in History, and team unread counts. - Publish slice: erase and republish Tidewater, with its own exact-command approval. - 5-2c writes the records from this plan and runs them through the #522 rules. - The round 5 publish of Tidewater, as its own step with its own approval.

#### Try this

Click Contact Centers in the sidebar. You stay on the page with the Contact Centers tab selected, and each center shows its unread count at the row's right edge (Partnerships has none).

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Show shared-line texts, team unread, and My and All conversations in Contact Centers, Bring shared-line text records into Beacon and fix center voicemail access, Write Tidewater's shared texts and team inbox as spec records, Plan Tidewater's shared-line texts, deliveries and inbox state in a dry run, Contact-center History tab lists each center's finished calls, Perf(beacon, world-firestore): DDT-2681 count a published company's tree per collection instead of walking it, Record how a customer session started (Session origin).

:::details View November 2026

### Week of 23–29 Nov 2026

11 changes merged into Beacon this week: Record which operator a missed shared-line call rang; Carry Tidewater call outcomes into Beacon contact-center rows; Load Tidewater contact-center calls and sponsor voicemails into Beacon data; Write Tidewater contact-center line calls, sessions and engagements as spec records; Entry-problem calls as ticket transfers, a partnerships line, box office hours; Plan Tidewater shared-line calls in a dry run; Specify contact-center routing and call outcomes; Show Tidewater staff calls with sponsors in Beacon; Write Tidewater staff calls with sponsors as spec records; Plan Tidewater staff calls with sponsors in a dry run; DDT-2624, DDT-2635, DDT-2636, DDT-2637 start line, Recents, offline ring, scroll. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Record which operator a missed shared-line call rang](https://github.com/dialpad/design/pull/515)** (dialpad/design#515). Tidewater's generated shared-line calls named who answered, but for a missed call the plan recorded no one, even though the README says a missed call reached a person. So the call's journey said "a phone rang" without saying whose. Beacon's call row needs a person, so all 10 unanswered calls fell back to the center's first operator. One Ticket service operator showed as the receiver of 4 calls they never had.
- **[Carry Tidewater call outcomes into Beacon contact-center rows](https://github.com/dialpad/design/pull/514)** (dialpad/design#514). #513 loaded Tidewater's contact-center calls into Beacon but left out each answered call's outcome. The spec records have it (Engagement.outcome from the company's outcome list). This carries it into Beacon's rows the same way Aerolabs's rows hold it, so the contact-center History tab can show an outcome when it differs from a center's usual one.
- **[Load Tidewater contact-center calls and sponsor voicemails into Beacon data](https://github.com/dialpad/design/pull/513)** (dialpad/design#513). Round 5 wrote Tidewater's shared-line calls as spec records (#512). This turns them into Beacon's contact-center rows, the same shape Aerolabs's contact centers use, and rebuilds Tidewater's committed data. No view changes in this PR. Beacon has no screen for a contact center's finished calls yet, so the user chose a real History tab as its own ticket, prototyped next.
- **[Write Tidewater contact-center line calls, sessions and engagements as spec records](https://github.com/dialpad/design/pull/512)** (dialpad/design#512). Round 5's calls half planned Tidewater's shared-line calls in a dry run (#510, #511). This slice writes that plan as spec records, beside round 4's staff-line calls. Beacon rows don't change; showing these in Beacon is the next slice. Tidewater's build preview (as of 2026-11-09), before → after: Call 133 → 214, Conversation and ConversationSummary 104 → 185, Participant 272 → 424, ReadPosition 242 → 245 (staff legs only), Session 0 → 78, Engagement 0 → 68, CallJourneyEvent 0 → 169, Company 0 → 1. Every record passes checkCompanyRecords, every call and session ends before the run date, and two builds are byte-identical.
- **[Entry-problem calls as ticket transfers, a partnerships line, box office hours](https://github.com/dialpad/design/pull/511)** (dialpad/design#511). This applies the user's answers to the "three small gaps" review on top of the merged shared-line call plan (#510).
- **[Plan Tidewater shared-line calls in a dry run](https://github.com/dialpad/design/pull/510)** (dialpad/design#510). Round 5 gives Tidewater its shared lines, the numbers a team answers together. This is the first slice of the calls half. It brings in the content pack the user approved on 2026-11-25 and plans the calls in a dry run. Nothing is written yet.
- **[Specify contact-center routing and call outcomes](https://github.com/dialpad/design/pull/503)** (dialpad/design#503). The first slice of contact-center operations. Until now the spec didn't say how a contact center rings its operators, how long callers may wait, or what an operator records when a call ends. Round 5 generates calls on Tidewater's contact centers, so these fields have to exist first. Most centers use a queued mode. The limits are README facts and aren't checked, because agents are role assignments. The planned routing field on the phone line is removed. - **Queue settings, on the contact center:** wrap-up time, longest wait, and a service level (percent answered within a number of seconds). Queue depth, recording, surveys, callback, overflow and alerts stay planned. - **Call outcomes (dispositions):** - The company has one canonical list. A contact center may hold its own additions; the admin permission for that is planned, and so is an office-level list. - A center's addition never re...
- **[Show Tidewater staff calls with sponsors in Beacon](https://github.com/dialpad/design/pull/495)** (dialpad/design#495). Beacon now shows the calls and voicemail between Tidewater's partnership staff and their sponsors that #494 writes as spec records. **One fix that also touches Aerolabs.** When Beacon loaded a voicemail, it set the conversation's last activity to the voicemail's time, even when later calls existed. That sorted the conversation too far back in Recents. It now only moves last activity forward. Aerolabs' data is unchanged. Only how one conversation sorts changes: the default user Talia Tran's conversation with Akira Nakamura, whose voicemail is from Oct 8 with later activity on Nov 5, now sits first in Recents after a reload.
- **[Write Tidewater staff calls with sponsors as spec records](https://github.com/dialpad/design/pull/494)** (dialpad/design#494). Tidewater's spec output now includes the sponsor calls that #493 plans. These are calls between partnership staff and sponsor contacts on each staff member's own direct line. Every record is graded and passes the company record rules from #491.
- **[Plan Tidewater staff calls with sponsors in a dry run](https://github.com/dialpad/design/pull/493)** (dialpad/design#493). This adds the reviewed sponsor and travel call pack to Tidewater's sports-club content, and a planner that turns it into a month of calls between partnership staff and their sponsors on each staff member's own direct line. A dry run prints the plan; it writes no spec records, bundle files or Beacon rows.
- **[DDT-2624, DDT-2635, DDT-2636, DDT-2637 start line, Recents, offline ring, scroll](https://github.com/dialpad/design/pull/490)** (dialpad/design#490). A direct conversation in Beacon now opens with "This is the start of your conversation with X." instead of "This is a private conversation between X and you." A conversation between two people exists before either says anything, so its top reads as a starting point. Reviewing that line turned up four more things, fixed here one commit each:

#### The bigger shift

This was a focused week with 11 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- The contact-center History tab builds on this, and its live review uses Tidewater's outcomes. - **History tab** (its own ticket): each center lists its finished calls, rows that show only what differs, and a detail pane. The mock is with the user. - **Publish:** erase and republish Tidewater with the round 5 calls, on its own command page. - **Beacon slice:** show contact-center queue and workspace calls, the partnerships line's voicemails and transfer legs. It also attaches the four direct-line sponsor voicemail wordings to round 4's calls. - **Publish:** erase and republish Tidewater with sessions and engagements, on its own command page. - Round 5-1c writes the shared-line calls, sessions and engagements as spec records, and places the six sponsor voicemails. - **With the user (small card):** which office main line is the partnerships team inbox, wording for two more entry-problem reasons, and line hours. Until then, the entry-problem call plans only "tickets not showing", and the two partnerships main-line voicemails aren't placed. - **5-1c** writes these calls, sessions and engagements as spec records, and places the voicemails. - Erase and republish Tidewater to the test database with these rows. - Known gap, left for later: Beacon counts a declined call from the other person as unread, but the spec doesn't. No current data has one. - Show these calls and voicemail in Beacon, then republish Tidewater. - Open question: whether answering a later call from the same customer counts as reading an earlier voicemail. - Turn the planned calls into conversation, call and voicemail records, then show them in Beacon and publish them. - Open questions: where travel vendors come from, whether a customer may cancel a call on a staff line, and American spelling in the pack text.

#### Try this

Open the changed Beacon area and compare it with the linked merged PR before using it in a prototype.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Record which operator a missed shared-line call rang, Carry Tidewater call outcomes into Beacon contact-center rows, Load Tidewater contact-center calls and sponsor voicemails into Beacon data, Write Tidewater contact-center line calls, sessions and engagements as spec records, Entry-problem calls as ticket transfers, a partnerships line, box office hours, Plan Tidewater shared-line calls in a dry run, Specify contact-center routing and call outcomes, Show Tidewater staff calls with sponsors in Beacon, Write Tidewater staff calls with sponsors as spec records, Plan Tidewater staff calls with sponsors in a dry run, DDT-2624, DDT-2635, DDT-2636, DDT-2637 start line, Recents, offline ring, scroll.

:::details View November 2026

### Week of 16–22 Nov 2026

7 changes merged into Beacon this week: Remove six functions nothing calls; Grow the Tidewater chat with direct chats and call talk; Coworker calls in direct conversations; Open Tidewater as Mara Kettering; Show Tidewater chat in Beacon from its data model records; Check conversation records and emit Tidewater chat as spec records; Add the Tidewater chat pack, catalog and dry run with recorded Jev choices. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Remove six functions nothing calls](https://github.com/dialpad/design/pull/479)** (dialpad/design#479). Removes six Beacon functions that nothing calls. Four lost their last callers when the test cleanup deleted the specs that used them; one never had a caller. git grep over the whole repo (apps, packages, docs, rules, stories, mocks) finds no other use, no spread of these composables' return values, and no mock that stubs these names.
- **[Grow the Tidewater chat with direct chats and call talk](https://github.com/dialpad/design/pull/471)** (dialpad/design#471). Tidewater, the generated sports club, now has chat that reads like a working club. All wording and reply rhythm come from a committed log of Jev's choices. A build replays that log and refuses to run if any step has no recorded answer, or if Jev judged that no line fits.
- **[Coworker calls in direct conversations](https://github.com/dialpad/design/pull/464)** (dialpad/design#464). Tidewater, the generated sports club, now has phone calls between coworkers. Over its 30 days there are 66 calls: answered, missed and declined, some with a voicemail. Each call sits in the two people's direct conversation, the same place their messages go. Most go to 40 pairs of coworkers in the same office who had not messaged each other; the two direct chats that already held messages get two calls each after their last message. The data model's README now says when a direct conversation exists: any two staff have one before anything happens, and a first message or call only adds its first row. The record checker gains two rules: two people have at most one direct conversation, and a direct conversation has exactly two people.
- **[Open Tidewater as Mara Kettering](https://github.com/dialpad/design/pull/459)** (dialpad/design#459). Beacon now opens Tidewater as Mara Kettering, the event operations manager, so a plain ?company=tidewater lands on someone with chat instead of an empty Inbox. Mara is also a company admin, so the Users and Offices settings pages are there on first open.
- **[Show Tidewater chat in Beacon from its data model records](https://github.com/dialpad/design/pull/457)** (dialpad/design#457). Tidewater's month of internal chat now shows in Beacon. The chat records from the data model become the rows Beacon reads, a check compares those rows with the records, and Tidewater's bundle ships them. Nothing is written to Firestore.
- **[Check conversation records and emit Tidewater chat as spec records](https://github.com/dialpad/design/pull/455)** (dialpad/design#455). Tidewater's planned month of internal chat now becomes data-model records, and the data model checks conversations across records. Nothing is written to Beacon or Firestore yet.
- **[Add the Tidewater chat pack, catalog and dry run with recorded Jev choices](https://github.com/dialpad/design/pull/439)** (dialpad/design#439). Tidewater, the generated sports club, gets its internal chat planned from the reviewed content pack. Nothing is written to Beacon or Firestore yet: this adds the pack, the club's chat catalog, a planner and a dry run that prints what the month of chat would look like. At the bundle's run date the month holds 611 messages. Exact and near duplicates are 0.3% each and the largest opener or closer is 0.5%, inside the engine's limits. Chat stays routine: no escalations in the month.

#### The bigger shift

This was a focused week with 7 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- `originalContent` in `useMessageEdit` is now written but never read; removing it also changes `enterEditMode`'s arguments, so it is left for a separate change. - Publish Tidewater with the new chat (a gated cloud step). - Beacon's empty-start sentence for a direct chat changes in a small follow-up. - Pack growth can tie replies to scenes more closely. Today two scenes in one room can share the same minutes. - Publishing coworker voicemails to the cloud needs a contract change. They are left out of the publication for now and counted as left out, so the reconciliation shows them. - The content pass gives coworker calls sports-club talk with a recap, and longer chat messages. - Known Beacon behaviour, not changed here: when Beacon loads a voicemail, it sets the conversation's joined time to the voicemail's time. - Beacon's empty-start sentence changes in a small follow-up. - Coworker calls in direct chats, then a gated publish of Tidewater to its test database (erase and republish). - Threads, replies and two-person direct chats with real topics come with the pack growth. - Beacon chat rows from these records, then coworker calls in direct chats, then a gated publish to Tidewater. - Before coworker calls: decide when a call's people count as joined (at the call's start or when it is accepted), since the sender check reads a call by its start. - Thread summaries need their own storage key once threads are emitted. - Growing the pack: two-person direct chats with real topics, and threads. - Spec records for this chat and the cross-record checker for conversations. A build fails if any recorded Jev answer is missing. - Beacon chat rows from those records, then coworker calls in direct chats, then a gated publish to Tidewater. - Growing the pack: two-person direct-chat scenes with real topics, more versions of each line, and three small wording fixes that change what Jev sees, so they wait for the next recorded run.

#### Try this

Open the changed Beacon area and compare it with the linked merged PR before using it in a prototype.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Remove six functions nothing calls, Grow the Tidewater chat with direct chats and call talk, Coworker calls in direct conversations, Open Tidewater as Mara Kettering, Show Tidewater chat in Beacon from its data model records, Check conversation records and emit Tidewater chat as spec records, Add the Tidewater chat pack, catalog and dry run with recorded Jev choices.

:::details View November 2026

### Week of 9–15 Nov 2026

16 changes merged into Beacon this week: Move both callbars to callbarkit 3.0.0-next.3; Give the Settings lists one shared table layout with a docked header; Add Groups and Phone Numbers tables to Settings; Give Tidewater regions, department groups and memberships; Name the round checker and row check for every round; Give Tidewater phone numbers, contact centers and customers; Publish a round's rows and spec records one gated step at a time; Offer Tidewater's Firebase twin; Require --company for real publish writes; Publish a named company, including a people-only one; Restore inbox jump to conversation; DDT-2577, DDT-2578 tidy the data model spec and add the Company record; Run the meeting room controls on the callbarkit bar; DDT-2562, DDT-2564 add built-in roles as data and the cancelled-call pointer; Add Tidewater Gulls, a people-only company from the spec; Adopt callbarkit 3.0.0-next.2 in the call bar. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Move both callbars to callbarkit 3.0.0-next.3](https://github.com/dialpad/design/pull/430)** (dialpad/design#430). Moves Beacon's call bar and meeting bar to callbarkit 3.0.0-next.3, the version released today.
- **[Give the Settings lists one shared table layout with a docked header](https://github.com/dialpad/design/pull/429)** (dialpad/design#429). All five Settings lists (Users, Offices, Coaching Teams, Groups and Phone Numbers) now share one layout. The title, the filter strip and the column header stay docked together as one block, each list scrolls once, rows are 56 px tall, and the table sits in the page with no bordered box.
- **[Add Groups and Phone Numbers tables to Settings](https://github.com/dialpad/design/pull/416)** (dialpad/design#416). Settings &gt; Groups and Settings &gt; Phone Numbers were placeholders. They are now read-only tables in the style of the Users list. Groups lists every group with its handle, type (Department, Coaching team, Skill routing, Contact center), how many people are in it now, its supervisors and its office. Phone Numbers lists every company number, formatted the way Beacon formats numbers elsewhere, with its label, type, who or what it belongs to (a person, a contact center, an office main line, or unassigned), office and status.
- **[Give Tidewater regions, department groups and memberships](https://github.com/dialpad/design/pull/418)** (dialpad/design#418). The sports-club test company (Tidewater) gets its groups, generated from the data-model spec: two regions, the 12 departments as groups, a membership for everyone in a department (department leads as supervisors, players in no group), and one new person, the game-presentation producer. Adding the producer changes nobody else: every existing person, customer and phone number keeps its name and number. The producer reports to the VP of arena operations and has a number from a neighbouring area code, because the local fictional number ranges are full.
- **[Name the round checker and row check for every round](https://github.com/dialpad/design/pull/413)** (dialpad/design#413). Renames the spec package's record checker and the mock engine's Beacon row check so their names cover every round, not only people. checkPeopleRecords is now checkCompanyRecords (with CompanyRecordRule, CompanyRecordFinding and the README section "Checking company records"), and peopleRowCheck.ts is now roundRowCheck.ts (with BeaconRoundRows and checkRoundRows). The output label "People rules" reads "Company record rules". Names only: no behavior or test logic changes.
- **[Give Tidewater phone numbers, contact centers and customers](https://github.com/dialpad/design/pull/407)** (dialpad/design#407). Tidewater Gulls, the fictional company built from the prototype data model, now has phone numbers, three contact centers and 600 customers. They are spec records, graded in the build like the people round. A temporary converter (the shim) writes the rows Beacon reads today, and the row check fails the build if the rows and the records differ in any way. Every person gets a direct number, players and part-time staff included. The build fails if anyone has none. A person's number now lives only on its channel, not in their contact info.
- **[Publish a round's rows and spec records one gated step at a time](https://github.com/dialpad/design/pull/406)** (dialpad/design#406). Adds pnpm round:publish, one command per step for publishing a generated company to the generated-companies database: check, plan, erase, provision, rows, records, verify. It also adds a store for spec records under companies/{id}/specRecords/{Kind}/records/{id}. Each record carries a reserved _store.run key and is written only under a promoted run from the approved bundle. How a real write is gated:
- **[Offer Tidewater's Firebase twin](https://github.com/dialpad/design/pull/398)** (dialpad/design#398). Beacon's company picker now offers Tidewater's Firebase copy, next to Aerolabs's. Opening ?company=firebase:tidewater loads the fictional sports club from the shared generated-companies database instead of the bundled files. The publishing runbook says so in one sentence.
- **[Require --company for real publish writes](https://github.com/dialpad/design/pull/397)** (dialpad/design#397). The generated-company commands take --company &lt;key&gt; and default it to aerolabs. Someone publishing another company's world who forgets the flag, for example pnpm firebase:generated:run --real --apply while working on Tidewater, would target Aerolabs. The drift and source-revision checks would probably refuse it, but they were not built as a guard for this. A real write now has to name its company, even --company aerolabs. Without it the command stops with Name the company: add --company &lt;key&gt; (for example --company aerolabs) and writes nothing.
- **[Publish a named company, including a people-only one](https://github.com/dialpad/design/pull/396)** (dialpad/design#396). The generated-company commands could only publish Aerolabs. A company with no message or call history, such as Tidewater, could not build a publication at all. This PR lets the commands take a company and builds a publication for a company that has people but no history.
- **[Restore inbox jump to conversation](https://github.com/dialpad/design/pull/393)** (dialpad/design#393). Restore **Inbox → ••• → Jump to conversation** for calls whose conversation ID differs from the contact ID. Validated locally: - Beacon lint, including app and test type checks: passed. - Production build: passed. - Focused navigation and contact-helper tests: 8 passed. - Formatting and diff checks: passed. - Manual browser testing: navigation works.
- **[DDT-2577, DDT-2578 tidy the data model spec and add the Company record](https://github.com/dialpad/design/pull/394)** (dialpad/design#394). Four reviews of the prototype data model spec found decisions that were never written into it, one unread-count bug, names that meant two things, and tests that checked the checker instead of the spec. This fixes all of it while nothing outside the package reads the spec. It also delivers DDT-2578, the Company record and the planned-list additions. No new rule: each change is a decided item, a bug fix, a rename or a test cut.
- **[Run the meeting room controls on the callbarkit bar](https://github.com/dialpad/design/pull/384)** (dialpad/design#384). The meeting room's footer was a Mic button, a Camera button and a Leave button, built by hand. It had no room for the tools a meeting needs and looked unlike the call bar, which already runs on callbarkit. This PR puts the room on the same kit bar, laid out like the uc_client meeting bar:
- **[DDT-2562, DDT-2564 add built-in roles as data and the cancelled-call pointer](https://github.com/dialpad/design/pull/380)** (dialpad/design#380). Every company has two built-in roles, Company admin and Member, but nothing in the data model package said what they are. Beacon's generator kept its own copy with fixed ids and permission keys, and the next generator would have needed another. Separately, a caller who hangs up before a call connects had no way to see that call on their sidebar list row: the shared conversation summary skips cancelled calls on purpose, so the row could not show it. The built-in roles now live once in the package, and the spec requires a system role to match one of them. ReadPosition gets an optional private lastCancelledCall for the caller's own row.
- **[Add Tidewater Gulls, a people-only company from the spec](https://github.com/dialpad/design/pull/378)** (dialpad/design#378). Beacon's mock companies grew one entity at a time, so the same idea carries different names on different records. The data model spec fixes the vocabulary, but no company was made from it yet. People come first because everything else refers to them. This PR adds Tidewater Gulls, a fictional basketball club, as the first company made from the spec. It has offices and people only: 4 offices, 132 staff in 12 departments and 26 players. It has no conversations, calls, contact centers or billing yet. The mock engine makes its records in the spec's shape and grades them. A temporary converter then turns them into the rows Beacon reads today, and the build checks those rows against the records before writing anything.
- **[Adopt callbarkit 3.0.0-next.2 in the call bar](https://github.com/dialpad/design/pull/376)** (dialpad/design#376). Beacon's call bar runs on callbarkit 3.0.0-next.1 and carries its own copies of things the kit did not have: a keypad, a directive that copies the bar's mode onto menus, and a jsdom layout helper. next.2 ships all three. Using them exposed three problems. The keypad was clipped at the kit's 210px menu height and changed size as its digits shrank. Keypad in the More menu opened as a submenu instead of swapping into the bar. And when the bar got narrow, the contact area's number and timer row painted under the AI button. This PR moves Beacon to next.2 and deletes the copies the kit now covers.

#### The bigger shift

This was a focused week with 16 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- Open choice: Mute stays not always-present, so it can move into More when space is tight. The kit supports making it always present. This changes which buttons go into More. - Behaviour change: under 640px wide the caller now opens the call-journey popover (before, it was a plain layout). - Follow-ups, not in this PR: the kit's migration tool rewrote a class constructor in a Beacon spec into `function Object() { [native code] }` (a kit fix is needed); Beacon still carries 42 `--dt-callbar-color-*` properties the kit dropped before next.2 (dead since #376, a cleanup PR); the call bar device menu has no jsdom test because the popover does not open there, so it was checked live. - `test:warning-budget` flaked once on an unrelated spec (`useMeetingInvitation.indexeddb`) and passed on rerun. - Real filters can replace the placeholder strip one list at a time. The sports club's 12 department groups appear on the Groups page once its groups work lands. Phone numbers move to the shared Dialtone formatter when that is released. After merge, Tidewater is erased and republished to the test database, with a yes for each step. A follow-up adds publishing of Beacon's group rows. The Settings Groups table (a separate PR) lists the 12 departments once both are merged. Round 2 (groups) builds on these names. - After both PRs merge: publish round 1 from main, one approved write at a time. - Before round 2: rename the people-named checker and row check, which now cover numbers, contact centers and customers. - For the calls round: Beacon matches an incoming number only against contacts' own phones, so it would not find a staff member by their direct number. - Beacon's Contacts page and the contact-center Agents tab are placeholders, so customers and agents are reached by direct link for now. - DDT-2594 adds phone numbers, contact centers and customers. Then the round's real run happens from main, one approved write at a time, using the decision-page template in `docs/round-publish-decision-page.template.json`. - Before the message-history rounds, the tree count used by `plan` and `erase` must look only where subcollections exist (noted in the runbook). - Try it live: sign in with a Dialpad Google account when asked, then check that the offices and people match the bundled Tidewater. - If Tidewater is ever erased to be republished, Beacon refuses its Firebase entry until the publish finishes. - The ticket stays open until this live check is done. - Confirm hosted CI passes. - Confirm the posted Beacon preview URL uses `beacon.dialpad.design/pr-preview-&lt;PR-number&gt;/`. - In the deployed preview, select an Inbox call and verify **Jump to conversation** opens the correct contact’s conversation.

#### Try this

From `apps/beacon`, run `pnpm exec vitest run mock-engine/cli/generatedCompanyRealWrite.node.spec.ts`. Expect 7 passing tests and no network call.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Move both callbars to callbarkit 3.0.0-next.3, Give the Settings lists one shared table layout with a docked header, Add Groups and Phone Numbers tables to Settings, Give Tidewater regions, department groups and memberships, Name the round checker and row check for every round, Give Tidewater phone numbers, contact centers and customers, Publish a round's rows and spec records one gated step at a time, Offer Tidewater's Firebase twin, Require --company for real publish writes, Publish a named company, including a people-only one, Restore inbox jump to conversation, DDT-2577, DDT-2578 tidy the data model spec and add the Company record, Run the meeting room controls on the callbarkit bar, DDT-2562, DDT-2564 add built-in roles as data and the cancelled-call pointer, Add Tidewater Gulls, a people-only company from the spec, Adopt callbarkit 3.0.0-next.2 in the call bar.

:::details View November 2026

### Week of 2–8 Nov 2026

17 changes merged into Beacon this week: Add @here and @channel group mentions to channels; Rebuild the Aerolabs bundle at a pinned clock and retire the customer text owner; Add --as-of to mock:world and mark alert-event and integration tables as kept, empty; Add customer texts to generated Aerolabs contact centers; Filter Inbox mentions by projection counts and seed voicemail avatars from the caller; Read offices live from Firestore through the existing controller; Add scores, sentiment and notes to generated contact-center calls; Show mentions older than the loaded feed window and land Jump to latest at the bottom; Add a legacy-capture audit that lists legacy seed documents the generator lacks; Offer Mark thread read on the Inbox thread detail; Perf(world-engine, beacon): DDT-2404 cut the 30-day Aerolabs build from 27 to under 2 minutes with identical output; Match the conversation header avatar size to the feed avatar; Keep the call bar clear of the sidebar and composer; Show archived state on the channel profile and fold archive notices; Hide archived channels from the sidebar; Replace the legacy calling bar with callbarkit; Let channel members archive and org admins manage public channels. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Add @here and @channel group mentions to channels](https://github.com/dialpad/design/pull/355)** (dialpad/design#355). A channel on its default notification level only badges people for messages that mention them by name, so there is no way to get a whole channel's attention without naming every member. Muted channels are worse: nothing short of a personal mention reaches them. This PR adds @here and @channel to channels. @channel reaches every active member except the sender. @here reaches active members whose contact status is active or busy at send time. A reached member gets the @ badge and an Inbox row, and a popup, sound or browser notification unless they muted the conversation or thread explicitly or have global mute on. A channel can restrict who may use the tokens. A sender without permission can still send, but the token is stored as inert, notifies nobody, and renders dashed and disabled for everyone.
- **[Rebuild the Aerolabs bundle at a pinned clock and retire the customer text owner](https://github.com/dialpad/design/pull/359)** (dialpad/design#359). The committed Aerolabs mock bundle predates the customer text conversations and call scores added in earlier DDT-2213 slices, and the legacy-capture audit still carried an owner entry for contactCenters/*/messages that excused the family from capture. PR #357 added --as-of, so the bundle can now be rebuilt reproducibly. This PR rebuilds apps/beacon/data/aerolabs (93 files) and its data/registry.json entry at 2026-11-06T05:00:00.000Z (New York local midnight), removes the owner entry because the family is now captured, and recounts the corpus pins against the new bundle.
- **[Add --as-of to mock:world and mark alert-event and integration tables as kept, empty](https://github.com/dialpad/design/pull/357)** (dialpad/design#357). The mock-world parity census listed the contact-center alert-event and integration tables as owed generator work (contact-center-enrichment, missing_owned, owner DDT-2213). Nothing in Beacon seeds, writes or reads either table, and no product surface needs them, so the row sent people looking for work with no consumer. Separately, pnpm mock:world always builds at the real clock, so a rebuilt Aerolabs bundle cannot be reproduced: two builds made at different times end at different times and differ. The census now records the two tables as kept, empty and not generated, and build and generate accept --as-of to pin the command clock.
- **[Add customer texts to generated Aerolabs contact centers](https://github.com/dialpad/design/pull/352)** (dialpad/design#352). Generated Aerolabs worlds had only internal chat. Customer texts to contact centers were missing from generated data, so the 30 texts in the legacy seed had no generated replacement. Traveler Care customers also had no chats with staff at all (0 of 21), so those centers could not text. mock:world now produces customer texts through the existing chat planner. A company declares a texting setting (campaigns with approved sender numbers), centers opt in, and an agent-to-customer chat in a text-enabled center becomes a text: an sms conversation with delivery fields, a 160-character body cap, and a per-day link row to the center.
- **[Filter Inbox mentions by projection counts and seed voicemail avatars from the caller](https://github.com/dialpad/design/pull/348)** (dialpad/design#348). The Inbox Mentions filter kept any row whose latest message text contained @. An email address matched, and a row with an unread mention that was not its latest message was hidden. Separately, a voicemail conversation showed the wrong avatar color in the Inbox header and no large avatar in the intro, because both looked the contact up from the row instead of the voicemail caller. This PR filters on the read-attention projection's mention counts and resolves a voicemail's contact from its caller.
- **[Read offices live from Firestore through the existing controller](https://github.com/dialpad/design/pull/346)** (dialpad/design#346). A Firebase company in Beacon showed the same bundled offices as the plain company, so nothing proved that Beacon can read a real table from Firestore and show it on screen. The live-data work needs that proof before other tables move over. The browser cache label also still followed the bundle fingerprint, not the snapshot the data came from. This PR reads the offices table live for a Firebase company. The sign-in gate keeps its gateway, a lazy service follows the active snapshot's offices and writes them into the browser table, and the existing office controller shows them with no component change. A bundled company never loads any of it. A failed or empty read keeps the last rows, and DevTools says why.
- **[Add scores, sentiment and notes to generated contact-center calls](https://github.com/dialpad/design/pull/347)** (dialpad/design#347). Generated Aerolabs contact-center calls had no CSAT, no sentiment and no disposition notes, although Beacon's Call already has csat, sentiment and disposition_notes. mock:world now writes all three, with scores that agree with each call's planned outcome. Not in this PR: the checked-in data/aerolabs bundle is not regenerated, so the audit reports it as predating scoring until a rebuilt world is published. Customer SMS rows and the contact-center alert-event and integration rows are also not included.
- **[Show mentions older than the loaded feed window and land Jump to latest at the bottom](https://github.com/dialpad/design/pull/343)** (dialpad/design#343). Open a channel far from where you last read it and the Feed pill can say there are no mentions while an unread @mention sits above the loaded messages. The loaded window cannot place the read cursor, so its counts are unknown, and the Feed turned unknown into zero. "Jump to latest" also only scrolled to the first unread message, so a user returning to a channel after months could not skip the stale history and read the newest page. This PR takes the pill counts from the shared durable attention summary when the loaded window cannot prove them, and makes each pill action load what it points at. "Jump to latest" loads the newest page and lands at the bottom. The mention and first-unread pills load around their target when it is older than the loaded rows. The Feed and the Inbox conversation detail share one implementation. The ticket's two other reading-side leftovers are included.
- **[Add a legacy-capture audit that lists legacy seed documents the generator lacks](https://github.com/dialpad/design/pull/339)** (dialpad/design#339). The legacy seed tree (apps/beacon/src/data) can only be deleted once the generated Aerolabs bundle carries everything in it. Nothing measured that. The count of missing documents came from a one-off comparison by file name, so "all captured" was a claim, not a number. pnpm mock:audit legacy-capture replaces the claim with a count. It reads the seed tree, the generated bundle and the source-family ledger, and writes nothing. Each legacy family is captured, replaced, empty, not_needed or uncaptured. An uncaptured family needs an owner in legacyCaptureOwners.ts, or the command exits 1. Zero uncaptured is the gate for deleting the legacy data files.
- **[Offer Mark thread read on the Inbox thread detail](https://github.com/dialpad/design/pull/337)** (dialpad/design#337). The Inbox thread detail never offered Mark thread read or Mark thread unread on the thread's first message, although the Threads view does. The Inbox item dropped the viewer's subscription, and nothing passed the thread's unread state or the two menu events through the feed list, so the menu item that already exists stayed hidden. The first message's menu now offers one of the two actions to a subscribed viewer: Mark thread read while the thread has unread replies, Mark thread unread once it is read. It writes through the same useThreadReadActions as the Threads view, so the change shows at once, rolls back with a message on failure, and syncs across tabs.
- **[Perf(world-engine, beacon): DDT-2404 cut the 30-day Aerolabs build from 27 to under 2 minutes with identical output](https://github.com/dialpad/design/pull/335)** (dialpad/design#335). Building 30 days of Aerolabs history took about 27 minutes, and each day cost more than the last. Planning checked every draft already placed for every candidate message option, and built every candidate even when it could not win. That made rebuilds and appends too slow to iterate on. This PR removes the repeated work without changing any choice the planner makes. On one machine the 30-day build now takes about 100 seconds and a one-day append about 15. The generated files are byte-for-byte the same as before: 162 of 162 for the 30-day build and 163 of 163 for the one-day and three-day appends.
- **[Match the conversation header avatar size to the feed avatar](https://github.com/dialpad/design/pull/334)** (dialpad/design#334). The avatar for a person in the conversation header was always 32px, while the same person's avatar in the feed grew with density: 32px compact, 40px default, 48px comfortable. At the default and comfortable densities the header avatar was smaller than the feed avatar it stands for. The feed row, the feed header and the Inbox detail header now read one size from useConversationAvatarSize(), so they match at every density. The feed header's icon box grows with the avatar, so the header stays the same height (78px at each density).
- **[Keep the call bar clear of the sidebar and composer](https://github.com/dialpad/design/pull/332)** (dialpad/design#332). Since the callbarkit swap, the in-call bar floats over the whole window. It covers the left rail's bottom controls, the sidebar's last conversations and the composer, and it sits off-center because its 100%-width container leaves the kit's capped bar left-aligned. During a call, parts of the app are unreachable. The bar now sits centered, 64px in from each side and 16px above the bottom. While it is open, the home left sidebar and each composer at the bottom of the window pad their bottom edge by the bar's height, so nothing sits under it, and the padding eases in and out with the bar. A feed that was at the bottom stays there.
- **[Show archived state on the channel profile and fold archive notices](https://github.com/dialpad/design/pull/331)** (dialpad/design#331). An archived channel's profile looked like an active one: the same hash or lock icon, and nothing saying who archived it or when. In the feed, every join, archive and reactivate notice was its own row, so archiving and unarchiving a channel a few minutes after joining it stacked three rows of system text. The profile header now shows an archive icon labeled "Archived channel" and an "Archived by &lt;name&gt; on &lt;date&gt;" line next to "Created by". A reactivated channel goes back to its normal icon and shows "Reactivated by &lt;name&gt; on &lt;date&gt;" until it is archived again. A missing or unknown actor reads "Unknown". Archive and reactivate notices fold into a join, leave, archive or reactivate notice posted within 15 minutes, through the write-time path joins and leaves already use, so the example from the dev app reads "joined and archived #travel-advisory-updates. Talia then reactivated the channe...
- **[Hide archived channels from the sidebar](https://github.com/dialpad/design/pull/327)** (dialpad/design#327). Archiving a channel never touched the sidebar. An archived channel stayed starred, in a custom group or under Channels, and was still there after the user navigated away. The sidebar now skips archived channels when it draws. Archive and Unarchive write no sidebar rows, every member's sidebar changes, and a reactivated channel returns to the group that stored it, or to Channels when that group no longer exists.
- **[Replace the legacy calling bar with callbarkit](https://github.com/dialpad/design/pull/325)** (dialpad/design#325). Beacon's legacy calling bar was built by hand: its own control buttons, overflow measuring, More menu and popovers. It broke below 640px, where the bar became a stacked card with no controls. Between about 640px and 1000px it lost the More button, so controls that did not fit could not be reached. No control had an accessible state: no aria-pressed, no toolbar role, no name on the bar. Maintaining that code meant re-solving what @dialpad/callbarkit already does. This PR replaces the legacy renderer (the one used when the unifiedCallbar flag is off) with @dialpad/callbarkit 3.0.0-next.1. The unified renderer, the incoming-call card and the voicemail card are unchanged.
- **[Let channel members archive and org admins manage public channels](https://github.com/dialpad/design/pull/319)** (dialpad/design#319). Archiving was gated on the delete permission, which defaults to channel admins, so an ordinary member could not archive a channel. Channel settings controlled only posting, and a company, office or super admin could not manage a public channel they were not in without joining it by hand. This PR gives archiving its own permission, turns Channel settings into one choice, and lets those three org roles act on any public channel by joining it as part of the action.

#### The bigger shift

This was a focused week with 17 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

No follow-on work was explicitly announced in this week's merged Beacon changes.

#### Try this

From `apps/beacon`, run `pnpm dev:beacon`, open `#random` with `?dev=true`, type `@h` and pick `here`, then send. Expect a purple mention with no user card. Open DevTools, Notification generator, and press "Generate 1 `@channel` mention". Expect new `@` badges and Inbox rows for the other members.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Add @here and @channel group mentions to channels, Rebuild the Aerolabs bundle at a pinned clock and retire the customer text owner, Add --as-of to mock:world and mark alert-event and integration tables as kept, empty, Add customer texts to generated Aerolabs contact centers, Filter Inbox mentions by projection counts and seed voicemail avatars from the caller, Read offices live from Firestore through the existing controller, Add scores, sentiment and notes to generated contact-center calls, Show mentions older than the loaded feed window and land Jump to latest at the bottom, Add a legacy-capture audit that lists legacy seed documents the generator lacks, Offer Mark thread read on the Inbox thread detail, Perf(world-engine, beacon): DDT-2404 cut the 30-day Aerolabs build from 27 to under 2 minutes with identical output, Match the conversation header avatar size to the feed avatar, Keep the call bar clear of the sidebar and composer, Show archived state on the channel profile and fold archive notices, Hide archived channels from the sidebar, Replace the legacy calling bar with callbarkit, Let channel members archive and org admins manage public channels.

:::details View November 2026

### Week of 26 Oct–1 Nov 2026

6 changes merged into Beacon this week: Add read-only rules and indexes for the companies database; Measure a function that keeps one sidebar row per person per conversation; Add one shared hovercard for contacts, groups and channels; Sign in to Firebase before a published company opens from the DevTools picker; DDT-2482, DDT-2483 open customer history to the groups that deal with them; Keep Jira keys out of comments and doc prose. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Add read-only rules and indexes for the companies database](https://github.com/dialpad/design/pull/315)** (dialpad/design#315). The live companies database needs its own Security Rules and indexes before anything writes real company data to it. The only draft was a trial rules file that only the specs used. This PR replaces it with the rules file that deploys. The rules are read-only. A person is found through their access member document. A private conversation is visible only to the people on its own member list, so company admins, customer support and super admins read no private conversation they are not on. Staff (super admin and customer support) come from one global platformStaff record and read public conversations in every company. Message totals go to company admins and super admins, and contact permission records go to every active member of the company. Everything else is denied and every write is refused. No server writer exists yet, so every client is refused until one is built.
- **[Measure a function that keeps one sidebar row per person per conversation](https://github.com/dialpad/design/pull/307)** (dialpad/design#307). The sidebar has to show which conversations have something unread without querying each one. Nobody had measured whether a server function can keep that answer current fast enough, or how a channel with thousands of members avoids writing one row per member. This adds a Firestore-triggered function. When a tester message is created, it moves a small "newest message" row for each member of the conversation. In a large conversation it moves one shared document instead. I deployed it by hand to the real generated-companies database, measured it against throwaway probe- companies, and deleted it. The function, the code that measures it, and the results are in this PR.
- **[Add one shared hovercard for contacts, groups and channels](https://github.com/dialpad/design/pull/295)** (dialpad/design#295). The contact hovercard was a separate Dialtone popover per trigger. It opened only from a name or avatar, offered no way to message or call from it, and disappeared as the pointer moved between sidebar rows. Groups and channels had no hovercard at all, and starting a meeting with a person meant leaving the page. This PR replaces it with one card mounted in the app shell. Sidebar rows are hover targets as a whole, the card moves between rows without closing, and it summarizes a contact, a group or a channel. From the card you can call, start a meeting, or message in place.
- **[Sign in to Firebase before a published company opens from the DevTools picker](https://github.com/dialpad/design/pull/294)** (dialpad/design#294). Beacon only reads company data that ships inside the app. A company published to Firebase had no way into the normal app, and nothing checked that the person opening it is allowed to. This PR adds that first step: pick a published company, sign in with Google, and see which Firebase session Beacon opened. The data on screen is still the bundled copy of the company. Reading it from Firebase is separate work.
- **[DDT-2482, DDT-2483 open customer history to the groups that deal with them](https://github.com/dialpad/design/pull/287)** (dialpad/design#287). Beacon's database rules only showed a customer's history to the person who owned it, or to everyone when a company-wide sharing setting was on. A customer who spoke to billing and later to sales was stored as two unrelated copies, so a sales rep could not see what billing had already told them. Now a member of a contact center that has dealt with a customer sees that customer's whole history across every contact center. Someone in none of those groups sees none of it. Private messages between staff stay private, and so do a rep's own calls and voicemails. The company-wide sharing setting is gone. Removing someone from a group takes effect on their next read.
- **[Keep Jira keys out of comments and doc prose](https://github.com/dialpad/design/pull/283)** (dialpad/design#283). Beacon's comment rules, reviewer packets and audit policies told authors to add a Jira key to TODOs and comments. Keys kept piling up in code and docs, readers without Jira access could not follow them, and nothing checked new ones. About 70 doc lines carried a key. This PR changes what authors and reviewers are told, adds a check for keys on added lines, and removes the keys from doc prose without dropping the facts beside them. Keys in existing source comments stay; later comment-audit runs handle them one area at a time. Schema version history and the census table rows in seed-family-parity.md keep their keys by design.

#### The bigger shift

This was a focused week with 6 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

Wait for the four composite indexes to show `READY`: `gcloud firestore indexes composite list --database=companies --project dp-ux-engineering`. A query that needs one fails with `failed-precondition` until then. Before publishing from this branch to the real database, erase and republish the Aerolabs company in `dp-ux-engineering`. Customer record ids changed, so the old ones conflict.

#### Try this

From `apps/beacon`, run `pnpm firebase:rules:test`. It starts the local emulator only, and every `firebase-rules` spec should pass.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Add read-only rules and indexes for the companies database, Measure a function that keeps one sidebar row per person per conversation, Add one shared hovercard for contacts, groups and channels, Sign in to Firebase before a published company opens from the DevTools picker, DDT-2482, DDT-2483 open customer history to the groups that deal with them, Keep Jira keys out of comments and doc prose.

:::details View October 2026

### Week of 19–25 Oct 2026

11 changes merged into Beacon this week: Write the generator store to the real database, open reads to Dialpad accounts; Write each run's company bundle to Firestore and pull it back to generate; Show normalized direct profile details; Model the conversation list, message paging and generator store in Firestore; Add the Dialpad Copilot entry point and panel behind a flag; Make the generated-company data root configurable; Keep the build run date when appending company history; Connect a real GitHub app and sync its events into Beacon; Add the apps entity, read-only app conversations, and a protected Agents & apps sidebar group; Plan each append day from its own local day; Select append intervals as [start, end). The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Write the generator store to the real database, open reads to Dialpad accounts](https://github.com/dialpad/design/pull/276)** (dialpad/design#276). The generator's saved copy of a company bundle (the generator store) was never written to the real generated-companies database, so nothing had shown that a store of about 128 MB writes, reads back and cleans up there. Reading a generated company also needed a per-person member record that someone had to create by hand, and Aerolabs had to be wiped and republished because its history no longer matched the bundle. A wipe has no backup, so each of these needed a check before it and evidence after it. This PR turns the real store write on and adds those checks. The real database now holds Aerolabs as run run-0f0974818bab8d63595e0944. The store (143 chunks, 163 files) took 92.4 s to write, against a probe prediction of 92.0 s. pull --real returns it identical to the bundle, and a Dialpad account with no member record read the company with no failed read.
- **[Write each run's company bundle to Firestore and pull it back to generate](https://github.com/dialpad/design/pull/267)** (dialpad/design#267). Generating more days of a company starts from the previous bundle, and that bundle is 160 MB of JSON tracked in git under apps/beacon/data. Moving it out of git needs somewhere the generator can read it from. The Firestore model already had a codec for a stored bundle, but nothing wrote one, read one or said which one was current. This PR makes each published run keep its bundle in Firestore and adds a command that turns the active run's bundle back into a folder the generator can append to. It writes to the emulator only. Beacon does not read any of it, and data/ stays the source until it is untracked.
- **[Show normalized direct profile details](https://github.com/dialpad/design/pull/264)** (dialpad/design#264). Direct-contact profiles only read the Contact record, so employee profiles omitted company-owned titles, offices, timezones, and assigned phone numbers. Populated profiles appeared incomplete even though Beacon already had the information. This PR composes the existing normalized records without copying fields back onto Contact.
- **[Model the conversation list, message paging and generator store in Firestore](https://github.com/dialpad/design/pull/263)** (dialpad/design#263). The generated company bundles are 160 MB of JSON in git, and the Firestore model that will replace them could not yet serve what Beacon reads. A conversation list cost one conversation read per row and carried no title, route or preview inputs. Messages could not be paged back through equal timestamps. The generator had nowhere to keep its own copy of a bundle. The publication also dropped call and contact fields Beacon reads, and left customer ids in the participants of customer conversations. This PR extends the existing @dialpad/world-firestore model so Beacon can list conversations with one query, page a conversation's history, and keep the generator's bundle server-only. It writes to the emulator only, and nothing in Beacon reads any of it yet.
- **[Add the Dialpad Copilot entry point and panel behind a flag](https://github.com/dialpad/design/pull/234)** (dialpad/design#234). Dialpad Copilot has no place in Beacon yet, so the V1 designs (entry point, empty state, conversation content types, composer states, @mention) can't be reviewed in the real product shell. This adds them behind the new dialpadCopilot experiment flag (off by default) with mocked responses, so design and PM can try the flow in Beacon before any backend exists.
- **[Make the generated-company data root configurable](https://github.com/dialpad/design/pull/254)** (dialpad/design#254). The generated company bundles live in apps/beacon/data, and every tool that reads or writes them assumes that folder. That blocks moving the bundles out of git, which this PR starts to prepare for. BEACON_WORLD_DATA_ROOT now names the folder. Unset or empty, nothing changes. When set, the variable moves the generator (mock:world), the Firestore and publication commands, mock:world:release, the Vite dev server, the pnpm build copy and the corpus specs to that folder. One plain-JavaScript rule, mock-engine/cli/worldDataRoot.js, decides the folder, so the native Node scripts and the TypeScript code agree. The data stays in git; this PR does not move it.
- **[Keep the build run date when appending company history](https://github.com/dialpad/design/pull/252)** (dialpad/design#252). Appending days to a generated company gave the world a new run date (asOf) every time, the end of the day being added. Rows stamped with that date then came out different from what the build stored. The relationship affinity edges have no timestamp key for the merge to filter on, so all 1,909 Aerolabs edges were rewritten on every append. The other rows stamped with the run date stayed the same only because of how the interval boundary works. The append now uses the bundle's stored history.bootstrapEnd as the run date. The communication window still moves with each appended day, so the days are planned as before. A build is unchanged.
- **[Connect a real GitHub app and sync its events into Beacon](https://github.com/dialpad/design/pull/243)** (dialpad/design#243). Apps in Beacon only existed as seeded data, so nothing a real service did could reach a user. This PR connects a real one end to end: a user connects GitHub from Beacon, and GitHub activity from the repositories they choose shows up as messages in that app's conversation. It stacks on the apps entity and read-only app conversations from DDT-2427.
- **[Add the apps entity, read-only app conversations, and a protected Agents & apps sidebar group](https://github.com/dialpad/design/pull/242)** (dialpad/design#242). Beacon had no model for an app (an agent or integration) that talks to a user. Anything an app produced would have had to pose as a person's message in a channel or DM, with no way to stop a user from replying into it or to find it in one place. This PR adds apps as a first-class entity and gives each one a conversation only that app can write to. Users see these conversations in a protected "Agents & apps" sidebar group and as App rows in the Inbox.
- **[Plan each append day from its own local day](https://github.com/dialpad/design/pull/246)** (dialpad/design#246). An append planned every missing local day over a re-planned 30-day trailing window and kept only the new interval's rows. On Aerolabs that cost about 15 minutes per interval. The two-day append through 2026-10-14 took about 31 minutes and then failed with message thread parent references unknown id, so no further append worked from the published bundle. Each day is now planned over its own local day, from the counters, group sessions and content usage the earlier days left. The same two-interval preview takes 53 s and passes the bundle audit. A six-day run takes 127 s. No stored message changes.
- **[Select append intervals as [start, end)](https://github.com/dialpad/design/pull/239)** (dialpad/design#239). An append selected each interval's rows with (start, end], but the planner plans [start, end). A row stamped exactly at local midnight belongs to the day it starts, so the previous day's candidate never holds it and the append skipped it. Seven day-only Aerolabs windows held seven such messages, and the stored build has twelve. A reply to a skipped message is left pointing at a parent that is not in the bundle. This PR selects [start, end). The Firestore incremental publisher has to agree, or the fix moves the failure: after a run that stops at local midnight (--through), the next bundle holds the row at that instant, but the publisher sent a row only when effectiveAt &gt; cutoff and digested rows with effectiveAt &lt;= cutoff. The row was not sent, and the drift check refused the bundle as changed history. The cutoff is now an exclusive end there too.

#### The bigger shift

This was a focused week with 11 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- Erase or discard an already loaded real company before its first load with this model. Calls and conversations now publish different history content, so republishing would conflict. - Deploy the new index and the `chunks.payload` exemption (`pnpm firebase:rules:deploy:generated-companies`, then wait for `READY`) before the list runs against a real database. The emulator does not enforce indexes. - Deploy `connect-api` with its runtime service account before Settings &gt; Apps can connect outside local development.

#### Try this

From `apps/beacon`, run `pnpm firebase:rules:test`. Expect 13 files and 160 tests to pass, including the Dialpad tester specs and the gateway-versus-rules agreement table.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Write the generator store to the real database, open reads to Dialpad accounts, Write each run's company bundle to Firestore and pull it back to generate, Show normalized direct profile details, Model the conversation list, message paging and generator store in Firestore, Add the Dialpad Copilot entry point and panel behind a flag, Make the generated-company data root configurable, Keep the build run date when appending company history, Connect a real GitHub app and sync its events into Beacon, Add the apps entity, read-only app conversations, and a protected Agents & apps sidebar group, Plan each append day from its own local day, Select append intervals as [start, end).

:::details View October 2026

### Week of 12–18 Oct 2026

6 changes merged into Beacon this week: Keep stored conversations when appending Aerolabs history; Show copy result in devtools flags tooltip; Support relative world release URLs; Re-project the support rows after an append instead of merging them by date; Show shared thread links as a read-only preview, never an access grant; Continue the planner's ids when appending days to a generated company. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Keep stored conversations when appending Aerolabs history](https://github.com/dialpad/design/pull/222)** (dialpad/design#222). An append to the Aerolabs bundle rewrote conversations that were already published. The real-database incremental run then refused the new bundle: "the history in this bundle up to 2026-10-13T18:47:47.584Z is not the history that was published". mergeCompanyHistoryInterval replaced a stored conversation row with the candidate's row, and the candidate is rebuilt from the planning window. Eight continuing conversations (six direct, two channel) came back with a different created_at and source_episode_ids, which changes the history digest the run checks. This PR keeps a stored conversation exactly as it was and adds only conversations the bundle did not hold. The same append (2026-10-13T18:47Z to 2026-10-14T03:40Z) then published incrementally.
- **[Show copy result in devtools flags tooltip](https://github.com/dialpad/design/pull/180)** (dialpad/design#180). The "Copy all flags link" button in the DevTools Feature Flags panel is icon-only, so its tooltip is the only place the copy result shows. The tooltip only checked for success, so when the clipboard write failed it still read "Copy URL with all enabled flags" and the failure was invisible. Screen readers heard nothing in either case. This PR gives the tooltip a text for each state, announces the result to screen readers, and keeps each result up for its full time.
- **[Support relative world release URLs](https://github.com/dialpad/design/pull/216)** (dialpad/design#216). beacon.dialpad.design could not load remote company data because the deployed release root pointed at beacon-test.dialpad.design. That turned IAP-protected reads into cross-origin requests and stopped Beacon during bootstrap. This change allows /world-releases/ to resolve against the active page origin, so both Beacon hostnames use their own browser authorization boundary.
- **[Re-project the support rows after an append instead of merging them by date](https://github.com/dialpad/design/pull/215)** (dialpad/design#215). Once appends stopped reusing stored message ids (DDT-2402), a full mock:world append on the synthetic fixture still failed the bundle audit. The merge keeps a candidate row when its date falls inside the new interval, but the per-user support rows (conversation subscriptions, read states, thread read states, notifications, sidebar groups) are functions of the whole merged history. Thread read states carry no date, so the merge kept every row of the re-planned window: after a 46-day append, 109 of 115 rows pointed at thread parents the merge had dropped. Notifications and read cursors drifted for the same reason, and the audit did not judge them. This PR re-projects the support rows from the merged messages, conversations, contacts and calls after each interval, with the projection a build uses, instead of merging them by date. Re-projecting the committed Aerolabs (76 documents) and Ca...
- **[Show shared thread links as a read-only preview, never an access grant](https://github.com/dialpad/design/pull/209)** (dialpad/design#209). Opening a shared thread link loaded the thread for anyone who had the link. It worked the same way for a private channel, a group or someone else's DM. A non-member of a public channel got the full panel, including reply, reactions and edit. Opening a private channel's feed by slug showed its title, Join notice and sidebar entry, so a visitor could tell it existed. Each thread scope now gets one access decision, and every thread view and the feed route share the same access rules: - A public-channel non-member sees a read-only preview. - A private conversation shows nothing and is handled exactly like a slug that does not exist. - Losing access while viewing replaces the content in place.
- **[Continue the planner's ids when appending days to a generated company](https://github.com/dialpad/design/pull/210)** (dialpad/design#210). Appending days to a generated company (pnpm mock:world --company &lt;key&gt; --through &lt;day&gt;) failed at the overwrite guard. generate re-plans the trailing 30 days and restarts the planner's per-family id counters, so the new messages reuse the ids of stored ones. The guard from DDT-2366 correctly refuses, which is why a one-day append to the committed Aerolabs bundle stopped with "would overwrite 111 existing messages by reusing their ids". This PR stores the planner's ending counters, its Contact transitions and a planner version in the manifest history (history.planningHistory) and feeds them back to the planner on the next append. New ids continue the stored ones, so no stored message is rewritten.

#### The bigger shift

This was a focused week with 6 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- After merge, set the GitHub Actions repository variable `VITE_WORLD_RELEASE_ROOT_URL` to `/world-releases/` and redeploy Beacon. - Smoke-test remote company-world startup through both production aliases. A normal PR preview does not exercise the remote-release configuration.

#### Try this

From `apps/beacon`, run `pnpm exec vitest run --project node mock-engine/cli/companyWorldHistory.node.spec.ts`. All tests pass, including "never replaces a stored conversation with the candidate rebuilt from the planning window".

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Keep stored conversations when appending Aerolabs history, Show copy result in devtools flags tooltip, Support relative world release URLs, Re-project the support rows after an append instead of merging them by date, Show shared thread links as a read-only preview, never an access grant, Continue the planner's ids when appending days to a generated company.

:::details View October 2026

### Week of 5–11 Oct 2026

9 changes merged into Beacon this week: Add mark all as read to Threads; Keep thread replies, notifications, and read state in sync; Refuse to overwrite existing messages when days are appended to a generated company; Recount read-state unread counts from the merged messages when days are appended; Publish only what is new in later generated-company runs and refuse drift in older history; Move Beacon read state to the unified read-attention model; Publish generated companies to the generated-companies database with one idempotent run; Measure generated companies on a real database and deploy their indexes; Preserve live replies and read progression. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Add mark all as read to Threads](https://github.com/dialpad/design/pull/182)** (dialpad/design#182). Threads had no way to clear the complete subscribed-thread set. People had to handle unread threads individually, and acting only on the loaded page would miss threads hidden by filters, pagination, or mute state. This PR adds a thread-only **Mark all as read** action to the /threads header. It updates the current view immediately, commits every eligible subscribed thread in one transaction, and converges Inbox, badges, and other open contexts without changing ordinary conversation read state.
- **[Keep thread replies, notifications, and read state in sync](https://github.com/dialpad/design/pull/179)** (dialpad/design#179). Thread behavior in Beacon was inconsistent in five ways: - A user could not control whether they follow a thread. - A thread mute and a channel mute silenced a thread together, so a thread set to "all replies" could not override a muted channel. - A reply appeared only after its write finished. - A reply synced from another tab reloaded the open thread, which dropped pending replies and the scroll position. - A deleted reply still counted and came back after a reload. This PR makes 👀 the subscription switch, resolves notification settings most-specific first, and applies replies, edits and deletes in place.
- **[Refuse to overwrite existing messages when days are appended to a generated company](https://github.com/dialpad/design/pull/171)** (dialpad/design#171). pnpm mock:world generate can silently overwrite messages that are already in a stored bundle. A message id is derived from its interaction and a run id. An append re-plans a trailing window using only the sessions before it, so in a continuing conversation it can regenerate an id that an existing message holds, with different text, sender and time. The merge replaces rows by id, so the old message is gone and anything that pointed at it (notifications, read states, thread parents) now points at the wrong one. On the synthetic company-one fixture, 6 of the 133 original messages were changed or lost after two appends on the commit before DDT-2237. The bundle audit added in DDT-2237 only notices when a notification is left pointing at a replaced message ("resolves 0 index sources"), so most of it passed.
- **[Recount read-state unread counts from the merged messages when days are appended](https://github.com/dialpad/design/pull/170)** (dialpad/design#170). Since DDT-2237 added the bundle audit, a second pnpm mock:world generate on a stored bundle fails with read state unread_count N disagrees with last_read_at (expected M). A read state's unread_count is the number of main-feed messages from other people after its last_read_at. Each append plans only its own window, so a count it carried was partial, and a read state whose last_read_at lies before the window was not carried at all and kept the count from before the append. Counts ended up off by one in both directions. This PR recounts every read state from the merged messages after each interval is merged, using the same counting helper the audit uses.
- **[Publish only what is new in later generated-company runs and refuse drift in older history](https://github.com/dialpad/design/pull/163)** (dialpad/design#163). After #160, every pnpm firebase:generated:run staged the whole company and compared every stored history document, about 30,800 reads to add one day, growing with the history. The run also had no way to tell that the history it was not resending had changed since it was published. This PR makes a run send only what is new since the company's generated-through cutoff, and refuses to run when the older history in the bundle is not the history that was published. The first run still sends everything.
- **[Move Beacon read state to the unified read-attention model](https://github.com/dialpad/design/pull/166)** (dialpad/design#166). Beacon tracked read state twice. Conversations kept the legacy last_read_message_id / last_read_timestamp fields on memberships, while threads, the Inbox and notifications each derived unread state their own way. The views disagreed: - Rows flashed read and then unread on load. - The Inbox badge read 99+ while rows showed a handful of unread messages. - Thread replies notified people who didn't follow the thread. - Every plain channel message created a notification. This PR removes the legacy fields and compatibility code and makes one cursor model the only source of truth: - Each conversation membership has read_through_index_item_id. - Threads have independent read states and an explicit subscription. - One shared attention summary is primed before first paint and drives every count surface.
- **[Publish generated companies to the generated-companies database with one idempotent run](https://github.com/dialpad/design/pull/160)** (dialpad/design#160). After #151 and #154, publishing a generated company to Firestore meant running provision, publish and promote by hand. Nothing checked that the composite indexes existed before a run became active. The run id was typed, so a retry could publish twice. No record said who ran it or how it went. A publish that stopped part-way could exit with code 0. The only real database was data-engine-spike, which is not meant to be the final home of this data. This PR adds pnpm firebase:generated:run, which publishes a company as one run and refuses to promote it unless every check passes. It also moves the generated-company tooling to a new generated-companies database. The first real publish to that database is below.
- **[Measure generated companies on a real database and deploy their indexes](https://github.com/dialpad/design/pull/154)** (dialpad/design#154). #151 proves the access rules in the emulator, but the emulator does not enforce composite indexes, bill the reads rules make, or show real latency. Until something runs against a real database, DDT-1899 cannot be told which indexes the gateway needs, what opening the app costs, or whether the model holds on Firestore. This PR measures the model in the emulator and on the real data-engine-spike database, derives the composite indexes from the gateway's own queries, and deploys them. The real run published all of Aerolabs, read 72 people through the deployed rules and indexes with no failed read, and was erased afterward.
- **[Preserve live replies and read progression](https://github.com/dialpad/design/pull/152)** (dialpad/design#152). Two edge cases remained after #150: This follow-up stages failed direct transforms behind the existing pending-reply recovery path. It also resumes read advancement only when classification coverage proves the cursor is known, preserving fail-closed behavior across unclassified gaps.

#### The bigger shift

This was a focused week with 9 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

No follow-on work was explicitly announced in this week's merged Beacon changes.

#### Try this

Open `/threads` with unread subscribed threads, click **Mark all as read**, and verify the label stays visible while the double-check icon becomes a loader, then the unread rows and badges clear.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Add mark all as read to Threads, Keep thread replies, notifications, and read state in sync, Refuse to overwrite existing messages when days are appended to a generated company, Recount read-state unread counts from the merged messages when days are appended, Publish only what is new in later generated-company runs and refuse drift in older history, Move Beacon read state to the unified read-attention model, Publish generated companies to the generated-companies database with one idempotent run, Measure generated companies on a real database and deploy their indexes, Preserve live replies and read progression.

:::details View October 2026

### Week of 28 Sep–4 Oct 2026

8 changes merged into Beacon this week: Secure generated companies with Firestore rules and a sharing policy; Open threads at the first unread reply; Promote generated companies and read them through a browser gateway; Stage generated companies in the Firestore emulator; Add durable per-user thread read state; Add the Aerolabs source adapter and publication preview; Add generated-company publication contract and recording target; Consolidate world-contract and world-core as @dialpad/world-engine. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Secure generated companies with Firestore rules and a sharing policy](https://github.com/dialpad/design/pull/151)** (dialpad/design#151). #149 reads a promoted generated company through a browser gateway, but the emulator runs with open rules. Company isolation, who may read a person's own interactions, and who a sandbox message is attributed to were claims the proof made about itself. Until a rules file enforces them, the model is not shown to be safe for more than one reader. This PR adds Security Rules for the companies/ tree and specs that run against them. A member sees what their person may see, an admin tester can act as a person in a generated company, and the gateway and the proof run unchanged under the rules. The rules live in Beacon's firebase/firestore.data-engine-spike.rules, next to the tenants/ rules, because a database has one rules file.
- **[Open threads at the first unread reply](https://github.com/dialpad/design/pull/150)** (dialpad/design#150). Long threads opened without centering the first unread reply, so people could land at the wrong point and lose the boundary between read and unread replies. This PR uses the durable thread read cursor to load and position a bounded reply window without treating panel mount as a read action.
- **[Promote generated companies and read them through a browser gateway](https://github.com/dialpad/design/pull/149)** (dialpad/design#149). #145 stages and validates a generated company in the Firestore emulator, but nothing can make a run active, undo it, or read it back. Until something does, there is no evidence that the model serves a company with bounded reads instead of downloading the whole corpus. This PR adds the missing half. A validated run becomes active in one transaction, the browser gateway reads a promoted company with bounded queries, and a member can write a sandbox message as a persona that a second member then sees. Everything runs against the emulator only.
- **[Stage generated companies in the Firestore emulator](https://github.com/dialpad/design/pull/145)** (dialpad/design#145). Beacon, Studio and any other apps/* need one shared place to read a generated company's data, and the publication contract from gates 1 and 2 had no target to write it to. Without one, nothing can show that a publication survives a partial write, a repeat run or a bad record before the data is promoted for readers. This PR adds that target for the emulator. A new sibling package, @dialpad/world-firestore, owns the Firestore document model and an emulator-only staging target. Beacon gets three commands to provision, publish and discard a generated company. Staging never activates anything: reference records go under the run's own snapshot, history is written once in place, and the company control document is never changed. Promotion, rollback and the client gateway are gate 4.
- **[Add durable per-user thread read state](https://github.com/dialpad/design/pull/140)** (dialpad/design#140). Thread read state followed the conversation's read watermark, so a thread had no position of its own. Reading a channel marked every thread in it read, the Threads Unread filter had nothing per-thread to project from, and an Inbox thread row could only show zero or one unread reply. This PR gives each user a durable cursor per thread and makes Global Threads and the Inbox read from the same projection. Marking a thread read or unread now moves only that thread, and the screen updates before the write finishes.
- **[Add the Aerolabs source adapter and publication preview](https://github.com/dialpad/design/pull/139)** (dialpad/design#139). Gate 1 defined the generated-company publication contract, but nothing turned a real company into those records. The contract had never met real data, so there was no way to see what a publish would lose, duplicate, or expose. This PR adds an Aerolabs adapter under apps/beacon/mock-engine that reads the published bundle and builds canonical records for every source family except companies, which waits for the Firestore target. pnpm mock:publication:preview reports each family, the records built from it, the fields dropped and why, and a 77-record proof slice. On the real bundle it builds 34,865 records with no issues, and both the slice and the full build validate against the contract.
- **[Add generated-company publication contract and recording target](https://github.com/dialpad/design/pull/137)** (dialpad/design#137). Generated company data has no defined path into a database. The mock world engine produces records, but nothing states what a publishable record looks like, which references must resolve, or how a run is replaced or undone. The planned Firestore writer would otherwise have to invent those rules, and a bad run could replace a good one. This PR adds that contract to @dialpad/world-engine and an in-memory target in Beacon that follows it. No Firebase SDK, emulator, or IndexedDB code is involved, and no Beacon runtime uses the target yet.
- **[Consolidate world-contract and world-core as @dialpad/world-engine](https://github.com/dialpad/design/pull/136)** (dialpad/design#136). The mock world engine was split across two workspace packages: @dialpad/world-contract, which held two release-contract modules and one test suite, and @dialpad/world-core, which held the deterministic planner, corpus, CLI support, and about 440 files in total. Beacon and Studio had to understand two package identities, each with its own manifest, config, and CI workflow. DDT-1894 is about to add a Firestore publication contract and source adapters on top of that boundary, so the split needed to go first. This PR merges both into one package, @dialpad/world-engine, with contract, core, corpus, cli, and testing areas and a single CI workflow.

#### The bigger shift

This was a focused week with 8 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

No follow-on work was explicitly announced in this week's merged Beacon changes.

#### Try this

From `apps/beacon`, run `pnpm firebase:rules:test` (needs Java 21) and expect 8 files and 102 passing tests.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Secure generated companies with Firestore rules and a sharing policy, Open threads at the first unread reply, Promote generated companies and read them through a browser gateway, Stage generated companies in the Firestore emulator, Add durable per-user thread read state, Add the Aerolabs source adapter and publication preview, Add generated-company publication contract and recording target, Consolidate world-contract and world-core as @dialpad/world-engine.

:::details View September 2026

### Week of 21–27 Sep 2026

6 changes merged into Beacon this week: Extract portable world core package; Migrate conversation read attention to a shared surface; Publish versioned world releases; Isolate generated world runtime contract; Add Firestore live message proof; Add Firebase live access foundation. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Extract portable world core package](https://github.com/dialpad/design/pull/134)** (dialpad/design#134). Beacon's portable company-world planning and reviewed corpus lived inside apps/beacon/mock-engine, which tied reusable generation code to Beacon aliases and left package-only changes without their own validation boundary. This PR creates the private @dialpad/world-core workspace package and moves the portable core and corpus into it. Beacon keeps command composition, projection, filesystem, and runtime concerns while consuming the package's supported entry points.
- **[Migrate conversation read attention to a shared surface](https://github.com/dialpad/design/pull/130)** (dialpad/design#130). Conversation read state was split across Feed, Inbox, sidebar, membership, and notification paths. That let passive navigation mark conversations read, incomplete windows appear as zero unread, and delayed cross-tab events overwrite newer intent. This PR moves those surfaces onto one authoritative read-attention projection backed by durable membership revisions and IndexedDB state.
- **[Publish versioned world releases](https://github.com/dialpad/design/pull/131)** (dialpad/design#131). Generated company-world data currently grows alongside the Beacon source tree, increasing repository and bootstrap costs. This PR adds a verified immutable-release path so Beacon can load a selected remote world while retaining static data until deployment configuration is complete.
- **[Isolate generated world runtime contract](https://github.com/dialpad/design/pull/129)** (dialpad/design#129). Beacon currently loads generated company data through browser-runtime imports from the mock engine. That keeps the app tied to generator internals and prevents a neutral data-delivery boundary. This PR moves the browser-facing contract into Beacon and uses @dialpad/world-contract only for generic release semantics.
- **[Add Firestore live message proof](https://github.com/dialpad/design/pull/127)** (dialpad/design#127). Beacon needs a way to prove a real, tenant-scoped message exchange without loading its generated-data world or rebuilding IndexedDB. This adds an isolated live-mode proof for that path. **Pre-flight:** $pr-prep is Ready at 36b51fd689ee36bc32093698e8b0da4e9da007ca. corepack pnpm lint, corepack pnpm test (623 files; 5,828 passed; 6 skipped), and corepack pnpm firebase:rules:test (8 passed) succeeded. corepack pnpm build passed before the test-only follow-up commit.
- **[Add Firebase live access foundation](https://github.com/dialpad/design/pull/125)** (dialpad/design#125). Beacon had no isolated way to verify Firebase identity without starting its local demo-data runtime. That made it impossible to test the approved Firebase setup without also opening Beacon data. This PR adds a dedicated ?mode=live authentication screen and a default-deny Firestore membership boundary for the named data-engine-spike database.

#### The bigger shift

This was a focused week with 6 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

After merge, configure the four Beacon world-release deployment variables and validate the first GCS/CDN publication. After production deployment, complete the documented GCP runbook: confirm the named database, deploy the reviewed rules, provision two existing Firebase UIDs, verify cross-profile delivery and reload persistence, then verify a different tenant is denied. - After approval, deploy the reviewed rules with `pnpm firebase:rules:deploy:data-engine-spike`. - Provision active membership documents through protected server-side tooling before granting future Beacon data access.

#### Try this

Run `pnpm --filter @dialpad/world-core lint`, `pnpm --filter @dialpad/world-core type-check`, and `pnpm --filter @dialpad/world-core test`; verify all package gates pass.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Extract portable world core package, Migrate conversation read attention to a shared surface, Publish versioned world releases, Isolate generated world runtime contract, Add Firestore live message proof, Add Firebase live access foundation.

:::details View September 2026

### Week of 14–20 Sep 2026

2 changes merged into Beacon this week: Enable sidebar devtools on dialpad.design production environment; AI Receptionist analytics overview. The details below come directly from the merged monorepo PRs.

#### What actually changed

- **[Enable sidebar devtools on dialpad.design production environment](https://github.com/dialpad/design/pull/122)** (dialpad/design#122). Shift+Cmd+Click on the Dialpad logo (and the ?dev=true URL param) updated the DevTools store and the URL, but the docked DevTools panel never rendered on any remote Beacon deploy in this repository. isDevToolsEnvironmentEnabled() (apps/beacon/src/config/devToolsEnvironment.ts) only treated a build as dev-tools-eligible when the hostname contained github, preview, or staging. Both Beacon's PR previews and its main deploy are actually served from beacon-test.dialpad.design (a GCS bucket via the Cloud Run proxy) — a hostname that matched none of those substrings, so the check silently returned false on every remote build. That gated out the entire docked-sidebar path (the dynamic @/plugins/devTools import in normal-main.ts, and App.vue's own devToolsOpen computed), while TopBar.vue's click handler has no environment check and kept flipping the store/URL regardless — hence "URL changes, n...
- **[AI Receptionist analytics overview](https://github.com/dialpad/design/pull/107)** (dialpad/design#107). This merged change migrates Beacon PR #907 (DP-203387) into the Design monorepo without product changes. The AI Receptionist Overview brings core conversation, containment, and handle-time metrics into one view, with trends, skill-specific cards, a containment breakdown, and a transfer-destination donut. It also supports clear zero-data states, a multichannel-only Digital handle time metric, and clearer outcome language and export feedback in History.

#### The bigger shift

This was a focused week with 2 merged Beacon changes. No broader pattern is claimed beyond those source records.

#### Where things are still messy

No unresolved issue was explicitly documented in this week's merged Beacon changes.

#### What's coming next

- Once this PR's preview deploys, sign in with an `@dialpad.com` account and Shift+Cmd+Click the Dialpad logo on the preview — confirm the docked DevTools panel actually opens. This is the live confirmation that wasn't possible locally.

#### Try this

Open a receptionist with all three skills configured and confirm the metric cards wrap evenly without a full-width orphan card.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- A migration is reported as a migration, not as a new product release.

#### One thing to remember

The week's Beacon record is Enable sidebar devtools on dialpad.design production environment, AI Receptionist analytics overview.

:::details View September 2026

### Week of 7–13 Sep 2026

Converge read attention across tabs was the only change merged into Beacon this week. Read-position and unread changes could remain stale in another Beacon tab for the same user and company. That left Inbox badges, notifications, and conversation state out of sync until refresh. This adds a scoped read-attention synchronization path between same-browser tabs while keeping IndexedDB mutations authoritative.

#### What actually changed

- **[Converge read attention across tabs](https://github.com/dialpad/design/pull/114)** (`dialpad/design#114`). Read, notification, and mark-unread changes now synchronize between tabs for the same user and company. Inbox badges and conversation state no longer need a refresh to catch up.

#### The bigger shift

This was a focused week with one merged Beacon change. No broader product pattern is claimed beyond that source record.

#### Where things are still messy

The synchronization is scoped to tabs in the same browser, user, and company. IndexedDB remains authoritative. This is not a claim of cross-device synchronization.

#### What's coming next

No follow-on work was explicitly announced in the merged PR.

#### Try this

Open the same user and company in two browser tabs. In one tab, mark a conversation's last message unread. Confirm the other tab updates its unread state and count without a refresh.

#### Quick notes

- Source: merged commits and pull requests touching `apps/beacon` in `dialpad/design`.
- Window: Monday 00:00 through Sunday 23:59 UTC.
- The PR includes scope isolation, stale-event rejection, teardown, persistence tests, and cross-tab coverage.

#### One thing to remember

Read and unread state now converges across same-browser Beacon tabs for the same user and company.

:::details View September 2026

### Week of 31 Aug–6 Sep 2026

This was a quiet week. The main thing happening is that Josh is continuing to fill out the Contact Center and Receptionist features with more granular controls. If you're working on either of those flows, there are new pieces available to you now. The call interface got restructured under the hood, which shouldn't break anything but worth knowing if you're deep in calling UI. Everything else is incremental improvements to existing features.

#### What actually changed

**Contact Center queue filtering by scope** lets you filter queues by specific parameters now. That gives you more control when you're designing multiple queue configurations.

**Contact Center detail navigation** added dedicated views for agents, queues, history, and individual contact center details. The navigation structure got updated to support these.

**Air appointment bookable hours editor** is new. You can now configure booking windows directly in the Receptionist Appointment and Lead Capture views through an hours editor component and provider picker.

**Call interface components got consolidated**. ActiveCallControls, CallbarOverlays, and AdaptiveCallSurface replace the old scattered implementations. If you're working with call surfaces, reach out to Josh on how this affects your patterns.

#### The bigger shift

Josh is systematically making Contact Center and Receptionist features more configurable. Instead of building fixed flows, he's adding editors and pickers that let you customize queues, hours, voices, and routing. This means designers get more control but also more responsibility to test different configurations.

#### Where things are still messy

The call interface restructuring is done, but if you're using older call component patterns, check with Josh about migration. The AI Assistant panel in conversations is live but still getting refined.

#### What's coming next

More Contact Center detail views are probably coming. The pattern suggests Josh will keep adding granular controls for things like individual queue settings and agent configurations.

#### Try this

If you're building a receptionist flow, test the new hours editor in an Appointment view. Set different availability windows and see how it feels. The provider picker should make it easier to scope which staff members are available when.

#### Quick notes

- The meeting room video grid got redesigned with individual participant cards. Check the new interaction patterns if you're working on video conferencing UI.
- The AI Assistant panel now lives in the right sidebar during contact conversations. It has chat, insights, and composer features.
- Generated call content is now end-to-end functional in Beacon. You can test the full pipeline and give Josh feedback.

#### One thing to remember

More configurable doesn't always mean clearer—test your receptionist and contact center designs with real availability windows and queue settings to catch friction early.

:::details View August 2026

### Week of 24–30 Aug 2026

This week was big for receptionist and contact center workflows. The voice picker now supports 12 options with a dedicated modal to preview and switch voices across the entire setup flow. Contact Center queues got scoped filtering so you can organize by specific parameters. The call interface got a structural cleanup with unified components (ActiveCallControls, CallbarOverlays, AdaptiveCallSurface) that replace scattered implementations. Meeting rooms now display participants in organized card components with individual controls instead of the old panel structure. The AI Assistant panel landed in conversation sidebars with chat, insights, and composer features. And the generated call content pipeline is now fully testable end to end in Beacon. If you're designing receptionist flows, contact center views, or meeting interfaces, there's meaningful ground to cover this week.

#### What actually changed

**Voice Picker Widget and Voice Step** now support 12 voices instead of fewer. A new Change Voice Modal lets you preview voices and switch between them. This works across receptionist setup, preview panel, settings, tools, routing, appointment, knowledge, and lead capture views.

**Contact Center queue filtering** uses scope parameters to organize and filter queues. You get more granular control when working with multiple queue configurations.

**Generated call content** is now fully end to end. You can test the complete pipeline in Beacon and see how generated content displays across different contexts.

**Call interface components** were consolidated. ActiveCallControls, CallbarOverlays, and AdaptiveCallSurface replace the previous scattered implementations for incoming and active call views.

**Contact Center detail navigation** added dedicated views for agents, queues, history, and individual contact center details. Navigation and feature flag infrastructure were updated.

**Air appointment bookable hours editor** lets you configure booking windows through a new hours editor component and provider picker in Receptionist Appointment and Lead Capture views.

**Meeting room participant cards and video grid** redesigned. Participants now display in organized card components with individual action controls. Mic and video button states were refined.

**AI Assistant panel** (AiAssistantPanelV2.vue) added to the right sidebar when viewing contact conversations. Includes chat, insights, composer, call summaries, citations, and conversation history management.

#### The bigger shift

Contact Center and receptionist tools are becoming more configurable and granular. Instead of single global behaviors, you're getting scoped filtering, detailed navigation views, and customizable time windows. The calling and meeting interfaces simplified their underlying structure while expanding what you can do with them. The pattern is consolidation underneath, flexibility on top.

#### Where things are still messy

The call interface restructuring is clean in theory but Josh should clarify how existing design patterns map to ActiveCallControls and AdaptiveCallSurface. The hours editor for appointments is new and integration guidance would help. AI Assistant panel is live but conversation history management and citation behavior might need refinement as you test it.

#### What's coming next

Expect more granular filtering and scoping across Contact Center (team views, skill-based routing). The meeting room changes suggest participant management features are coming next. The AI Assistant panel will likely expand into other conversation contexts.

#### Try this

Build a receptionist flow and test all 12 voices back to back using the Change Voice Modal. You'll immediately feel which ones work for different business types. Do this before committing to any voice in a design handoff.

#### Quick notes

- Reach out to Josh if you need guidance on call component changes or hours editor integration
- The read attention cursor contract for conversations tracks read position — check with Josh if you're designing conversation UI
- Meeting room participant cards have individual action controls now, not grouped controls

#### One thing to remember

The structure underneath Beacon is getting simpler, but the things you can configure are getting more specific.

:::details View August 2026

### Week of 17–23 Aug 2026

This was a solid week for Contact Center and AI features. The queue filtering update makes it faster to work with multiple configurations. Call content generation is now working end to end, so if you're designing around summaries and insights, you can test the full flow. There's also a new AI Assistant panel in the right sidebar when you view contact conversations, which gives you a dedicated space to preview AI-assisted features in context. The meeting room redesign reorganized how participant cards and video controls work. And the AI Receptionist got voice testing built in, so you can now test how different greetings and voices sound during setup. Nothing here is a breaking change, but if you're working on call-related components, Contact Center flows, or receptionist features, check with Josh about the structural changes before you start.

#### What actually changed

Contact Center queue filtering now supports scoped parameters, letting you isolate queue data without digging through everything. The incoming and active call views share a common foundation now, with adaptive styling for flexible layouts. Contact Center detail navigation has dedicated views for agents, queues, history, and individual details. The Air appointment hours editor component is live, so you can configure and edit bookable hours through the receptionist appointment and lead capture views. Meeting room participant cards are redesigned with improved layout and actions, plus video controls for mic, camera, and background blur are reorganized. AI Assistant panel (AiAssistantPanelV2.vue) is now in the right sidebar for contact conversations with chat, insights, and composer capabilities. AI Receptionist setup now includes voice testing, GreetingStep, ReceptionistIdentityHeader, and ReceptionistNameEditor components.

#### The bigger shift

The architecture is moving toward consolidation. Call surfaces are unifying under a common foundation. Contact Center is moving from department-based views to a navigation structure. AI features are getting their own dedicated panels and spaces rather than being scattered through the interface. It feels like Beacon is making room for these systems to grow without cluttering the existing layouts.

#### Where things are still messy

Call surface consolidation is fresh, so the component hierarchy might shift as it settles. If you're building on call components, verify the new structure with Josh before you commit to a pattern.

#### What's coming next

Expect more Contact Center detail views to mature. The hours configuration work suggests appointment booking features are expanding. The AI Assistant panel probably signals more AI-powered sidebars coming to other areas of the product.

#### Try this

If you're designing a receptionist flow, open up the new voice testing feature in the AI Receptionist section and test a few different greeting variations. It's a good way to see how the new setup components work together before you start building your own flows around them.

#### Quick notes

- Read state tracking in conversations now uses a cursor system. Check useReadState and useReadTracking if you're building read indicators.
- Group message histories are fully working in the generated world.
- Cache layer got refactored across multiple sections. If loading feels different, flag it with Josh.

#### One thing to remember

The Contact Center navigation structure changed from department-based to detail-based, so audit any designs you built around the old Voice and Digital CC views.

:::details View August 2026

### Week of 10–16 Aug 2026

This week was focused on AI features and conversation infrastructure. Two big pieces landed: the AI Assistant panel now lives in the right sidebar of contact conversations, giving you call summaries and a compose interface without leaving the chat. Meanwhile, the AI Receptionist got a major usability upgrade with a capabilities preview and voice testing built into the setup flow. Behind the scenes, we fixed how conversations track who's read what (cursor tracking per person), improved how group message histories render in test environments, and optimized the cache layer that powers all the AI-generated content across Contacts and Conversations. If you're designing around AI-assisted workflows or testing multi-person conversation states, this week unlocked better tools for both.

#### What actually changed
- **AI Assistant panel (AiAssistantPanelV2.vue)** now appears in the right sidebar during contact conversations. It includes chat, insights, a composer for drafting messages, call summaries, and a mention menu.
- **AI Receptionist setup** now shows a capabilities preview before you deploy, includes voice testing controls inline, and uses horizontal navigation across all the setup steps instead of the previous layout.
- **Read attention cursor tracking** — conversations now track read state per person with a cursor system. The read attention projection and cursor controller manage this across the UI.
- **Group message histories** now fully render in generated-world test environments, and the Content section handles conformance selection correctly.
- **Cache layer optimization** for AI prose generation across Contacts, Conversations, Contact Center, and other data-heavy sections. Faster retrieval, same visual experience.
- **Company world switching** — designers can now toggle between isolated company environments, with a new failure state (CompanyWorldBootFailure.vue) for incomplete transitions. The Salesforce panel, activity pages, and boot sequences all support this.

#### The bigger shift
The pattern this week is AI-first interfaces. Beacon is moving toward embedding AI assistance directly into the conversations and workflows designers are already using, rather than treating it as a separate tool. The receptionist preview and voice testing also signal that before you ship something, you should be able to see and hear how it behaves.

#### Where things are still messy
Company world switching works, but edge cases during transitions can still fail. If you hit CompanyWorldBootFailure, reach out to Josh. Group message histories are working in generated-world environments, but real-world behavior may still have gaps.

#### What's coming next
Expect more refinement around multi-person conversation states and read indicators. The cursor tracking system is the foundation for showing who's looking at what in real time. The AI Assistant panel will likely grow more integrations as people use it.

#### Try this
Open a contact conversation in Beacon and look for the AI Assistant panel on the right. Try mentioning someone in the composer using the mention menu. It's faster than typing their full name, and the citations will help track who said what.

#### Quick notes
- If you need guidance on the new AI Receptionist layout, Josh has context on the reasoning.
- useCompanySelection hook now works with legacy access paths if you need that fallback.
- Direct conversation creation in the Inbox is now more stable — user membership data stays in sync.

#### One thing to remember
You can now test how your AI-assisted features actually behave before deployment, whether that's through the receptionist preview or the new conversation read tracking.

:::details View August 2026

### Week of 3–9 Aug 2026

The big move this week was under the hood. Josh refactored the cache layer to handle memory more efficiently across eight major sections of Beacon (Artifacts, Bookmarks, Contact Center, Contacts, Conversations, IVR Sessions, Power Dialer Campaigns, and Workflow Runs). In plain terms: data loads faster and switching between sections should feel snappier. There were also a few fixes to company selection workflows for users hitting legacy access patterns, and the Inbox now creates direct conversations more reliably so you don't end up with partial data hanging around. The legal services content pack is now available if you're designing around that domain. Nothing here should break your current work, but if you notice anything loading weirdly or company switching acting odd, flag it to Josh.

#### What actually changed
- **Cache layer modernized.** Eight sections now use better memory management. Faster loads and switches.
- **useCompanySelection hook fixed.** Legacy company access workflows now work properly.
- **Direct conversation creation is atomic.** Either the conversation saves completely or not at all. No partial sync problems.
- **Company world switching improved.** Better failure handling and boot seeding when you change isolated company environments.
- **Receptionist flows simplified.** Conversation creation and chat panel logic in the AI receptionist interface is leaner.
- **Legal services content pack available.** New library resources for legal domain designs.
- **Company contact planning sources added.** Better organization in Contacts.

#### The bigger shift
The pattern across this week is stability work. Josh is tightening up the places where data could get stuck or partial. The cache refactor, atomic conversation creation, and improved company switching all point to the same direction: fewer edge cases where the app gets into a weird state. This is the kind of work that doesn't feel like much until something that was broken suddenly isn't.

#### Where things are still messy
None of this week's changes are flagged as incomplete, but Josh wants you to report if you see unexpected behavior in the eight sections touched by the cache refactor or in company switching. Those are the areas most likely to surprise you.

#### What's coming next
More work on conversation and data handling patterns. The push toward atomic operations and better state management suggests Josh is building the foundation for more complex conversation flows, probably around the AI receptionist and multi-company workflows.

#### Try this
Load up a company context in Beacon, switch to a different isolated company world, and switch back. It should be seamless now. If you hit any lag or see data not refresh properly, you've found something worth reporting.

#### Quick notes
- v2026.8.6 is the latest stable release as of August 4.
- The Salesforce panel and activity views got new boot seeding logic with the company switching update.
- Reach out to Josh directly if the legal services pack needs context for your designs.

#### One thing to remember
The cache refactor touches eight major sections, so if something feels off in any of them, it's worth checking in with Josh.

:::details View August 2026

### Week of 27–2 Aug 2026

Josh shipped eight updates this week, mostly fixing reliability issues and streamlining flows that were getting in the way. Direct conversations in the Inbox now create without getting stuck in partial states. The AI receptionist setup got simpler across appointment, knowledge, lead capture, and routing steps. The app's cold start is fixed. Channel creation works again. If you've been testing any of these areas in the last few weeks and hit friction, try again now — most of it should feel smoother. The bigger theme is stability and simplification rather than new capabilities, which means fewer surprises when you're building.

#### What actually changed

- **Direct conversation atomicity** in directConversationPersistence.ts ensures conversations save completely or not at all, no partial states.
- **Isolated company worlds switching** lets you move between separate company environments in Beacon, with a new CompanyWorldBootFailure.vue handling edge cases.
- **AI receptionist configuration** across appointment, knowledge, lead capture, and routing steps got streamlined logic and refactored preview and deployment modals.
- **Company contact planning sources** now show in the Contacts section so you can see context. Legal services content pack added with templates for that industry.
- **Callbar and inbox components** refactored for cleaner message composition, active call controls, and conversation threading.
- **App cold start** behavior restored to expected performance.
- **Channel creation modal** form submission fixed after a recent lifecycle break.

#### The bigger shift

The pattern across these changes is reducing friction in flows that should be fast or invisible. Direct conversations, channel creation, app startup, and receptionist setup all had something blocking them or making them feel sluggish. This week was about clearing those obstacles.

#### Where things are still messy

AI receptionist conversation handling had refinements to compose handlers and contact operations, but Josh flagged to reach out if you see anything unexpected. Company world switching is new, so edge cases might still surface. Nothing is broken, but these areas are fresh.

#### What's coming next

The receptionist tooling seems to be getting the most attention. After this week's simplifications to setup, appointment booking, and deployment flows, expect more work there. The Contacts section is expanding too, with planning sources and industry content packs just landing.

#### Try this

Switch between isolated company worlds if you're testing multi-tenant scenarios. Create a direct conversation in the Inbox and watch it complete without hesitation. If you've been avoiding channel creation because it felt broken, try it again — it works now.

#### Quick notes

- Reach out to Josh if company world switching needs explanation for your design work.
- The legal services content pack is ready to use in designs targeting that vertical.
- If cold start felt slow before, clear your cache and reload to feel the difference.

#### One thing to remember

Beacon is more reliable this week, which means less time debugging tool behavior and more time on actual design work.

:::details View July 2026

### Week of 20–26 Jul 2026

A solid week of fixes and refinements. Josh landed several quality-of-life improvements across the receptionist setup flow, conversation UI, and component previews. The big win is the receptionist deployment wizard getting streamlined—if you've been building voice or chat experiences, the configuration steps should feel noticeably faster now. We also got back some features that temporarily broke: the create channel modal works again, app cold starts are normal again, and reaction examples in Beacon now show you actual output instead of generic samples. Nothing groundbreaking, but the kind of week where the tool just works a little better.

#### What actually changed

**Receptionist setup flow simplified.** The wizard that guides you through appointment booking, knowledge base, lead capture, and routing configuration is now cleaner. Preview and deployment interactions got refined, so moving from config to live should feel less clunky.

**Company contacts and legal services content pack.** The Contacts section now supports company contact planning sources. There's also a new legal-services content pack available if you're designing for that vertical. Ask Josh if you need specifics on how to use these in your prototypes.

**Conversation UI refactored.** The callbar, active call controls, message composer, and conversation feed got cleaner interactions. Bookmark indicators are new, and message action menus are better organized across inbox and messaging surfaces.

**Reaction examples now match your component.** When you inspect how a component reacts to states, Beacon shows you output specific to that component instead of generic examples. Faster feedback loop.

**Three regression fixes.** App loader cold-start delays are gone. The create channel modal submission works again. Avatar alignment in the topbar got fixed.

#### The bigger shift

Josh is tightening the edges. Less fighting with the tool, more time designing. The receptionist setup flow in particular suggests a focus on making common workflows less friction-filled.

#### Where things are still messy

The receptionist deployment patterns have new details worth learning if you're building voice or chat experiences. Josh is available if you get stuck, but reading the release notes helps.

#### What's coming next

Expect more refinement of the receptionist and contact surfaces. Messaging and conversation UI is getting attention, so that'll probably keep improving.

#### Try this

Open a receptionist prototype if you have one. Run through the deployment wizard. It should feel snappier than last week.

#### Quick notes
- v2026.7.51 is the latest
- Legal services content pack is live and ready to use
- Message action menus in the inbox are reorganized; explore them if you're doing messaging designs

#### One thing to remember

Beacon got more reliable and less annoying this week. Use that time to design better.

:::details View July 2026

### Week of 13–19 Jul 2026

Josh shipped a lot of messaging and AI Receptionist work this week. On the messaging side, Beacon now has sample components for both channel and group message generation, so you can see the expected structure when you're building message-based designs. On the bigger end, the AI Receptionist feature got a complete overhaul. There's now a multi-step setup wizard that walks you through identity, knowledge, routing, appointments, lead capture, and review. The detail views got restructured too, with dedicated panels for calls, appointments, and history alongside a new dashboard. Separately, direct messages now auto-generate conversations in the inbox when you start chatting with a contact, and the inbox itself loads noticeably faster on both cold start and when you come back to it. If you're designing around messaging flows or the receptionist experience, there's fresh scaffolding to work with.

#### What actually changed

- **Channel and group message generation samples** are now available in the component library. Use these to understand message structure and behavior.
- **Relationship affinity scoring** in the sidebar and composer shows interaction strength metrics. Better context for contact and conversation design.
- **AI Receptionist deployment wizard** covers identity, knowledge, routing, appointments, lead capture, and review in a multi-step flow. New RoutingRulesEditor and RoutingDestinationPicker components support this.
- **AI Receptionist detail views** split calls, appointments, and history into dedicated panels with a dashboard view. Related modals and hooks handle tool status, provider connections, and unsaved changes.
- **Direct message auto-generation** means conversations now seed automatically when you chat with a contact. ConversationIntro, FeedView, and contact handling all updated.
- **Inbox loading** got faster through improved warm cache and cold-start paths. AppLoader and all data hooks affected.

#### The bigger shift

Messaging and receptionist flows are moving from isolated components into full end-to-end experiences. Josh is building out the scaffolding so you can design against realistic workflows, not just pieces.

#### Where things are still messy

The relationship affinity data is live but still being explored. Josh is figuring out how best to surface it in designs. If you want to experiment with it, reach out to him directly.

#### What's coming next

More receptionist tooling is likely next. The wizard and detail views are in place, so expect refinement on routing configuration and how provider connections display.

#### Try this

Open a direct message conversation in the inbox. It should seed automatically now instead of requiring manual setup. Check whether the ConversationIntro and FeedView feel right for your designs.

#### Quick notes

- Affinity scoring is in the sidebar and composer now. Check if it helps context during message review.
- RoutingRulesEditor is new. Use it if you're designing receptionist routing flows.
- Inbox boots faster on return. Noticeable if you're prototyping rapid inbox switching.

#### One thing to remember

The receptionist feature now has a complete setup experience, so design against the full wizard flow, not just the individual screens.

:::details View July 2026

### Week of 6–12 Jul 2026

Josh shipped the AI Receptionist setup experience this week, which is the most complete feature we've seen in a while. Designers can now build out the entire deployment flow with step-based configuration for routing, knowledge, lead capture, and business details. The wizard includes preview capabilities and management settings in the detail banner, so you can actually see how the receptionist will behave before you ship it. On top of that, direct message conversations now seed with starter data by default, so threads look realistic in your prototypes without waiting for real messages to arrive. He also tackled performance across the board: inbox loads faster on return visits thanks to warm cache utilities, and the app's cold start is snappier thanks to tiered seeding and cache optimization. If you've been frustrated with slow load times, that should feel different now.

#### What actually changed

- **AI Receptionist deployment wizard** — Full setup experience with modals, navigation panels, and step-based configuration for routing, knowledge, lead capture, and business details. You can preview receptionist behavior from the detail banner and action menu.
- **Direct message starter conversations** — Inbox and conversation views now auto-generate initial DM threads so you can see how threads look before real messages arrive.
- **Warm cache for inbox** — Subsequent visits to Inbox load faster through optimized boot sequencing and cached data handling. The preview loaders and pagination logic changed to make this work.
- **Cold-start performance** — Initial app load is faster via tiered seeding and cache optimization across conversations, contacts, calls, and other data domains.
- **Transfer call rendering fixed** — Child calls from transfers now render with correct timing.
- **Voicemail Content component** — Foundation layer added for voicemail display and messaging features across inbox and conversation areas.
- **Call journey event tracking** — Beacon can now capture events throughout the call lifecycle, enabling better visibility into user interactions and design flows.
- **IVR workflow data model** — Agents, IVR Sessions, Workflows, and Workflow Runs hooks now support the new IVR workflow model for design previews.
- **What's New modal refinement** — WhatsNewModal.vue and ReleaseItem.vue updated based on design feedback.

#### The bigger shift

The work this week is moving from foundational infrastructure toward complete user flows. The Receptionist wizard is the first feature that lets designers build an entire product experience from setup through deployment. Performance improvements suggest Josh is optimizing for real usage patterns — people revisiting the inbox, not just fresh loads. The seed data changes (warm cache, starter conversations, call journey events) all point toward making prototypes feel more like the real product faster.

#### Where things are still messy

Transfer call timing was broken and just got fixed, so watch for any lingering edge cases in the sidebar or feed during startup. If something looks wrong there, flag it to Josh. The voicemail and IVR components are foundation-only right now, so they need integration work before they show up in actual designs.

#### What's coming next

The pattern suggests Josh is building toward a complete preview experience. Expect more starter data for other features (calls, voicemails), more wizard flows like the Receptionist setup, and continued performance tuning as the app gets used more heavily. The IVR and voicemail foundations probably unlock bigger feature work in the next few weeks.

#### Try this

Spin up a new Receptionist in Beacon and walk through the entire deployment wizard. Pay attention to how the preview updates as you configure each step. This is how the tool should feel for all major features — step by step, with live feedback.

#### Quick notes

- If you're designing voicemail or IVR features, reach out to Josh about integrating the new components. They're ready but not wired up yet.
- Inbox should feel noticeably snappier now on repeat visits. This matters if you're doing interaction design around conversations.
- The call journey event tracking is live but still needs integration into your component designs if you want to use it.

#### One

:::details View July 2026

### Week of 29–5 Jul 2026

This week was mostly refinement work on existing features rather than big new launches. Josh shipped call journey event tracking through the new useCallJourneyEvents hook, which means you can now instrument user interactions across call workflows more precisely. He also added the IVR workflow data model (useWorkflows.ts and useWorkflowRuns.ts hooks) so you can prototype IVR features properly. The "What's New" modal got polished based on design feedback, and there's a new relationship affinity modeling system for visualizing communication patterns and contact interactions. On the bug side, the contact history panel was showing unrelated records instead of filtering to the selected contact, and ringtones were replaying unexpectedly when media keys were pressed—both fixed. The filters across inbox and threads now use a unified pill component, which is cleaner visually and makes the filtering behavior consistent.

#### What actually changed
- **useCallJourneyEvents hook**: Captures call journey event data for better instrumentation of user interactions in call workflows.
- **IVR workflow data model**: useWorkflows.ts and useWorkflowRuns.ts hooks now expose IVR workflow data structures with updated seeding and agent hooks.
- **Relationship affinity modeling**: New topology graphs and communication volume models for visualizing contact and interaction patterns.
- **Unified filter pills**: Inbox detail header, inbox filters, and threads header now use a standardized filter pill component.
- **Contact history panel scope fix**: Now correctly filters to the selected contact instead of showing unrelated records.
- **Ringtone replay fix**: Stopped ringtones no longer replay when media keys are pressed.
- **Whats New modal refinement**: Updated based on recent design review feedback.

#### The bigger shift
The momentum has shifted toward hooking up real data models for complex features (calls, IVR workflows, contact relationships) rather than building foundational UI. This suggests Beacon is moving from generic prototyping toward domain-specific instrumentation. You're getting better scaffolding to mock and test realistic workflows.

#### Where things are still messy
No major blockers this week, but the new data models (IVR workflows, relationship affinity) are still fresh—Josh probably expects design feedback on how useful they actually are for your work.

#### What's coming next
Expect more data model work around contact center and IVR features. The ringtone and audio preferences foundation from last week is probably leading to more sophisticated call audio handling in the design system.

#### Try this
If you're designing an IVR-related feature, pull up the new useWorkflows and useWorkflowRuns hooks and mock out a workflow run. You'll get realistic data shapes instead of guessing at the structure.

#### Quick notes
- The contact history bug was silently wrong for a while—double-check any inbox or contact designs you've been testing.
- Filter pill consistency is now across inbox, threads, and detail headers. If you're building filtering into a new surface, use the same component.
- Sound preferences are now in the Preferences Modal. Test ringtone behavior if you're working on call notifications.

#### One thing to remember
New data models (IVR, relationship affinity, call journey events) shipped this week—reach out to Josh if you need guidance on integrating them into your designs.

:::details View June 2026

### Week of 22–28 Jun 2026

This was a solid week of polish and refinement across Beacon. Josh shipped fixes for contact history data isolation, ringtone replay bugs, and appearance preferences that now save as drafts instead of committing immediately. The bigger moves were unifying filter controls across Inbox and Threads with a new pill component and new filter bridge pattern, adding sound preferences and ringtone management to the call experience, and rolling out artifact publishing directly from the composer with a paste-to-send workflow. Resizable panels got migrated to Dialtone's component library for consistency. If you're designing around messaging, filtering, or audio feedback, there's something here that affects how you prototype. The contact history fix also means your test data won't bleed across selections anymore, which matters if you've been seeing weird overlaps in the panel.

#### What actually changed
- Contact history panel now isolates data to the selected contact across panel, feed, and inbox views
- Filter pill component unified Inbox detail, Inbox filters panel, and Threads header under one design and shared `useFilterPillBridge` hook
- Sound preferences and ringtone controls added to Preferences Modal and Callbar with new composables for incoming call timeouts
- Artifacts can now publish directly and send via paste in the message composer with updated attachment chip component
- Ringtone replay bug fixed so stopped ringtones won't restart when media keys are pressed
- Resizable panels migrated from custom implementation to Dialtone's DtResizable component across feed, side panel, sidebar menu, and billing detail
- Appearance preferences now stage changes before saving instead of committing immediately
- AI CSAT scores display one decimal place for more granular feedback metrics

#### The bigger shift
Sound and preferences are getting more integrated into the core call and messaging experience. Josh is also systematically replacing custom components with Dialtone equivalents to reduce maintenance debt.

#### Where things are still messy
The new filter pill bridge is working but Josh flagged it as worth clarifying if you're implementing custom filters. Audio controls are new enough that edge cases around media key interactions are still being ironed out.

#### What's coming next
Expect more Dialtone consolidation across panels and controls. The messaging and artifact publishing flow is becoming more central, so expect refinement there.

#### Try this
Open Preferences and tweak your appearance theme without worrying about breaking your current setup. Change your theme material, preview it, then close without saving. The draft behavior means you can experiment risk-free now.

#### Quick notes
- Check MessageActionMenu.vue if you're designing message interactions—quick emoji reactions are now built in
- Contact Center call surfacing now uses conversation index and membership data instead of the old approach
- Material dimension tokens are available in the theming system if you need spatial relationships in your designs

#### One thing to remember
Contact history data is now properly isolated, so stop second-guessing those panel views.

:::details View June 2026

### Week of 15–21 Jun 2026

This week was mostly incremental. Josh shipped draft state management for appearance preferences so you can tweak themes without committing changes immediately, migrated all the resizable panels over to Dialtone components for consistency with the design system, and added a quick emoji reaction strip to the message hover menu. There's also a new What's New modal in the top bar that surfaces release notes directly in Beacon instead of making you hunt for them elsewhere. Contact Center calls now surface properly through conversation membership data, and the theming system gained support for material dimension themes. Nothing here breaks your current work, but if you're designing around call context or working with appearance customization, these changes make things cleaner.

#### What actually changed

- **Appearance preferences now save as drafts.** The Preferences modal stages your changes before you commit them, so you can experiment with theme materials and appearance options without immediately saving.
- **Resizable panels migrated to Dialtone.** The feed, side panel, sidebar menu, navigation panel, and billing layout now use DtResizable instead of custom code. This brings them in line with how Dialpad's design system handles resizable UI.
- **Contact Center calls surface via conversation index.** The bootloader now uses conversation membership data to display call context properly in Beacon's call surfacing components.
- **Message hover bar gained quick emoji reactions.** When you hover over a message, the action menu now includes an emoji reaction strip so you can react faster without opening additional menus.
- **Material dimension theme option added.** The theming system now supports material dimension themes, giving you more flexibility in BrandThemeSettings and ThemeMaterialSelector.
- **What's New modal and release notes interface.** The top bar user menu now shows a new What's New modal that displays release information directly in Beacon instead of requiring you to check external sources.

#### The bigger shift

Beacon is moving toward self-contained workflows. The What's New modal keeps release information inside the tool. Draft state management lets you explore settings without friction. The Dialtone migration aligns Beacon's internals with Dialpad's design system so changes upstream affect both consistently. This is less about new capabilities and more about tightening how things work together.

#### Where things are still messy

The transcript panel and 9-grid button refinements in the active call overlay shipped last month but feel like they're still being iterated on based on how they appeared in the release notes. Reach out to Josh if you're designing around active calls and notice anything off.

#### What's coming next

More of the Account Hub is coming. It already has a construction page. The AI Receptionist wizard got a major redesign last month, so expect that to stabilize or evolve further. The pinned messages panel and AI conversation side panel are both in place, so expect those to get refinement passes as designers use them.

#### Try this

If you're designing appearance customization or theming flows, spin up the Preferences modal and make some changes to your theme materials without saving them. See how the draft state feels. Then save them and verify the material dimension theme option actually applies to your design tokens. This will help you understand what's possible for theme customization work going forward.

#### Quick notes

- Josh is the go-to person for any of these changes if you hit issues or need implementation details.
- The Dialtone migration means panel resizing behavior should feel more consistent across Beacon, but flag anything that feels different from what you expect.
- The What's New modal pulls from ReleaseItem and WhatsNewModal components, so customizing how releases appear is possible if you need it.

#### One thing to remember

Draft state management in preferences and Dialtone component consistency are small changes that make design work smoother.

:::details View June 2026

### Week of 8–14 Jun 2026

This was a focused week on call surfaces, quick interactions, and design tokens. Contact Center calls now show up in Beacon's call surfacing system using conversation index data, which matters if you're designing call-related experiences since you'll see more complete activity. Message hover interactions got faster with an emoji quick-react strip on MessageActionMenu. The theming system picked up material dimension token support, giving you another option in Theme settings alongside existing themes. There's also a cleaner What's New modal in the top bar, an inbox persistence fix that stops your panel from disappearing when you navigate away, and updated transcript and button handling in the active call overlay. Nothing revolutionary, but several small improvements that make the tool feel more polished and complete.

#### What actually changed
- Contact Center calls surface via conversation index and membership data in Beacon's call surfacing system
- MessageActionMenu now shows emoji quick-react strip on hover for faster feedback
- Theme settings support material dimension tokens for design token management
- What's New modal redesigned with improved appearance and UX
- Inbox panel state now persists when you navigate away and return
- Active call overlay displays transcript panel with redesigned 9-grid button layout and proper state handling

#### The bigger shift
Beacon is consolidating how it displays real-time information. Calls, messages, and AI responses are all moving toward more integrated views where secondary information (transcripts, reactions, metadata) appears inline rather than in separate panels. This makes the canvas feel less fragmented.

#### Where things are still messy
The transcript panel positioning in the active call overlay is new, so if you notice anything odd with how it aligns or overlaps with controls, Josh wants to know. Material dimension tokens are in but may have edge cases in how they interact with existing theme selections.

#### What's coming next
Expect more work on call interaction surfaces and possibly more refinement of the message composer and AI writing features. The inbox persistence fix suggests stability work is ongoing.

#### Try this
Hover over a message in any thread and use the new emoji strip instead of right-clicking to add reactions. It's faster, especially for repeated reactions.

#### Quick notes
- Reach out to Josh if Contact Center call surfacing affects your current designs
- The What's New modal is in the top bar user menu now, not buried elsewhere
- Material dimension tokens are live in Theme settings if you want to experiment with them

#### One thing to remember
Call and message interactions are getting more streamlined, so test your designs in Beacon before assuming something needs a separate modal or panel.

:::details View June 2026

### Week of 1–7 Jun 2026

This week was quiet on the surface. No major new features shipped to Beacon itself. But the underlying work tells a story: Josh has been reinforcing the foundation that lets designers work with AI-generated content at scale. The transcript panel and button states in the active call overlay give you a more complete picture of call UIs. The canvas now renders AI responses directly in feeds instead of separate panels, which means less switching between views when you're designing around AI features. The omnibox got smarter about showing when concurrent AI requests are competing for resources, so you can spot performance issues during design testing. These are incremental improvements, but they all push in the same direction: making Beacon feel less like a separate tool and more like a natural extension of your design workflow.

#### What actually changed

**Transcript panel and button states added to active call overlay** — You now see the transcript panel and 9-grid button state variations right in the active call overlay, so you get a fuller picture of what the UI looks like during an actual call.

**Canvas renders AI responses as feed rows** — Instead of floating panels, AI-generated content now appears directly in the content feed as it streams in. Check with Josh if this changes how you're structuring your AI-heavy designs.

**Omnibox shows concurrent request contention** — When multiple AI requests are fighting for resources in the global search modal, Beacon now displays signals that help you spot bottlenecks.

**Message composer refactored into sub-components** — The composer got split into smaller, focused pieces. Behavior should be the same, but reach out to Josh if you notice anything off with AI writing controls or recipient selection.

**Omnibox AI classifier routes to canvas** — Search now intelligently figures out which AI requests should flow to the canvas for design work. The plumbing is new, the experience should feel natural.

#### The bigger shift

Every change this week reduces friction between thinking and testing. Beacon is becoming less of a prototype viewer and more of an environment where you can reason about AI behavior in context. The transcript alongside call buttons. The AI responses in feeds instead of modal panels. The contention signals in search. These aren't flashy features. They're about letting you design without constantly hunting for the right view.

#### Where things are still messy

The message composer refactor is fresh. If you're doing heavy work with AI writing controls or share detection, test early and flag anything that feels wrong. The omnibox-to-canvas handoff is new too, so the request routing logic may need adjustment as real workflows shake out.

#### What's coming next

Josh is building toward a tighter loop between conversation context and canvas design. The AI conversation side panel already exists. Expect it to get smarter about surfacing relevant context when you're mid-design. The artifact card system (ArtifactCard, ListCard, SummaryCard, TableCard) is in place but underused. Expect more templates and examples showing how to wire them up.

#### Try this

Load an active call design and look at the transcript panel alongside the 9-grid button states in the new overlay. Then run it through a few button state variations. Notice how much faster it is to see the transcript and buttons in one place instead of toggling between panels. That's the direction Beacon is moving.

#### Quick notes

- The omnibox classifier is working, but Josh recommends checking the request routing if you're using AI search heavily in your designs.
- Message composer behavior should be unchanged, but the internal structure is different now for maintainability.
- The conversation side panel is live but still being tuned for integration. Reach out to Josh if you need custom layouts.

#### One thing to remember

Beacon is shifting from a prototype viewer to a design environment. Every change this week moves you toward fewer clicks and more context.

:::details View May 2026

### Week of 25–31 May 2026

This week was quiet on the surface but adds real capability to how you work with AI outputs in Beacon. The transcript panel now shows up alongside call button states in the active call overlay, giving you the full picture when you're designing call experiences. The canvas started rendering AI responses directly as feed rows instead of in separate panels, which means less switching between views. A few infrastructure updates landed too: the omnibox got smarter about showing when concurrent AI requests are fighting for resources, the message composer got refactored into smaller pieces for better maintainability, and the AI conversation side panel is now fully available alongside your canvas so you can reference conversations without leaving your design work. None of this is flashy, but it all points in the same direction: Beacon is becoming more integrated, less fragmented.

#### What actually changed

The active call overlay now displays the transcript panel with updated button states for the 9-grid. The canvas renders AI responses directly in feed rows as they stream in, instead of in a separate panel. The omnibox now surfaces concurrent stream contention signals so you can see when multiple AI requests are competing. The message composer was refactored into focused sub-components that handle AI writing controls, content state, recipient selection, and share detection separately. The omnibox AI classifier now routes requests directly to the canvas. New card components landed: ArtifactCard, ListCard, SummaryCard, and TableCard for displaying structured AI outputs in feeds. The AI conversation side panel is now collapsible and accessible alongside your canvas.

#### The bigger shift

Beacon is moving away from modal-heavy, panel-based AI interactions toward integrated, stream-aware workflows. Instead of AI outputs appearing in isolation, they now live in the feeds and layouts where designers actually work. This makes prototyping AI-assisted experiences feel less like switching between tools and more like designing in context.

#### Where things are still messy

The message composer refactor is live, but Josh is the person to ask if you notice any behavioral changes. The omnibox-to-canvas routing is new, so edge cases with request classification may still surface. The concurrent stream contention signals are there, but understanding what to do about resource bottlenecks during design work is still being figured out.

#### What's coming next

Expect more refinement around how AI artifacts display in different contexts. The card components are in place, but designers will likely ask for more control over how they render. The conversation panel integration suggests Beacon will keep pulling more Dialpad features directly into the canvas rather than keeping them separate.

#### Try this

Open a design that uses AI features. Check the omnibox and notice the new contention signals when you have multiple requests running. This tells you whether your prototype is going to feel sluggish when AI features pile up. Then look at how AI responses now appear in the feed instead of a side panel—this is closer to how users will actually see them.

#### Quick notes

- The Account Hub now has a construction view, accessible via AccountHubView.vue.
- The message composer refactor shouldn't break your designs, but let Josh know if composer behavior feels off.
- Pinned messages panel is still available in the right sidebar if you use it.

#### One thing to remember

AI outputs belong in the feed now, not in separate panels—design accordingly.

:::details View May 2026

### Week of 18–24 May 2026

This week was all about the active call experience and how AI content streams into your designs. The transcript panel now lives alongside button states in the active call overlay, so you can see the full interaction picture at once. The canvas also started rendering AI responses directly as feed rows instead of floating panels, which means your designs can show what real-time AI content actually looks like in context. On top of that, Josh added new card components (ArtifactCard, ListCard, SummaryCard, TableCard) specifically for displaying structured AI outputs. If you're designing around calls or AI features, this week moved the needle on fidelity.

#### What actually changed

The active call overlay now shows the transcript panel and updated button states together. The canvas renders in-flight AI responses as feed rows instead of separate panels. New artifact card components are available for displaying AI-generated content. The message composer was refactored into smaller sub-components for better maintainability. The omnibox now classifies AI requests and routes them to the canvas. The omnibox also surfaces when multiple concurrent requests are competing for resources so you can see performance bottlenecks. The AI conversation side panel is now collapsible and accessible while you design.

#### The bigger shift

Beacon is tightening the feedback loop between what you design and what actually streams in from AI. Instead of designing in isolation, you're now seeing real response patterns, feed integration, and resource contention as you work. The shift from separate panels to embedded feed rows means designs need to account for how content flows in and reshapes the interface.

#### Where things are still messy

The message composer refactor is new enough that behavior changes may still surface. Josh flagged that if you notice anything off, he wants to know. The omnibox-to-canvas routing and AI classification are solid but worth double-checking if you're relying on specific request behaviors.

#### What's coming next

Expect more card types and ways to customize how artifact content displays. The AI conversation panel will probably get deeper integration with your design canvas. The active call overlay will likely expand to support more complex interaction patterns as the call experience gets richer.

#### Try this

Open the canvas with an AI feature toggled on, and watch a response stream in as a feed row. Then check the omnibox contention signals while it's happening. You'll see exactly where the performance hits if multiple requests fire at once. This is useful if you're designing around AI features that might have competing requests in the real product.

#### Quick notes

- The Account Hub has a new construction view, but it's still minimal.
- AI Receptionist wizard redesign is live with dedicated setup steps and a live preview panel.
- Salesforce account data integration is working, so designs can reference real CRM data now.

#### One thing to remember

When you design around AI content now, it streams in as feed rows, not panels, so layout and spacing need to account for live insertion and reshaping.

:::details View May 2026

### Week of 11–17 May 2026

This was a big week for AI features in Beacon. The omnibox got smarter with AI-powered classification to route your searches correctly, and it now shows you when the system is under load from concurrent streams. The message composer was refactored into smaller pieces for easier maintenance. Four new card components landed (ArtifactCard, ListCard, SummaryCard, TableCard) to display AI-generated content in a feed. The AI conversation side panel is now live alongside your canvas, so you can talk to Claude without leaving your design workspace. The AI Receptionist wizard shipped with a full setup flow and real-time preview. And the pinned messages panel is now accessible from the right sidebar. This is the week Beacon started feeling less like a prototyping tool and more like an AI-first design canvas.

#### What actually changed

The **omnibox AI** now displays contention warnings when multiple concurrent streams compete for resources. It also classifies queries intelligently to route them to the right place, with new hooks managing how omnibox behavior connects to your canvas conversations.

The **message composer** was split into focused sub-components and composables. If you're designing with the composer, this shouldn't break your workflow, but reach out to Josh if you hit anything unexpected.

Four new card components shipped: **ArtifactCard**, **ListCard**, **SummaryCard**, **TableCard**. These power a new read-only feed display via a `useArtifacts` data layer. The feed row was updated to surface these artifacts.

The **AI conversation side panel** (DialpadPanel.vue and DialpadPanelHeader.vue) now appears alongside your canvas. It's resizable, persists your conversation context as you navigate, and integrates with view history and feature flags.

The **AI Receptionist wizard** includes new steps for business info, identity, knowledge, skills, routing, and voice selection. A preview panel lets you see your receptionist configuration in real time.

The **pinned messages panel** is now accessible from the right sidebar in conversation views.

New infrastructure shipped: **Account Hub** construction page, **Salesforce data layer hooks** for account/contact/opportunity data, **agent record extensions** with permission controls, and **AI artifact cards** feeding into the read-only display layer.

#### The bigger shift

The line between Beacon and a conversational AI workspace is blurring. You're no longer just prototyping UI in isolation. You can now have Claude conversations live in your canvas, see AI-generated artifacts rendered as cards, and access a persistent AI panel without switching windows. The omnibox got classification logic to understand what you're asking for. The Receptionist wizard gives you a full setup experience to test. This is moving Beacon toward being the place where you design with AI, not just design for AI.

#### Where things are still messy

The message composer refactor is fresh. Josh should be consulted on any impacts to your specific workflows. The Salesforce data layer is foundation-level right now — it can pull data, but integration patterns into your designs are still being figured out. The AI classifier behavior on omnibox searches is new and worth checking with Josh if you're testing complex search interactions.

#### What's coming next

More card types are likely coming to the artifact feed. The Receptionist experience will probably expand beyond the wizard into management and analytics views. The Salesforce integration will move from data hooks into actual UI patterns that surface CRM info in your designs. Conversation context across panels will get smarter.

#### Try this

Open the AI conversation side panel while you're building a design, and use it to ask Claude about your component structure or UX patterns without leaving the canvas. The panel stays open and remembers context, so it feels like a design partner sitting next to you.

#### Quick notes

- The `useArtifacts` composable is how you access the feed data layer for those new card components.
- Feature flags got consolidated in the devtools panel a few weeks back, so toggling AI features during design is faster now.
- The conversation index

:::details View May 2026

### Week of 4–10 May 2026

This week was about conversation management and AI polish. The pinned messages panel landed in the right sidebar, giving you a dedicated spot to surface and organize saved highlights from conversations. That's the main UX addition. The rest of the week focused on backend groundwork: Salesforce account data is now live in the data layer, which means features that need CRM context can pull it directly. Agent permissions got a foundation too, so downstream features can enforce granular access controls when agents touch external data. The AI writing experience in the Composer got refinements to both the panel layout and how responses render. None of this breaks existing work, but if you're building features that lean on Salesforce data or AI-assisted messaging, the plumbing is fresher now.

#### What actually changed

**Pinned messages panel** now lives in the right sidebar (PanelArea). It lets you access and manage saved conversation highlights without digging through the feed.

**Salesforce account data layer** is integrated and live. The account hub pulls Accounts, Contacts, and Opportunities data through new hooks in the seeding layer. If you're building features that need CRM context, it's there now.

**Agent record extensions and permissions** got foundational setup in the Skills & Workflows tab and Salesforce integrations. This powers granular access controls when agents interact with external data.

**AI writing panel and response cards** were polished for better UX in the Composer section.

#### The bigger shift

The pattern this week is infrastructure maturity. Less visible UI work, more backend readiness. Beacon is getting the plumbing in place to support features that talk to external systems (Salesforce) and enforce permissions at scale. This suggests the next wave of design work will lean harder on CRM integration and agent capability features.

#### Where things are still messy

Reach out to Josh if you need clarity on how the agent permissions system actually affects design workflows. The foundational setup is there, but the design surface area is still being scoped.

#### What's coming next

Expect more Salesforce-powered features to land in the account hub and agent detail views. The permissions foundation suggests role-based controls are coming next. The AI rewrite presets and summary pills from earlier in May are probably getting more refinement too.

#### Try this

Check out the pinned messages panel this week. Add a few pins to a conversation in your prototypes and see how the panel updates in the right sidebar. It's a clean pattern for surfacing saved context without cluttering the main feed.

#### Quick notes

- Dialtone components are now used in Preferences and segmented controls. If you're designing preference or settings panels, reference these.
- Feature flags for AI Assistant functionality are consolidated in devtools now, making it faster to toggle features during design work.
- Feed layout now expands properly when you collapse the right panel. No more wasted space.

#### One thing to remember

The Salesforce data layer is live, so features that need CRM context don't have to fake it anymore.

:::details View May 2026

### Week of 27–3 May 2026

This week was light on shipping but solid on refinement. The AI writing panel got a visual polish pass, and the message composer now has preset rewrite options that let you quickly apply common adjustments without typing prompts. That's the kind of thing that matters—less friction in the actual design workflow. The bigger story is that Beacon keeps filling in gaps around AI features: the Canvas now talks directly to Dialpad's AI service, the devtools panel consolidated all those scattered feature flags into one place, and we've got dedicated navigation for AI Receptionists ready to go. Nothing earth-shattering, but the direction is clear. Reach out to Josh if any of these changes affect your current prototypes.

#### What actually changed
- **AI writing panel and response cards** now have refined interactions and visual feedback. Check ComposerAIPanel.vue and ComposerAIResponseCard.vue.
- **Message composer preset rewrites** surface common writing adjustments in a popover without needing you to type prompts. Customizable presets available on request.
- **AI Receptionists navigation** added to the left sidebar with home and detail views.
- **Preferences modal and segmented controls** now use Dialtone components instead of custom builds. May affect keyboard navigation behavior.
- **AI Assistant feature flags** consolidated in devtools. No more hunting through multiple panels.
- **Canvas AI conversation hooks** (useCanvasConversations, useDialpadConversation, useDialpadPanel) connect to Dialpad's AI service. Test AI features without leaving Beacon.
- **Inbox conversation pipeline** refactored for better data handling and performance across feed, list, and detail views.
- **Power Dialer campaign context** now displays in the callbar.

#### The bigger shift
The tool is getting more opinionated about AI workflows. Instead of just supporting them, Beacon is baking in AI patterns as first-class citizens—preset options, dedicated navigation sections, tighter integration with Dialpad's backend. This means the things you prototype in Beacon now have a clearer path to feeling like the real product.

#### Where things are still messy
The Preferences modal migration to Dialtone is new. If keyboard navigation feels off in segmented controls, that's worth flagging to Josh. The AI Receptionists navigation is scaffolding—the actual functionality is still coming.

#### What's coming next
More work around AI features and the Contact Center section. The navigation structure is in place. Expect to see actual interaction patterns and data flows filling in over the next few weeks.

#### Try this
Open the message composer and look for the preset rewrite options. Try applying one to some copy you're working with. It's faster than typing a prompt, and if it doesn't do what you need, you can always follow up with a custom request.

#### Quick notes
- Feed area now expands properly when you close the right panel. More breathing room.
- Fixed a bug where favorite stars were showing up on channel groups. They shouldn't.
- Inbox reply indicators and detail panel threading now work as expected.

#### One thing to remember
Reach out to Josh before assuming behavior has changed in Preferences or Dialtone components—the migration is recent.

:::details View April 2026

### Week of 20–26 Apr 2026

This was a solid week of consolidation and expansion. AI Receptionists got a full navigation home view added to the sidebar, which means designers can now prototype the complete receptionist experience end-to-end. The bigger move was collapsing all the AI Assistant feature flags into devtools so you're not hunting across five different panels to toggle things. Canvas conversations now talk directly to Dialpad services through new hooks, the callbar picked up campaign context, and the layout engine got smarter about reclaiming space when you close panels. These are the kinds of changes that make prototyping feel less janky.

#### What actually changed

**AI Receptionists navigation and home view** — Added AgentsLeftSidebar and ReceptionistNavPanel so you can build full receptionist flows with a dedicated home view and detail pages. New useReceptionists hooks support the whole thing.

**AI Assistant feature flags consolidated** — All the toggles for AI-assisted design features now live in a single devtools panel instead of scattered across the app.

**Canvas AI conversations integrated with Dialpad** — useCanvasConversations, useDialpadConversation, and useDialpadPanel hooks let the canvas talk to Dialpad services for real conversation management in the left sidebar and content area.

**Power Dialer campaign context in callbar** — The callbar now shows which campaign an active call belongs to without you having to leave the calling interface.

**Inbox using conversation index pipeline** — The entire Inbox section (detail feed, message list, data hooks) refactored to use the conversation index pipeline for better performance and filtering.

**Preferences and segmented controls moved to Dialtone** — The Preferences modal and segmented controls got refactored to use Dialtone primitives, so appearance settings and theme selection look and behave more consistently.

**Layout space redistribution when right panel collapses** — The feed area no longer leaves dead space when you close the right panel. Available space gets properly redistributed.

**Star icon removed from channel sidebar groups** — Fixed visual noise where favorites stars were showing up next to channels in system sidebar groups. Only individual contacts and conversations should have favorite status.

#### The bigger shift

There's a clear move toward making Beacon itself feel less like a prototyping tool and more like a real application. Adding campaign context to calls, integrating conversations with Dialpad services, and giving receptionist workflows their own navigation suggests the team is building out proper feature verticals instead of just generic UI components. The consolidation of feature flags and the Dialtone migration also signal a focus on making the tool more predictable and less scattered.

#### Where things are still messy

Canvas AI conversations are new enough that integrations may have rough edges. Reach out to Josh if you hit behavioral changes in the Preferences modal or segmented controls after the Dialtone migration.

#### What's coming next

Expect more feature-specific navigation scaffolds like the Contact Center structure that shipped earlier in April. The pattern of moving from generic hooks to domain-specific ones (receptionist, campaign, conversation) is going to keep going.

#### Try this

Go into devtools and toggle the AI Assistant feature flags. They're all in one panel now instead of spread out. If you're testing AI-assisted design, you'll notice it's much faster to flip things on and off for quick iteration.

#### Quick notes

- Power Dialer campaign context is live in the callbar — test it with active calls to see which campaign they belong to.
- Inbox is now using the conversation index pipeline for better data handling — if you notice changes in how messages load or filter, that's why.
- The callbar, inbox feed, and preferences modal all saw real improvements this week. None of these are breaking, but they're worth a quick look if you're working in those areas.

#### One thing to remember

Beacon is getting faster and more predictable. The infrastructure work around conversation pipelines and feature flags consolidation is boring but it means your prototypes will behave more like the real product.

:::details View April 2026

### Week of 13–19 Apr 2026

AI features got more organized this week, and the inbox got a real upgrade under the hood. Josh consolidated all the AI Assistant feature flags into one devtools panel, which means you're not hunting through settings anymore when you want to test different AI behavior. The bigger move was connecting canvas conversations directly to Dialpad's AI service — conversations now persist and you can interact with them right in your workspace. Meanwhile, the inbox switched to a new conversation index pipeline for how it retrieves and filters messages, which should make pagination and loading feel snappier. There's also new stuff for Contact Center navigation in the sidebar, Power Dialer campaign context in the call bar, and a few fixes that clean up visual clutter and interaction bugs.

#### What actually changed

- **AI Assistant feature flags in devtools**: All the toggle controls for AI behavior are now in one panel instead of scattered everywhere.
- **Canvas AI conversation integration**: Conversations now connect to Dialpad's service with persistence and panel management. Check out the new hooks if you're surfacing AI insights in your designs.
- **Inbox conversation index pipeline**: InboxList, InboxDetailFeed, and InboxMessageDetails now use a unified pipeline for retrieving and filtering messages.
- **Power Dialer campaign context in callbar**: ActiveCallOverlay and CallbarOverlays now display which campaign a call belongs to.
- **Contact Center sidebar navigation**: New CcList and CcListRow components let designers preview Contact Center organization in the left sidebar.
- **AI summary pill enhancements**: SummarizePill now has animated state transitions and a share action.
- **Inbox thread display fixes**: Reply indicators now show correctly and thread panels open when you click them.
- **Removed star icon from system sidebar channel groups**: Just a visual cleanup in the left sidebar.

#### The bigger shift

There's a clear momentum toward making AI features more discoverable and usable in the canvas. Feature flags are getting consolidated, conversations are persisting, and new components are shipping to surface AI insights directly in your work. At the same time, inbox and sidebar navigation are getting rebuilt with better data pipelines and scaffolding for larger feature sets like Contact Center.

#### Where things are still messy

The Contact Center sidebar navigation is a scaffold right now, so some behavior depends on feature flags. Josh has notes on that if you need them. The inbox refactor is solid, but if you notice any weird message loading or pagination, that's worth reporting.

#### What's coming next

Contact Center views will probably keep expanding beyond the sidebar navigation. The billing redesign that shipped last week suggests more of the UI is being rebuilt for consistency. Expect more conversation-based features to land in the canvas as the AI integration deepens.

#### Try this

Open devtools in Beacon and find the consolidated AI Assistant feature flag panel. Toggle a few settings and watch how the canvas AI conversation behavior changes. It's much faster than clicking through menus now.

#### Quick notes

- v2026.4.40 landed on the 16th and is the most recent stable release.
- If you're designing around inbox threads, test the new reply indicators — they work now.
- Reach out to Josh if you're exploring Contact Center sidebar behavior or the new billing component APIs.

#### One thing to remember

Feature flags, conversations, and inbox data are all getting unified pipelines this month — designs that rely on these should feel faster and more reliable.

:::details View April 2026

### Week of 6–12 Apr 2026

Josh shipped three releases this week, and they're all about getting you more space and better context while you work. The callbar now shows which Power Dialer campaign a call belongs to, so you don't have to hunt through panels to figure out what you're looking at. The feed area expands when you collapse the right panel, giving you breathing room to actually see your designs. And we fixed a bug where star icons were showing up next to channels they shouldn't have been. None of these are earth-shattering, but together they make Beacon feel a bit less cluttered and a bit more aware of what you're trying to do.

#### What actually changed

Power Dialer campaign context displays in the callbar. Calls now show which campaign they belong to without requiring you to open other panels.

The feed area now expands to fill available horizontal space when you collapse the right panel. You get actual room to work instead of a cramped center column.

Fixed star icons appearing next to channels in system sidebar groups. Only favorited items should show the star now.

#### The bigger shift

The pattern here is removing friction between you and your work. Less clicking to find context. More space to see what you're designing. Fewer visual false positives that make you second-guess what you're seeing.

#### Where things are still messy

Nothing reported as actively broken this week. The docs site had a fix for heading navigation that was causing false skips, but that's backend stuff.

#### What's coming next

Probably more panel and layout refinements. The expansion of the feed area suggests Josh is thinking about how designers actually use the workspace and where their attention needs to go.

#### Try this

Collapse your right panel right now and watch the feed expand. If you're working on anything with a lot of detail, you'll probably notice the difference immediately. It's a small thing that makes a real difference when you're trying to see the whole picture.

#### Quick notes

- v2026.4.35 ships campaign context in callbar
- v2026.4.29 fixes feed area expansion on right panel collapse
- v2026.4.28 removes incorrect star icons from channel lists

#### One thing to remember

Less hunting for context means more time actually designing.

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

:::

<!-- BEACON_BRIEF_END -->

## What's new in Claude

Latest announcements from Anthropic.

<!-- CLAUDE_FEED_START -->
**[Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)**<br><small>Dec 21, 2026 · Product updates</small>

More thorough, more perceptive models for the work teams do most. Claude Opus 5.6 brings new depth to complex coding and 3D design, and Claude Sonnet 5.6 can bring higher quality to everyday reports, reviews, and bug fixes.

---

**[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)**<br><small>Dec 21, 2026 · Best practices</small>

How to hand Opus 5.6 bigger jobs, work from drawings and screenshots, and keep long runs in check.

---

**[Turn ideas into physical objects with Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds)**<br><small>Dec 21, 2026 · Product updates</small>

Go from idea to 3D model with Claude 3D Builds, now in beta.

---

**[Seven security projects for defenders to start now](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)**<br><small>Dec 18, 2026 · Best practices</small>

Anthropic Cybersecurity Lead Michael Moore shares seven longer-term projects that security teams should start now to keep hardening against AI-enabled attacks.

:::details View past updates

**[Salesforce’s Meir Amiel on why safeguards belong in architecture](https://claude.com/resources/articles/salesforce-meir-amiel-on-why-safeguards-belong-in-architecture)**<br><small>Dec 18, 2026 · Perspectives</small>

Salesforce's Chief Trust and Infrastructure Officer on the questions security leaders should ask before running frontier AI.

---

**[Morgan Stanley works with Claude to investigate financial differences and help fund administration](https://claude.com/resources/articles/morgan-stanley-works-with-claude)**<br><small>Dec 18, 2026 · Enterprise announcements</small>

Morgan Stanley worked with Anthropic to create agents that trace information and investigate exceptions, giving finance and fund specialists more time for work that requires their judgment.

---

**[The path to an AI-native SDLC: where and how to start](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start)**<br><small>Dec 17, 2026 · Best practices</small>

How to start building an AI-native SDLC with Claude Code: the prerequisites, then three steps to set targets, find your longest wait, and fix one bottleneck.

---

**[Talk instead of type with Claude in more apps and languages](https://claude.com/resources/articles/talk-instead-of-type)**<br><small>Dec 17, 2026 · Product updates</small>

Dictate in almost any app on your computer, have Claude help you write, and translate conversations out loud.

---

**[Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers](https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards)**<br><small>Dec 17, 2026 · Product updates</small>

Companies building products on Claude can now offer eligible customers zero data retention with Enterprise Frontier Safeguards, in public beta.

:::

*Updated December 31, 2026*
<!-- CLAUDE_FEED_END -->

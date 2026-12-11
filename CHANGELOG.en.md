# Changelog

A version is published every Monday at 7 a.m. Each version is signed with “Developer ID” and notarized by Apple; the app
offers to install it on its own.

## 0.33.6 — December 11, 2026

- **Opening a PR, in one column**: the ticket, the mockup (a green dot when linked) and the brief, written on its own when the PR opens, then kept. A single button, “Start the review”.
- **Simpler review list**: one review request per row, with only what GitHub knows.
- **During the review**: a loader says what is being done, step by step.
- **The review comment is the result**: always up to date on the right, refined by talking with Claude on the left. The brief stays in its tab and can be regenerated.
- **Previous feedback**: recalled on a tinted background when the PR has already been reviewed.
- **Sending**: “Send to GitHub” opens the PR with the comment filled in, to read over and send; the sending state stays visible. “Run the review again” asks for confirmation.
- **Polish**: alignment, spacing between the parts of the comment, aligned numbers, screenshots framed to their proportions.

## 0.33.5 — November 29, 2026

- **Design review in a single conversation**: “Start the review” sums up the ticket, tests in the browser and gives a full return, with no steps or buttons in between. Points are adjusted by replying.
- **GitHub filled in at the end**: “we are good” opens the PR page with the review comment filled in, to read over and send. Bridges sends nothing.
- **More useful points**: blocking, gaps per card (expected, then actual), states, mobile, behavior, copy; previous rounds and the developer's replies are taken into account.
- **Opening a PR**: each row says what it holds (ticket title, Figma screen, test address, last message).
- **Notes**: those taken during the tests always make it into the return.
- **Claude's texts**: bold and code now show.

## 0.33.4 — November 29, 2026

- **Several GitHub accounts**: a click on the name, at the bottom left, switches from one account to another (also in the settings and with ⌘K). Each account keeps its own lists, notifications and team; the Terminal account does not change.
- **Add an account**: sign-in happens in the browser, then Bridges switches to the new account.
- **Claude**: its reads and the pending reviews go through the chosen account, never another one.

## 0.33.3 — November 29, 2026

- **Addresses found on their own**: the test build and its back office come from the PR (deployment bot table included) or the ticket. Nothing to paste to get started; with no address, Claude looks for it while reading the ticket.
- **Back office**: Claude can open it during the review. Looking is allowed; it is instructed to ask before changing anything there.
- **Mockup**: also looked up in the linked ticket, even when that ticket is in no list. When none is mentioned, Claude says so and checks against the ticket.
- **Last comment**: the text only, without markup or images.
- **Sleeping test build**: Claude is instructed to wait and reload before drawing a conclusion.
- **Fields**: example texts are now gray.

## 0.33.2 — November 29, 2026

- **Opening a PR, lighter**: the context becomes a list of rows to open (ticket, mockup, previous review, last comment), and “Start review” is the only button. The ticket text is no longer repeated: Claude sums it up in the first step.
- **Live review**: the conversation takes the full width.

## 0.33.1 — November 29, 2026

- **Opening a PR**: the same structure as the live review. The ticket reads on the right, its context on the left (ticket, mockup, previous review, last comment), and “Start review” sits where the next actions will be. Previous reviews stay available with “View”.

## 0.33.0 — November 29, 2026

- **Live review**: a single conversation, from the ticket to the review. Claude sums up the ticket, drives the test build in the browser (Chrome or Brave, with the Claude in Chrome extension) while saying what it sees, gives a summary, then prepares the review. The checks stay visible on the left.
- **Sign-in needed**: when the test build is protected, Claude stops, and the review resumes once the sign-in is done in the browser.
- **Notes on the fly**: written or dictated during the test, they wait for the summary.
- **Real widths**: Bridges sizes the browser window, down to 390 px, and restores it at the end. macOS asks for permission once.
- **Nothing is published**: Claude stays on the test build, and the review text is pasted and sent on GitHub.
- **Figma and GitHub**: Linear is removed, along with GitLab and Jira, which had been announced.
- **My issues**: “Awaiting my reply” replaces “My move”.

## 0.32.0 — November 22, 2026

- **New section names**: “My issues” replaces “My requests”, “Anomalies” replaces “Missing mockups”, “Branch merge” replaces “Working branches”.
- **Translations**: two labels were missing in English.

## 0.31.0 — November 22, 2026

- **A clear hierarchy on every screen**: like the design review, the left column starts with the “In short” card (one sentence, “Refresh the context”), then the main links as buttons, then labeled facts (a bold line, a detail line), and finally the detailed text and the thread.
- **Working branches** replaces “Branches” and “Figma branches”.
- **Same names everywhere**: the Figma branch to create takes the issue's exact title (“#131 Room view: mockup for combined filters”), in To deliver as in Missing mockups.
- **Agents** has its own entry in the sidebar, under Claude.
- **Settings**: Accessibility uses rows aligned with the other tabs (menus for contrast and text size); Data fits in three rows and links to the site's help for details.

## 0.30.0 — November 22, 2026

- **Same layout everywhere**: like the design review, context takes a third on the left and action two thirds on the right, with an adjustable divider (double-click to reset). “What's expected of me” moves to the top of the action column, above the writing area.
- **To deliver**: the request, what was said, the Figma screens affected and what's left to clarify; on the right, my delivery to check off, the Figma branch (copy its name, then “Edit with Claude” once created) and a comment to the requester.
- **Missing mockups**: what's being built, what shows it and how urgent it is; on the right, “Is a mockup needed?” (current choice checked, “Back to sorting”), what to mock up, the Figma branch and a message to the dev. The list fits in three groups, the rest folded into “Probably no mockup needed”.
- **Figma branches**: the verdict, what moved on the main file, what changes and points of attention; on the right, before merging: scope, what to check, “Approve the design” and “Merge in Figma”, then a message to the dev.
- **Demo mode**: a real thread and a reply to check for each example (#131, #160, branch #120); only sample conversations show, never real ones.
- **Wording**: notifications “mentions me in”, “assigns me”, “asks for a design review on”; “Design review” in Claude's conversations.

## 0.29.0 — November 22, 2026

- **Mentions redesigned**: the mention up top, then three Claude summaries in reading order: the issue's subject, what was said, what's expected of me (questions, decisions, deadline). On the right, the reply: dictated, checked by Claude against the thread, then “Copy and open GitHub” (the issue opens at the comment, to paste and post). Statuses “To answer”, “Reply in progress”, “Copied, to post”, “Answered”.
- **“My requests”** replaces “Created by me”: the tickets I wrote, grouped by who has to act. “My move” first (PR to review, unanswered comment), then in progress and not started; “No news for N d” when nothing moves. The detail shows the steps, the schedule, the PR waiting for my design review (“Open the design review”), where the ticket stands, what moved, what's expected of me, and a comment to write the same way as mentions.
- **“To deliver”** replaces “Assigned to me”.
- **Leaner settings**: one row per setting, name and one-line help on the left, control on the right. Dropdowns for appearance, language, sync and tools; Figma and Linear tokens folded once saved (“Remove”, “Replace”); shorter copy; “Restart onboarding” stays in the command palette.

## 0.28.0 — November 22, 2026

- **Figma no longer changes on click**: choosing “Code” on a gap only records the decision. The mockup is updated from the summary, with “Update the mockup”, in one go for every gap concerned. Claude works in a branch and asks for confirmation before touching the main file. “Stop” interrupts the update.
- **Decided gaps folded**: a recorded gap shrinks to one line (name and decision), below the gaps to handle. “Review” unfolds it, “Fold” closes it.
- **Compare large**: the mockup and the test build open large, side by side or overlaid, with a slider to fade from one to the other.
- **Lighter list of gaps**: the “mockup” and “PR” values become captions under each preview. The instructions show only until something is decided, then stay in the title's tooltip. The ⌥⌘F, ⌥⌘C and ⌥⌘X shortcuts are recalled in tooltips rather than on the card.
- **List by progress**: “Review started”, “To review”, then “Sent”.
- **Decisions applied automatically**: a gap that follows an earlier decision is compliant, with nothing to decide. The context column keeps only the decisions that explain no gap.
- **Demo mode**: the example components are redrawn as a real dark interface (tile with the last hour's trend, graduated legend, full error state). The “Kept” badge moves under the preview.

## 0.27.0 — November 22, 2026

- **Re-review after fixes**: a new review builds on the previous one. “Since the review of Nov 21” sums up what changed (fixed, new, remaining). Gaps the dev fixed appear struck through with “Fixed”, new ones carry a “New” badge, and decisions already made are kept. The summary adds “Fixed since the previous review”.
- **After “Send”**: the summary and the list show “Sent, to approve on GitHub”, then “Review published” once approved, then “Changed since my review” when the PR moves afterwards.
- **The list at scale**: each PR shows where its design review stands (“3 gaps to handle”, “Summary ready”…). The “View” menu filters by repository and can put first what is waiting only on design to be merged.
- **Decide fast**: the next gap to handle is highlighted. ⌥⌘F aligns it on Figma, ⌥⌘C on code, ⌥⌘X ignores it, and the next gap scrolls into view. No single-key shortcuts: a letter typed outside a field never decides anything. “Align the N remaining on Figma” handles every remaining gap at once, with “Undo”.
- **Missing states illustrated**: a state drawn in the mockup and missing from the PR shows the Figma screen of that state against “Missing from the PR”.
- **Kept version**: a green “Kept” badge marks the retained version once a gap is decided. The captures button is centered on the findings header.

## 0.26.0 — November 22, 2026

- **“Design review”** replaces “Review requests” in the sidebar, the page, and the command palette, as on the website.
- **Gap comparison**: the mockup and the test build take the full width of the card, without borders, on a darker canvas with a fine dot grid, as in Figma. Their names now sit below, centered.
- **More breathing room**: more space between the tabs and the findings, between the header and the gaps, and inside each card.
- **Demo mode**: the sample components switch to a true dark mode, with near-black surfaces and a single amber accent instead of a rainbow of colors.

## 0.25.0 — November 22, 2026

- **Component against component**: each gap seen on the test build shows the element's Figma layer side by side with a close-up of the element in the PR, at the same scale. Claude now gives the Figma layer of each gap. Bridges asks Figma for its render and crops the capture itself, with no extra Claude tokens for the images. A click opens the full annotated capture, or the layer in Figma.
- **“In brief” separate from the review**: it now comes only from “Refresh context”; running the review no longer changes it.
- **Estimates as a share of the Claude session** rather than tokens, under “Run the review”, during the analysis, and in the costly-analysis warning.
- **Demo mode: one complete case per section.** PR #214 covers every state (gaps to handle, recorded, aligned on code, ignored, missing state, decision, issue). It cites Linear issue SUP-133 with its description, comments, and parent. Each gap has its pair of sample components.

## 0.24.1 — November 22, 2026

- **Demo mode**: the summary's other remarks are prefilled for every sample PR, so “Check” works everywhere. The points Claude raises are specific to each PR: a contradicted Linear or GitHub issue, a design system rule, someone to inform.

## 0.24.0 — November 22, 2026

- **Demo mode at the scale of a large team**: 12 review requests across four repositories (web app, mobile app, design system, site), with about ten people (product, dev, QA, security). Each PR has its comments and its summary.
- **Linear in the demo**: three Linear teams (Monitoring, Design system, Mobile) alongside GitHub issues. PRs that cite a Linear issue show “View issue DS-48”, with its description, comments, Figma link, and parent issue, and their decisions cite the Linear issue as their source.

## 0.23.0 — November 22, 2026

- **“Check” replaces “React”**: in the summary, Claude compares the other remarks with the ticket, the mockup, and open PRs. Its points show below the text, never in it, with two decisions at most: “Fix my remark”, which shows the rewritten sentence next to the old one struck through before “Accept” or “Decline”, and “Ignore”. “Create an issue” is added when the point goes beyond the PR. No more discussion inside cards: “Discuss” opens the usual conversation. Only the written text goes out.
- **Summary bar**: “Dictate” becomes a real button, on the left; “Check” then “Send” (formerly “Prepare on GitHub”) on the right.
- **Fuller demo mode**: the sample PRs now cover every state. The alerts table has everything left to decide, with a decision made along the way; the button has recorded gaps, one of them ignored because it follows a decision; the gauge has no gaps; the draft is waiting for its review. Each PR has its comments.

## 0.22.0 — November 22, 2026

- **Simulated Claude in demo mode**: every Claude action now works in demo, with its loading steps and a realistic result, without using anything or sending anything. This covers a PR review, including PRs that had none, “React” cards, replies and “Integrate into the paragraph”, detailed issues, “Align on code”, help on notes, agent opinions, and conversations, whose answer is written word by word. Nothing is saved: the real analyses come back on exiting demo mode.

## 0.21.1 — November 22, 2026

- **Fix**: the top of Settings › About (icon, name, version) is centered across the full width of the pane.

## 0.21.0 — November 22, 2026

- **Gaps to decide**: no gap is aligned on Figma by default anymore. Each one starts as “To handle”; choosing Figma or Code marks it “Recorded”, and its card fades and moves below the ones left. A message confirms each decision, with “Undo”. Tabs now count only what is left to handle.
- **Summary** (formerly “Review”): decisions are laid out on their own, gaps to fix, gaps approved as is, kept suggestions, and issues to create, each with “Edit”. Other remarks go below, and “Prepare on GitHub” sends it all.
- **Detailed issues**: “Create an issue” has Claude write a full issue (context, finding, proposal, flows to check, side effects, acceptance criteria, open questions, links), to review in the summary before opening it. Missing information is marked “To be specified”.

## 0.20.2 — November 21, 2026

- **Fix**: a follow-up now opens in Linear when the PR mentions a Linear issue, and in GitHub otherwise. Still prefilled, and nothing is created until confirmed.

## 0.20.1 — November 21, 2026

- **Decisions picked up from comments**: Claude finds the trade-offs made along the way in the issue (GitHub or Linear), its parent issue and the PR, ignoring bots. They appear in a “Decisions” block in the context column, with their author, date and source. A difference that follows a decision is marked as such and is no longer added to the review automatically.
- “View issue” and “View mockup” are no longer truncated: they stack when space runs out.

## 0.20.0 — November 21, 2026

- **Instrument Sans everywhere**: the app now uses the same typeface as the website and the Figma design system. It is bundled (free OFL license), and the text size setting still applies.
- **Linear as review context**: Settings › Tools has a new “Linear” block that takes a read-only key. When a PR mentions a Linear issue (for example BRI-12 in its title or branch), Bridges reads that issue, its comments, links and parent issue, and gives them to Claude to prepare the review. The context column offers “View issue BRI-12”, and “View mockup” also finds the Figma link in the Linear issue. Bridges never writes to Linear.

## 0.19.0 — November 21, 2026

- **Choose your tools**: during setup, Bridges first asks for the team's tools (code on GitHub, issues on GitHub, Figma, Claude), and each one can be skipped. GitLab, Jira and Linear are announced. Only the steps for the chosen tools remain.
- **Settings › Tools** (formerly “Accounts”): each tool can be added or removed at any time. Its sections disappear and sync stops querying it, without touching its connections. Figma works even without GitHub.
- **Without Claude**, a PR review is written directly.

## 0.18.4 — November 21, 2026

- **Chrome by choice, for each review**: “Start review” offers “Look at the test build in Chrome”, checked by default only when the PR publishes a test build. Other analyses (issues, mentions, Claude's reactions in the review) never open Chrome any more; it adds about 12,000 tokens per step. Without Chrome, Bridges still takes the annotated captures. The estimate under the button tells reviews with and without Chrome apart. In Settings › Connectors, “In analyses” becomes “In reviews”.

## 0.18.3 — November 21, 2026

- **Claude costs 4 to 5 times less**: each call now loads only the tools Bridges uses (reading GitHub, Figma and images) instead of Claude Code's twenty tools, whose descriptions were sent again on every turn. Bridges reads the PR, its comments, its diff, its checks and the issue itself before calling Claude, which no longer spends a turn on each read; Claude is also asked to group its reads. On one measured review preparation: 25,000 tokens instead of 123,000. The estimates shown before starting an analysis start over.

## 0.18.2 — November 20, 2026

- **Sign out**: every Claude account has its “Sign out” button, the main account included (with a confirmation: that one also signs Claude Code out in the Terminal). The account card shows whether it is signed in. “Remove this account” signs out before removing. If the active account is signed out, Bridges switches to another signed-in account.

## 0.18.1 — November 20, 2026

- **Easier-to-read differences**: each difference has more room, and the mockup and PR values sit on two labeled lines instead of one long struck-through sentence. Same treatment for suggestions.
- **No more bots**: comments from apps (deployments, coverage, dependencies…) no longer appear in “Latest comment” or “What’s been said”, even when their name does not include “[bot]”.
- **Screenshots**: the test build posted by a deployment bot (Railway, Vercel, Netlify…) is passed to Claude, and a difference read in the code can now get its screenshot. When there is none, the Differences tab says why: no test build, a page behind a sign-in, or Claude in Chrome not allowed in analyses.

## 0.18.0 — November 20, 2026

- **Review redesigned**: one third for the context, two thirds for the review (adjustable divider, double-click to reset). On the left, Claude’s summary in a card with “Refresh the context”, “View ticket”, “View the mockup”, and the latest comment from a person.
- **Start the review**: nothing runs without the designer. While Claude reviews, its actual steps appear (PR, ticket, mockup, screens viewed), with the time and tokens used, and “Stop” cuts it off right away. “Write without Claude” is still available.
- **Three tabs**: Differences, Suggestions, Review. The review is pre-filled with the differences.
- **Align with Figma or with the code**: each difference is in the review (Figma is the reference). “Code” takes it out and Claude updates the mockup in Figma, in a branch when possible, with “Stop”.
- **Annotated screenshots**: a difference seen in the test build gets its screenshot, with the element framed and the difference noted. “PR screenshots” opens the PR’s folder, deleted when it is merged or closed.
- **Claude’s cards**: real cards under the paragraphs, with a field to talk with Claude. “Work into the paragraph” proposes the rewritten paragraph, to accept or not. “React” can be stopped at any time.
- **Issues**: a suggestion or a card that goes beyond the PR becomes an issue to create; “Prepare on GitHub” opens it pre-filled, to submit on GitHub.
- **Prepare on GitHub**: Claude formats the review in the language the team uses on the repository, then the pending review is created, with line comments. The “···” menu is gone.

## 0.17.0 — November 20, 2026

- **Reviewing with Claude**: a PR is reviewed in two halves. The divider can be dragged; a double-click returns to 50/50. On the left, the context, which scrolls on its own: in brief, the ticket, the reviews, what has been said (in full), the mockup, what is happening around it. On the right, two tabs: “Differences” (a list to sort, however long) and “My review”, at full height.
- **Differences with the mockup**: Claude only reports what can be verified (a size, a spacing, a token, a variant, a state). It says whether the difference was seen in the test build or read in the code. Each difference is kept (it goes into the review, marked with a green dot) or set aside. The check is started by hand, like the sync; the dot turns orange when the PR has changed since.
- **React**: Claude puts what is written or dictated in context, as cards under the paragraphs. For example: a PR already in progress on the same subject and the person to talk to, or a remark that contradicts the ticket or the mockup, with what changing course would involve. “Adapt the mockup in Figma” has it edit the file. The review is still written by the designer.
- **Ideas from Claude**: alternatives and advice, collapsed under the review, to read once the differences are sorted. Each idea is added to the review in one click.
- **Prepare on GitHub**: a kept difference read in the code becomes a comment on its line in the pending review. GitHub formatting follows the language the team uses on the repository (English or French), whatever the language of the notes.
- **Automatic check** (optional, Settings › Claude): at the first launch in the morning (or at 10 AM if Bridges is already open), then at 2:30 PM. It covers PRs waiting for a review that have changed since the last check.
- **Mockups as links**: no more image preview, which often showed the file’s cover. Instead: the screen name and “Open in Figma”.
- **Claude better organized elsewhere**: on a ticket, a mention, or a branch, the left column is for understanding (Context, Analysis) and the right one for acting (notes, Claude). A single Claude entry in the sidebar (Conversations, Agents), and a single label in menus: “Ask Claude”.

## 0.16.1 — November 20, 2026

- **New numbering**: Bridges moves to 0.x. Version 1.0 will come when the app is complete; until then, each version moves up one step (0.17, 0.18…). Earlier versions are renumbered: 1.16 becomes 0.16, and so on.
- **An installation on 1.x does not offer this update** (it believes it has a newer version): download Bridges once from bridges.works. Later updates are automatic again; settings, notes, and accounts are kept.

## 0.16.0 — November 20, 2026

- **Bridges in English**: the app speaks French or English (Settings › General › Language, otherwise the macOS language). Claude answers in the chosen language, the demo exists in both languages, and help links lead to the help center in that language. The changelog is also available in English.
- **Bridges takes action**: in a conversation, Claude copies formatted text to the clipboard, opens a file or a screen in the Figma app, fills in the “My review” notes, and prepares a pending review on GitHub (summary and line comments). Nothing is published: the review stays visible to the designer alone until it is submitted on GitHub.
- **Editing Figma**: with the Claude Code Figma connector, Claude edits files on request in every conversation, preferably in a branch, and asks for confirmation before touching a main file.
- **Review**: “Prepare on GitHub” turns the notes into a pending review; “Copy and open the PR” stays in the button’s menu. Each answer from Claude copies in one click, and Figma links open in the Figma app.
- **Missing mockups** (formerly “Anomalies”): the groups say what there is to do (Built without a mockup, Mockup expected, Needs a decision…). On each ticket that needs a decision, “No mockup needed” or “Mockup needed”; the decision can be revisited at any time. Tickets with no clue at all wait apart.
- **Figma branches**: no more thumbnail; the Merge button stays on the right, the “Main file updated” warning on its left, and the branch’s age is given in its description.
- **Lists**: the duration shown without a label moves into the details line, with what it measures (“updated 51d ago”, “requested 5h ago”).

## 0.15.1 — November 20, 2026

- **Demo mode**: the sample data follows the redesign of a data center monitoring app (heat map, alerts table, gauges, design system tokens and components), like the visuals on bridges.works.

## 0.15.0 — November 20, 2026

- **Launch**: the app opens on review requests.

## 0.14.1 — November 20, 2026

- **Fix**: display adjustments.

## 0.14.0 — November 20, 2026

- **Agents**: an agent carries Claude’s star, in the sidebar, the palette, the Agents screen, and the analyses.
- **Fix**: two tickets whose descriptions had the same length no longer share their Figma links.

## 0.13.0 — November 20, 2026

- **More accurate missing mockups**: a ticket’s mockup is looked for everywhere, and no longer only in the ticket: its older comments, its parent ticket, the description, comments, and reviews of its PR, the Figma branches whose name cites the ticket, and the links added in Dev Mode (with the “file_dev_resources:read” permission on the Figma token). Figma links written without “https://” or on embed.figma.com are recognized.
- **Only new UI counts**: a ticket is a missing mockup when its PR creates screens or components, or when the ticket says so (design label, “new screen,” “add a tab,” redesign). A lone UI word goes to “To check,” a PR that tweaks existing UI to “Tweaks to existing UI.” A search bar filters the screen.
- **States spelled out**: in lists, state icons give way to a colored dot followed by the word (“PR open,” “In progress,” “Not started,” “Changes requested,” “Draft”). Green, orange, and red are shared across the whole app.
- **Sidebar**: the collapse button moves to the right of “Bridges,” as an icon only. Sync shows a green, orange, or red dot, and the row pulses during the update. Notifications show the number alone.
- **More readable lists**: a group’s heading sits close to its content, groups stand clearly apart, and a rule separates only the rows of the same group.
- **Fix**: the “Need help?” popover opens above the button; its arrow is no longer bent.

## 0.12.0 — November 20, 2026

- **Help**: an online help center, bridges.works/en/help, opens from the Help menu (⌘?), the command palette, Settings › About, or the “?” icon next to the settings, at the bottom of the sidebar. Feedback is sent there without sign-up; “Copy and email support” attaches the diagnostic report to an email ready to complete.
- **Accessibility**: “Reduce transparency” and “Differentiate without color” follow macOS and are set in Settings › Accessibility; state dots then take a distinct shape (urgent, to handle, ready). With VoiceOver, branches, conversations, and palette results are read as one block, group headers are collapsible headings, the divider between the context and the notes is adjusted with the arrow keys, and confirmation messages are announced.
- **Wording**: the microphone and dictation access requests adopt the impersonal wording of the rest of the app.

## 0.11.0 — November 19, 2026

- **Fix**: display adjustments.

## 0.10.0 — November 19, 2026

- **Impersonal wording**: the whole app adopts impersonal, professional wording, with neither the informal nor the formal
  French form of address (“tu,” “vous”): the infinitive for actions (“Write to Claude…,” “Sign in”), nominal phrasing for states
  (“Notes saved on this Mac at every keystroke,” “dev-alex waiting for a review”). First-person labels
  (“My review,” “Assigned to me”) are kept.
- **Claude**: analyses, conversations, and help with notes answer in the same register. Analyses already
  saved keep their wording until they are next rerun.

## 0.9.0 — November 19, 2026

- **Sidebar**: no more counters next to the entries (the number stays in the tooltip). The sync
  state becomes a row, between “Usage” and “Collapse sidebar,” that refreshes in one click. The brand is
  aligned with the panel’s bar.
- **Reviews**: “Resolves ticket” appears above the ticket’s name, which keeps the full width.
- **Wording**: the review header moves to impersonal wording (“dev-alex waiting for a review”).

## 0.8.0 — November 19, 2026

- **Item detail—context and notes side by side, at the chosen width**: the notes column is always shown
  (the “Hide my notes” button is gone). The rule that separates it from the context can be dragged to give more room to
  one or the other; the chosen width is remembered, and a double-click restores the original width.
- **Readability**: the context text and the notes area no longer stretch beyond a comfortable line length.
- **Finishing touches**: the “Copy and open the PR” button no longer touches the edges of the notes area; the active tab no longer has a
  border, on all tabs.

## 0.7.0 — November 19, 2026

- **Discussion with Claude next to the notes**: on a wide screen, the right column of an item offers two tabs, the
  notes (“My review,” “My reply,” “My notes”) and “Discussion.” The conversation with Claude opens next to the
  context, with no window on top. The last tab chosen is kept from one item to the next, and “Ask Claude a
  question…,” in the “Claude” menu of the notes, opens the tab directly. The discussion can be expanded into a window or
  continued in Terminal.
- **Demo mode**: a new discussion is no longer sent to Claude.

## 0.6.0 — November 19, 2026

- **Reviews—comparison with the mockup**: a “Comparison” tab, next to “Context,” offers on request a
  full account of the differences between the PR and the Figma mockup, screen by screen: differences, expected states, additions in the PR, identical
  items, and points that cannot be verified. Each difference states whether it was seen in the test build or read in the code, and
  is added to the notes in one click. Claude observes without judging: no verdict and no ready-to-post text. Comparing with the rendered UI
  requires Claude in Chrome in analyses (Settings › Connectors) and a test build of the PR.
- **Settings › Claude**: a model specific to the comparison (Sonnet by default); analysis descriptions updated.

## 0.5.2 — November 19, 2026

- **License**: Bridges becomes proprietary software, provided free of charge. It may still be used freely, including for
  professional work; copying, modifying, adapting, redistributing, and reselling it are prohibited
  ([license](LICENSE)). Versions up to 0.5.1 remain governed by their original license (CC BY-ND 4.0).
- **Source code**: it is no longer public. The Bridges repository on GitHub presents the app and distributes its versions.

## 0.5.1 — November 19, 2026

- **Fix—Missing mockups**: the screen did not surface the tickets that actually need a mockup. It
  merely set aside what looked technical, then sorted by date. It now looks for evidence and groups tickets
  by need for a mockup:
  - “UI developed without a mockup”: the PR creates or tweaks UI files. The row says how many, and which
    are new; the largest jobs come first.
  - “Probably needs a mockup”: a design label, or the ticket’s title or description, mentions UI.
  - “To check”: no clue either way.
  - “Bug fixes” (collapsed): “Bug” type, or a fix label or title. A fix that creates a screen moves
    to the top.
  - “Probably no impact on the UI” (collapsed).

  Only the first two groups count as missing mockups. Three errors from 0.5.0 are fixed: a Python,
  Ruby, Go, or Elixir file is no longer treated as technical by default; a ticket whose title announces a screen is no longer set aside because
  its PR has so far touched only the server; domain words (“pipeline,” “worker,” “logs”) are no longer enough to
  classify a title as technical.
- **Missing mockups—tickets examined**: the search goes back up to 300 tickets per criterion instead of 100, so as not to lose
  those that have been in development for months. At the bottom of the screen, a line says how many tickets were examined and
  how many were left aside (Figma link already present, trash, dismissed label, only the designer on it).
- **Fix—writing area**: typing text sometimes opened the ticket in the browser. Lists had
  single-key shortcuts (O or Return to open, J and K to change rows) that fired as soon as the cursor
  was no longer in the area. They are removed: the arrow keys, Esc, and ⌘O to open in the browser remain.
- **Avatars removed** from lists, ticket details, discussions, the history, and notifications. Each row
  carries the ticket’s state instead; the person’s name stays written out.
- **“What the agents add”**: new rendering. The agent’s name is written in plain text (“Mockup fidelity”), with one
  row per agent separated by a rule, the observation first and its question in gray. The instructions given to agents ask for
  shorter points.

## 0.5.0 — November 19, 2026

Version published early, without waiting for Monday.

- **Missing mockups**: tickets in development without a mockup that do not touch the UI are kept apart, in a
  collapsed group, “Probably no impact on the UI,” with the reason: the PR changes no UI file
  (server, configuration, tests), or the title is technical (“chore:”, “refactor,” dependencies…). They no longer count
  as missing mockups and no longer trigger a notification. “This is a missing mockup” puts them back; a design label
  or a UI file in the PR always keeps them there.

## 0.4.3 — November 19, 2026

- **Fix—responsiveness**: the app stayed frozen for several seconds at each action once tickets and branches
  were numerous. Lists (branches, mentions, missing mockups, overlaps) are no longer recomputed at every display;
  on a test set of 430 tickets and 30 branches, a screen update goes from about 4 seconds to under 10 ms.
- **Long lists**: only visible rows are built; opening a screen no longer depends on the number of items.
- **Notes**: typing no longer redraws the screen; writes to disk are batched.
- **Sync**: analyzing Figma files and writing the cache no longer block the UI.

## 0.4.2 — November 19, 2026

- **Fix**: display adjustments.

## 0.4.1 — November 19, 2026

- **Fix—large screens**: detail views keep a maximum width, centered; the context fills its whole
  column instead of leaving a gap in the center.
- **Sidebar**: the collapse button joins the entries at the bottom, aligned with their icons.

## 0.4.0 — November 19, 2026

Version published early, without waiting for Monday.

- **Sidebar**: the “Accessibility” button is removed; the settings remain in Settings › Accessibility.

## 0.3.0 — November 19, 2026

Version published early, without waiting for Monday.

- **Detail views**: on a wide screen, the context on the left and the notes on the right; the title repeats the exact number and
  title of the ticket or PR. Claude’s context is written as running text.
- **Designer’s notes**: one notes area per item, saved at every keystroke, with undo kept from one screen to
  the next and voice dictation that continues during navigation.
- **Claude’s help with notes**: tidying up, formatting for GitHub, checking the remarks, identifying the points not
  covered, translating. Feedback appears in a dedicated tab.
- **Agents by section**: seven built-in agents, attached to the sections where they are useful and consulted at each analysis; their
  input is shown separately. The assignment is set in the Agents screen.
- **App update**: installation window (download, verification, restart) and confirmation after
  the restart.
- **Claude screen**: Claude’s requests appear in a banner above the conversation; analyses to read are
  named by type.
- **Interface**: collapsible sidebar (⌃⌘S), grouped settings, harmonized spacing and alignment.

## 0.2.1 — November 19, 2026

- **Layout**: roomier settings and detail views. Sections are separated by space and a rule rather than
  by nested frames; each heading sits closer to its content.
- **Typography**: headings lightened by one weight.

## 0.2.0 — November 19, 2026

Version published early, without waiting for Monday.

- **Shorter analyses**: each of Claude’s analyses is limited to a few points to check, readable in under a minute,
  with no full analysis and no ready-to-post text.
- **Figma branches**: a branch is ready to merge as soon as its design is approved (marked in Bridges, PR open, or
  developer assigned), without waiting for delivery. The “Main file updated” signal lists the screens of the main
  file that the branch has not yet picked up, with the steps to follow.
- **Other tickets on the same screens**: unshipped tickets that target the same Figma screen or section are
  flagged on tickets, branches, and reviews, stating whether a dependency is already noted or not.
- **Broken Figma links**: links in tickets that no longer lead to any screen are flagged.
- **Review deadline**: the setting is removed.
- **First launch**: the Figma step separates account access from the choice of files; several files can be added.
- **Fix**: the “…,” “Snooze,” “Import,” and “Ask an agent” menus open again.

## 0.1.0 — November 18, 2026

Version published early, without waiting for Monday.

- **Reviews**: Claude prepares the review without doing it. The analysis presents what the PR changes, the intent of the ticket,
  the screens to compare, the points to check (with checkboxes), and the test build. It no longer contains a verdict or a
  written GitHub comment: the review stays the designer’s. Agent input follows the same principle.
- **Review deadline** (Settings › Tracking): optional, off by default, adjustable from two hours to two days.
- **Snooze**: an item can be removed from its list for one hour, three hours, until 9 a.m. the next day, or until the
  following Monday; it comes back with a macOS notification.
- **Costly analyses**: a discreet warning, with an estimate based on previous analyses, appears under the
  analysis button when the expected usage is high.
- **Appearance**: dark theme by default; “Automatic” follows the macOS setting.
- **License**: notices aligned with the CC BY-ND 4.0 license in the app.

## 0.0.2 — November 18, 2026

Corrective version.

- **Model choice** (Settings › Claude): the pickers, poorly displayed, are replaced by one drop-down menu per use
  (reviews and Figma branches, tickets and mentions, conversations, mockup editing). Each model is described there,
  with its usage level and the recommended choice.
- **Pickers**: sync frequency, contrast, and text size use the app’s 40 px tabs.

## 0.0.1 — November 18, 2026

Corrective version, published outside the weekly schedule.

- **Analyses on request**: Claude no longer analyzes any item automatically. The analysis is started from the detail view
  (“Analyze with Claude”), then kept.
- **Update offered**: when an item changes after its analysis (comment, commit, edited ticket), a banner
  flags it and offers “Update the analysis.” The previous analysis remains available.
- **Usage**: no call to Claude happens without an action by the user.

## 0.0.0 — November 18, 2026

First official version.

- **Reviews**: comparison of each PR with the Figma mockup, differences written screen by screen with the expected values,
  review comment in English following the repository’s conventions. Six-hour deadline flagged in orange at three hours,
  in red at four hours, overdue beyond six hours.
- **Assigned, mentions, created tickets, missing mockups, Figma branches**: a detail view specific to each task, with an analysis prepared by
  Claude in the background.
- **Specialized agents**: accessibility, design system, UX writing, or custom agents (created in the app, imported
  from files or a GitHub repository, synced manually with an explanation of the changes). Suggested according to context,
  run only on request.
- **Reference design system**: Figma library, Storybook, token file; every name cited by Claude is checked.
- **Tracking and priorities**: actions required by Claude, available analyses, notifications reserved for team activity.
- **Accessibility**: AA or AAA contrast, reduced motion, underlined links, enhanced focus, spaced text, text size.
- **Trash per screen**, with immediate undo of each action.
- **Installation**: setup assistant, installation of GitHub CLI without Homebrew, diagnostic report, “Data” page.
- **Updates**: daily check for new versions and installation offered in one click.
- **Claude**: use of Claude Code and the Claude subscription, with no API key.

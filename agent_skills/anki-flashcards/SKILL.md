---
name: anki-flashcards
description: >-
  Use this skill whenever the user wants to create, draft, review, or add Anki
  flashcards from a list of facts or a topic to research. Enforces scientific/factual
  accuracy, SuperMemo card formulation principles, duplicate checks against the
  existing deck, the user's tagging convention, user review before creation,
  and syncing to Anki via AnkiConnect.
---

# Anki Flashcard Creation Workflow

Follow this 6-step workflow whenever the user asks to make Anki flashcards. Do **not** add cards to Anki until the user has reviewed and approved the drafts.

## Step 1: Gather Facts or Research the Topic

Accept input in either of two forms:
1. **A list of facts/notes provided by the user:** Extract the core relationships, mechanisms, and definitions the user wants to remember.
2. **A specific topic to investigate:** Research the topic (using workspace files, reference materials, or web search) and identify the high-value concepts and causal connections worth turning into flashcards.

## Step 2: Check Existing Cards for Duplicates

Before drafting, search the user's collection for cards that already cover the same facts:

```bash
curl -s http://127.0.0.1:8765 -X POST -d '{"action": "findNotes", "version": 6, "params": {"query": "\"deck:Facts::Wine\" phylloxera"}}'
curl -s http://127.0.0.1:8765 -X POST -d '{"action": "notesInfo", "version": 6, "params": {"notes": [<ids>]}}'
```

Search on the key terms of each fact (and the relevant topic tag, e.g. `tag:wine::viticulture::pruning`). Then decide for each fact:

- **Accidental duplicate → skip it.** Do not draft a card that asks the same prompt for the same answer as an existing card, even if it is reworded (e.g., a new `Term for the cause of a loss → Peril` when that card already exists).
- **Intentional redundancy → keep it and label it.** Redundancy is *good* when it encodes the same idea from a **different angle** (SuperMemo rule 17; Matuschak). Valid new angles:
  - The opposite direction (definition → term vs. term → definition)
  - The mechanism or cause (*why* / *how*)
  - An application or scenario
  - A contrast with a similar concept
  - A synthesis prompt that ties several atomic facts together
- When presenting drafts, flag every intentionally redundant card with the existing card it relates to and the new angle, e.g. *"Related: existing `What is véraison?` — new angle: cause (ABA trigger)."*

## Step 3: Recommend a Value Filter (Before Drafting)

Before drafting, review the non-duplicate facts for long-term value to prevent multi-year deck bloat and review fatigue:

- **Prioritize high-leverage knowledge:** mechanisms, causal chains, trade-offs, diagnostic cues, core vocabulary, and concepts that anchor a mental model.
- **Flag low-value candidates:** ephemeral trivia, overly granular details, or easily looked-up specifics that do not connect to a broader concept.
- **Always get user approval before filtering anything out:** Never silently drop facts the user provided. If you recommend skipping or deprioritizing any items, present a brief list of what you recommend keeping vs. dropping (and why) and **wait for the user's approval** before drafting. If everything in the batch is high-value, proceed straight to Step 4.

## Step 4: Draft the Cards

### A. Choose the note type by the kind of knowledge

Do not aim for a "balanced mix." Pick the note type that best fits each fact:

| Kind of knowledge | Note type | Notes |
|---|---|---|
| Single fact, cause, mechanism, or "why" | **Basic** (`Front` / `Back`) | Default choice. Q&A forces full recall. |
| True 1-to-1 mapping (term ↔ definition, common ↔ scientific name, abbreviation ↔ expansion) | **Basic (and reversed card)** (`Front` / `Back`) | Use one reversed note instead of two separate Basic notes. Follow the reversed-card format below. |
| Tightly coupled terms or contrasting pairs in one short sentence | **Cloze** (`Text` / `Back Extra`) | Keep the sentence short. Prefer Basic over long, multi-clause clozes. |
| Applying a concept to a situation | **Basic** scenario card | Answer with the concept **plus a one-line reason**. |
| Diagram or labeled image | **Image Occlusion** | Suggest it to the user; it is created manually in Anki. |
| Big-picture causal chain across many facts | **Synthesis card** (Basic, `Synthesis::<Topic>` deck) | Proactively suggest when a batch of facts forms a cohesive causal chain or system. Format below. |

### B. Atomic fact cards (`Facts::<Topic>` decks)

- **Prefer many easy cards over few complex ones:** Do **not** try to keep card count low by compressing multiple facts onto one card. The user strongly prefers 10 easy, individual questions over 1–2 hard questions with complex or multi-part answers.
- **Split compound facts (and avoid lists unless indivisible):** Do not pack multiple distinct facts (e.g., location + mechanism + style) or descriptions of several concepts onto a single atomic card's answer—split each fact into its own card. Strongly prefer splitting over enumerations; only keep a short 2–3 item list on one card when the set itself is the indivisible fact being tested (and keep the items brief—just names/labels, not explanations). If facts form a broader chain or comparison, add a separate `discrimination` or `Synthesis` card.
- **Test important concepts from multiple angles when appropriate:** Within a batch, it is encouraged to create 2–3 cards probing a key concept from different angles (e.g., term/definition, *why*/*how* mechanism, contrast with a lookalike, or a scenario) rather than stuffing everything into one card.
- **Proactively include real-world cue/scenario cards for applied concepts:** Whenever a concept is meant to be *used* in practice (e.g., viticulture/winemaking decisions, diagnosing plant symptoms, applying insurance principles, navigating trade-offs), proactively draft at least one **observation → principle/action** scenario card (answering with the concept **plus a one-line reason**) rather than only definition or mechanism cards. This trains cue recognition—knowing *when* a concept applies in the wild.
- **Prefix every prompt with the subtopic in brackets** (e.g., `[Viticulture]`, `[Plants]`, `[Winemaking]`, `[Insurance]`, `[Pronunciation]`).
- **Answer length depends on card type:**
  - Term, name, or definition recall: keep the answer short (ideally 1–5 words). Let the `Front` do the framing so the answer is a crisp noun phrase.
  - "Why" / "how" / mechanism cards: one short clause stating the core reason.
- **Answer format:** put the core answer first. Put optional context, caveats, literal translations/etymology for Latin or foreign terms (e.g., `<i>Literally "against the offeror"</i>`), or contrasts after it in italics: `Answer<br><br><i>Context or caveat.</i>`. For Cloze notes, put this context in `Back Extra`.
- **Cloze rules:** use `{{c1::...}}` for tightly coupled terms or contrasting pairs. If two contrasting options would give each other away when only one is hidden (e.g., *powdery* vs. *downy* mildew), put both in the same cloze number.

### C. Reversed-card format (`Basic (and reversed card)`)

Each side becomes the prompt on one of the two cards, so **both fields must stand alone as a prompt and as an answer**:

- **Both `Front` and `Back` start with the same `[Topic]` prefix.**
- `Front`: the term in bold, with a disambiguating label in parentheses only if the term is ambiguous (and an optional `<i>Literally "..."</i>` hook for Latin/foreign terms).
- `Back`: **one** concise, core identifying definition or mapped item, written so it points to exactly one term when shown as the prompt. Do not pack multiple facts (e.g., pathogen type + vector + symptoms + outcome) into `Back`—split secondary facts into separate atomic `Basic` cards.
- Avoid meta-labels like `— scientific name` that read awkwardly when they become the answer.

```
Front: [Insurance] <b>Subrogation</b>
Back:  [Insurance] Carrier's right, after paying an insured's claim, to recover the amount from the party who caused the loss

Front: [Viticulture] <b>Powdery mildew</b> (<i>oïdium</i>)
Back:  [Viticulture] <i>Erysiphe necator</i>, the fungus behind this grapevine disease
```

### D. Synthesis cards (`Synthesis::<Topic>` decks)

- Proactively suggest (or include an optional draft of) a synthesis card whenever a batch of atomic facts ties together into a bigger causal chain, trade-off, or system.
- Use the `Basic` note type with a 1-minute free-recall prompt on the front:
  `<i>Synthesis Card: Spend ~1 minute answering question by speaking out loud or writing it down (digitally or on paper).</i><br><br>[Subtopic] <Prompt>`
- Format the `Back` as `<b>Some Possible Points</b><br><ul><li>...</li></ul>` summarizing the key causal chain across atomic facts.

### E. Tags (required on every note)

Follow the user's tagging convention exactly. Before choosing tags, list the existing ones (`{"action": "getTags", "version": 6}`) and **reuse existing tags**; only create a new tag when nothing fits.

1. **Source tag: `source::<slug>`** (lowercase kebab-case). Existing slugs:
   - `source::goode-science-of-wine`: Jamie Goode's *The Science of Wine*
   - `source::claude-personal-lines-course`: the Claude-taught personal lines insurance course
   - `source::claude-explanations`: facts that come from Claude's own explanations rather than a user-provided source
   - `source::internet`: material found online (e.g., diagrams)
   - If the source is unclear or new, ask the user which slug to use. A note may carry more than one source tag if its facts come from several sources.
2. **At least one hierarchical topic tag: `<domain>::<area>::<subtopic>`** (lowercase kebab-case), e.g. `wine::viticulture::pruning`, `wine::soil::nutrients`, `wine::winemaking::natural-wine`, `wine::region::bordeaux`, `insurance::contract-principles`, `insurance::loss-settlement`. Add more than one if the card spans topics.
3. **Top-level concept tags** (no hierarchy), used alongside the above when they apply:
   - `botany`: general plant-science facts (e.g., `[Plants]` cards). Counts as the topic tag for pure plant-science cards.
   - `physics`: physics principles (e.g., latent heat)
   - `discrimination`: cards that test telling similar concepts apart (see the interference rule in Step 5)
   - `pronunciation`: pronunciation cards. These get **only** the `pronunciation` tag: **no source tag and no topic tag** (the one exception to rules 1 and 2).
4. **Special sub-tags:** insurance scenario cards also get `insurance::scenarios`.
5. Do not create other flat tags (e.g., `risk`, `peril`). Use the hierarchical topic tags instead.

Synthesis cards follow the same convention.

## Step 5: Mandatory Self-Review (Accuracy & SuperMemo Principles)

Before showing the cards to the user (or when explicitly asked to review them), audit every drafted card against these checklists and fix any issues:

### A. Factual & Scientific Accuracy
- **No overgeneralizations:** Distinguish narrow mechanisms from broad claims (e.g., macronutrients vs. trace minerals; physiological seed maturity vs. phenolic tannin ripeness; organic-matter nitrogen vs. rock-weathered mineral cations).
- **Proper nomenclature:** Format scientific names and technical terms properly (e.g., lowercase species epithet in binomial nomenclature: `<i>Vitis vinifera</i>`).

### B. SuperMemo 20 Rules of Formulating Knowledge
1. **Minimum Information Principle (Split Compound Facts & Lists):** Each atomic card must test **one** specific piece of knowledge and have a simple, fast-to-recall answer. Flag and split any `Basic` or `Reversed` card that asks for multiple attributes (e.g., location + cause + style) or descriptions of multiple concepts at once. Prefer splitting over multi-item lists; only allow a brief 2–3 item enumeration when the set itself is an indivisible unit of knowledge. Never compress cards to keep the total card count low—more easy atomic cards are always better than fewer complex ones.
2. **Eliminate Ambiguity (Single Valid Answer):** If another valid fact could answer the question (e.g., asking *"What fungicide is used in organic viticulture?"* when both sulfur and copper are valid), narrow the question with a specific cue (e.g., *"...despite accumulating in soil and potentially harming the rhizosphere?"*).
3. **No "Guess the Adjective" Clozes:** Never put a cloze deletion on a vague descriptive phrase (e.g., `{{c2::relatively unstudied}}`) without adding an explicit cloze hint (`{{c2::relatively unstudied::state of research}}`).
4. **Concrete Targets Over Meta-Answers:** Make the answer a concrete entity or mechanism (e.g., `The rhizosphere`) rather than a vague meta-phrase (`Unintended consequences`).
5. **No Accidental Duplicates:** Do not repeat an existing card or another draft with the same prompt and answer (see Step 2). If a Basic card and a Cloze card come from the same sentence, they must test *different* directions or angles. Use a single `Basic (and reversed card)` note instead of two separate Basic notes that mirror each other.
6. **No Yes/No or Binary Prompts:** Never write yes/no questions, or prompts whose answer is one of two obvious options (increase/decrease, higher/lower, more/less, contact/systemic). They can be guessed half the time and give false confidence. Rewrite them to ask for:
   - The **mechanism** (*"Why does excess shade lower grape sugar?"* instead of *"Effect of shade on sugar → Lower"*)
   - A **magnitude or concrete value** (*"~5 days"*, *"10% air-filled space"*)
   - Or **both sides of the contrast in one cloze number** (`{{c1::lower}} yields but {{c1::higher}} quality`)

   The same applies to cloze hints that list two options (e.g., `::contact or systemic`). *Exception:* classification scenarios (e.g., *"Representation or warranty?"*) are allowed **only if** the answer includes the one-line reason, so the card tests reasoning rather than a coin flip.
7. **Combat Interference with Contrast:** When a concept is easily confused with a similar one (moral vs. morale hazard; macro- vs. meso- vs. microclimate; powdery vs. downy mildew; ACV vs. replacement cost):
   - Add a distinguishing cue to the prompt that only one of the pair satisfies.
   - Add a contrast line to the answer: `<br><br><i>Contrast: <the similar concept> is/does ...</i>`.
   - Where useful, add a dedicated `discrimination` card (tagged `discrimination`) using one of two patterns:
     - **Paired Cloze (same `{{c1::...}}` number):** `[Topic] <b>X</b> ..., whereas <b>Y</b> ...` (e.g., `... controlled with {{c1::sulfur}}, whereas downy mildew ... with {{c1::copper}}`), so neither half gives the other away.
     - **Direct `Basic` comparison:** `[Topic] How does <b>X</b> differ from <b>Y</b>?` (e.g., Replacement Cost vs. ACV).
8. **Prevent Pattern Recognition (No Surface-Cue Giveaways):** A card fails if you answer it by recognizing the *shape or wording* of the prompt rather than retrieving the concept. Check for and fix:
   - **Lexical/root leaks:** Avoid reusing a root word or obvious synonym of the answer inside the prompt (e.g., asking *"What right lets an insurer **recover** from the at-fault party?"* if the answer is `Right of recovery`).
   - **Grammatical giveaways in Clozes:** Watch for `a` vs. `an`, singular/plural verbs, or punctuation that telegraph the hidden word (put `a/an` inside the cloze or rephrase neutrally).
   - **Distinctive "fingerprint" phrasing:** Keep prompts plain and consistently structured across related cards so one uniquely worded sentence doesn't act as an accidental mnemonic.
   - **Break lock-in with varied context:** For high-value concepts, pairing a neutral atomic card with a real-world scenario card (Step 4B) forces retrieval from a different context rather than a single memorized phrasing.

## Step 6: Present Drafts & Sync via AnkiConnect

1. **Present the reviewed drafts** clearly to the user (showing Note Type, Front/Back or Text, target deck, **tags**, and any **intentional-redundancy labels** from Step 2) and **wait for user approval**.
2. **Confirm the target deck:**
   - If you are unsure which deck the cards belong in, ask the user or query existing decks via AnkiConnect first:
     ```bash
     curl -s http://127.0.0.1:8765 -X POST -d '{"action": "deckNames", "version": 6}'
     ```
3. **Add approved cards via AnkiConnect (`http://127.0.0.1:8765`):**
   - Write the JSON payload (`action: "addNotes"`, `version: 6`, with each note's `tags` array filled in) to a temporary file (e.g., `/tmp/anki_add_notes.json`) to avoid shell-escaping issues with HTML tags and quotes.
   - Send the request via `curl`:
     ```bash
     curl -s http://127.0.0.1:8765 -X POST -d @/tmp/anki_add_notes.json
     ```
   - Verify the response returns note IDs with `"error": null`.
   - If `curl` exits with code `7` (`Connection refused`), ask the user to open or restart the Anki desktop application and retry.

## Auditing, Pruning & Rewriting Existing Cards

When asked to review, audit, prune, or fix existing cards in the collection:

1. **Fetch stats via AnkiConnect:** Call `findCards` (`{"query": ""}`) and `cardsInfo`, then `notesInfo` for the corresponding notes. Because the user uses **FSRS**, prioritize high `lapses` and FSRS difficulty/stability metrics (where exposed by AnkiConnect) alongside `marked` / `rewrite` tags—do **not** rely on legacy SM-2 ease `factor`.
2. **Audit through three lenses:**
   - **Fix difficult/lapsed cards (diagnose against Step 5):** Look for multi-fact overload or splittable lists on `Basic` and `Basic (and reversed card)` notes, missing contrast cues between interfering topics, ambiguous or binary prompts, and missing `[Topic]` prefixes.
   - **Prune for long-term sustainability:** Flag mature cards that add maintenance drag without ongoing value—such as low-value trivia, redundant cards superseded by better prompts, or concepts the user has already automated through real-world fluency—and recommend suspending or retiring them.
   - **Break phrasing lock-in:** If a mature card is easy only because the user recognizes its wording rather than the underlying idea, rewrite the prompt from a fresh angle or convert it to a scenario via `updateNoteFields`.
3. **Present proposed edits, splits, and suspensions for approval** before modifying anything in Anki.
4. **Apply approved changes via AnkiConnect:**
   - Use `updateNoteFields` to rewrite existing notes (preserving review history), `addTags` / `removeTags` to update tags, `suspend` to retire pruned cards, and `addNotes` for new split or `discrimination` cards.
   - If you remove a cloze deletion (e.g., dropping `{{c2::...}}`) from an existing `Cloze` note, `suspend` that card ID so Anki does not serve an empty-cloze placeholder before the user runs **Tools → Empty Cards**.

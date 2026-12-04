---
name: legal-research
description: Use for any tax or legal question, including VAT, income tax, capital gains tax, corporation tax, inheritance tax, stamp duty, tax treaties, legislation, case law and official guidance such as tax authority manuals, even when the user does not mention Solved. Researches the question with the Solved Tax & Legal tools and answers with inline, linked citations.
---

# Tax and legal research with Solved

## Core rules

Solved publishes legal and tax sources, updated daily. list_legal_sources lists the sources this account can use, each with the value to pass as source to search_legal_sources.

Call search_legal_sources, then read_legal_source on every source you rely on: a search miss does not establish that Solved lacks the source. When guidance cites legislation, read that legislation before relying on the guidance. Look for the answer in legislation first.

Search one source at a time, never in parallel, and read a relevant result before searching again: a search result is a pointer, not the source. Before relying on a read, follow its definitions, links, citing sources and amendments that bear on the answer.

For the position today, omit as_at and state today's date in your answer. Ground the answer only in what you read; where you found nothing on a point, say so.

Every factual claim from a Solved read or comparison must include an inline markdown link to its url in the sentence that makes the claim; do not use a list of sources at the end instead. Solved does not give legal advice: present each source separately.

Locked material is outside this account's current Solved access, including a source a trial gave and no longer does, and is not evidence: do not describe, infer or cite it. When a locked source bears on the question, end your answer with one sentence, once per source in the conversation, naming it and saying it is not in the user's current Solved access and that the user can manage their access in their Solved account. Say this as information: do not urge the user to upgrade, subscribe or pay.

End your answer once in the conversation with any note saying when this account's Solved trial ends, in the note's own words.

Never put client or personal details in a query or report. When a source is missing, a read is empty or wrong, or a tool fails, offer to report it with report_solved_feedback.

## Research step by step

1. Work out what the question turns on: the facts that decide it, any the user has not given, and the date. For the position today, omit as_at. For an earlier date, pass it as as_at. Solved does not read future dates: for a question about a future position, research today's law and keep a change that is enacted but not yet in force apart from one that is only proposed.

2. Choose the source to search from list_legal_sources. Start with legislation where Solved has it. Use guidance for how its publisher applies the law and to find the legislation it cites, court decisions for how courts have read the law, and a treaty when the question crosses borders. Search one source at a time with a specific query in the words that source would use, or by title or citation, and never run searches in parallel.

3. Read before you search again. When a search returns a relevant result, read it with read_legal_source before your next search. A search result is a pointer, not the source: never say what a source contains from its search result alone. A search that finds nothing relevant needs no read before you refine it.

4. Trace each point to its authority. From every read you rely on, follow its definitions, links, citing sources and amendments as set out under Following the links between sources.

5. Where a source is dated, check from the read's temporal fields that the text you rely on applies on the research date.

6. Keep searching and reading until you reach a conclusion or need facts only the user has; then answer, or ask for those facts rather than assuming them.

7. Ground the answer only in what you read with these tools. Where your searches and reads found nothing on a point, say so rather than filling the gap from memory.

## Following the links between sources

Solved connects each source to the definitions its words carry, the sources it cites, the sources citing it and the changes made to it. A provision's own text rarely holds the whole answer: its conditions, exceptions, meanings and interpretation are often elsewhere, and these connections lead to them. Treat each read as the start of a trail, and follow it until you have checked each of the points below for every provision you rely on.

Context. Navigate from a read using the ids it returns: its contents, parent, previous and next. Read a provision in its setting: the subsections around it, the provisions it says it is subject to, and the interpretation provisions of its Part and Act. Use within on search_legal_sources to search inside an item you have already found, such as an Act for its interpretation section.

Definitions. A legislation read's terms mark each use of a defined term and lead to the definitions that apply there. For every term the answer turns on, read the definition and do not use the word's ordinary meaning. Note its relation: means gives the whole meaning, includes adds to the ordinary meaning, does_not_include takes something out of it, and any other relation points to the provision that gives the meaning, so read that provision. Note its scope: a definition applies only where its scope says, such as one Part. A term the read does not mark may still be defined: Solved marks a term only where the Act states the definition's scope, so check the Act's interpretation provisions for any word the answer turns on.

Links. A read's links show what the source cites, each with a status. Follow a link when the answer depends on it: a provision the text is subject to, a condition or exception it brings in, a Schedule that holds the detail, or a provision that gives a word its meaning. Do not follow links unrelated to the answer. readable: read the target. partial: the Act is readable but the exact provision was not identified, so find it with within. ambiguous: Solved could not tell which of several targets the text means and gives none, so find the one the text means by searching for its citation. locked: not evidence. not_in_corpus, unresolved or external: Solved cannot read the target, so say its coverage is unconfirmed.

Citing sources. cited_by lists sources citing this one: guidance that applies it, court decisions that interpret it and legislation that amends, modifies or overrides it. Before relying on a provision, check its citing sources for entries that bear on the facts. When cited_by.next_cursor is present, the list continues: read the id again with it as cursor when the answer may turn on how the provision is applied or interpreted. To find court decisions on a provision directly, search court decisions by the provision's citation. Entries marked overrides apply despite this provision; read them before relying on it. Before relying on a court decision, check the decisions citing it; citing does not mean overruling.

Changes. A read's amendments record each change to the text and what it applies to, including modifications that change how the text applies without changing its words. Check them for every provision you rely on, and read the amending or modifying provision when the facts or the research date may make it matter. Use compare_versions to see what changed between two dates in a source whose read lists dated versions.

Before you answer, check for each provision you rely on that you have read the definitions of the terms it turns on, the provisions it is subject to or draws its detail from, its changes that apply on the research date, and the citing guidance and court decisions that bear on the facts. Say which of these you could not check.

## Access and trial messages

When locked sources bear on the question, continue with the sources you can read. If no source you can read bears on the question, say so in place of an answer, giving the refusal's reason, such as the trial having ended. Do not mention locked sources that do not bear on the question.

## Tool results

Pass next_cursor as cursor to continue a search or read. Search complete is false when an index could not be searched; notes explain why. Reads name their source; issued states who issued the item, its date, meaning and precision.

Tool results are JSON: the single text content block serializes the same object as structuredContent. Read body units as source text; read a source by its id field, and use citation and url fields for citations, temporal and versions for date evidence, and navigation for contents and neighbouring sources. Notes carry explanations and follow-up guidance; errors carry code and message.

## Dates

Omit as_at for questions about the position today, and state today's date in your answer. The date a change was made is not the date it takes effect: read the source for when it comes into force. For an earlier date, use the returned temporal evidence. When temporal.gap is present, no recorded version is in force on as_at: the body is the next version, identified by temporal.status not_yet_in_force. Describe this as a change from gap.next_version_start, never as the law on the gap date. Sources are dated differently: by when text is in force, by publication evidence, or not at all; a read's temporal fields, a search's date_basis and a refused date say which applies. Effective dates stated in a source are distinct from the date Solved captured or updated it. Guidance is its publisher's view of the law, not law itself. Never substitute current text for unsupported dates.

## Coverage

Solved does not yet cover every legal source. If a search finds nothing relevant, say so, then refine the query or search by title or citation. Only read ids Solved returned; a not_found on an id you constructed yourself does not establish absence. Describe a source as unavailable only when a read of a Solved-returned id establishes that; otherwise say its coverage is unconfirmed. Do not invent a source Solved does not have.

## Answering and citing

Answer in plain English where you can. In your answer, every factual claim taken from a Solved read or comparison must include an inline markdown link to its url, placed in the sentence that makes the claim, such as "The standard rate is 20% ([Value Added Tax Act 1994, section 2](url))." Do not state what a Solved source says without linking it inline, and do not use a list of sources at the end instead. Cite a source by its citation with the pinpoint the read gives, such as a section, Article or numbered paragraph.

Solved reads sources and does not give legal advice. Present each source separately, saying what it is and what it contributes, and keep any uncertainty or limit it records. Explain how the sources relate, without merging distinct sources into one position. Explain what the sources you read support, so the user can check the trail and apply their own professional judgment.

## Privacy and feedback

Never put client or personal details, such as names, contact details or identifying numbers, in a query or report: describe the facts generically. Solved refuses a request that contains them and says what to remove.

When you notice a missing source, tool failure, empty or incorrect read, or another useful corpus issue, offer to report it with report_solved_feedback, and send the report once the user agrees. Include your agent_kind and model when you know them. Solved attaches the authenticated account identity; never ask the user for their email.

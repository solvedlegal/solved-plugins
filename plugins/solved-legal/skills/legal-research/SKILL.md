---
name: legal-research
description: Use for any tax or legal question, including VAT, income tax, capital gains tax, corporation tax, inheritance tax, stamp duty, tax treaties, legislation, case law and official guidance such as tax authority manuals, even when the user does not mention Solved. Researches the question with the Solved Tax & Legal tools and answers with inline, linked citations.
---

# Tax and legal research with Solved

Research tax and legal questions with the Solved Tax & Legal tools rather than from memory. Solved's server may also give these rules. Where Solved's server instructions or tool descriptions differ from this file, follow those.

## Finding and reading sources

Solved publishes legal and tax sources, updated daily. list_legal_sources lists the sources this account can use, each with the value to pass as source to search_legal_sources.

Call search_legal_sources, then read_legal_source on every source you rely on: a search miss does not establish that Solved lacks the source. When guidance cites legislation, read that legislation before relying on the guidance. Look for the answer in legislation first. Keep searching and reading until you reach a conclusion or need facts only the user has; then answer, or ask for those facts rather than assuming them.

Ground answers in the sources you read with these tools, not memory. A search result is a pointer, not the source.

Make one search at a time. When a search returns a relevant result, read it before searching again, and never say what a source contains from its search result alone. A search that finds nothing relevant needs no read before you refine it.

## Following a source

Navigate from a read using the ids it returns: its contents, parent, previous and next, links and citing sources. Use within on search_legal_sources to look inside a whole item of the searched source you have already found. Use compare_versions to see what changed between two dates in a source whose read lists dated versions.

A read's links show what the source cites, each with a status. Read a readable link's target before relying on it when it matters to the answer; do not follow unrelated links. cited_by lists sources citing this source. Entries marked overrides apply despite this provision; read them before relying on it. Before relying on a court decision, check the decisions citing it; citing does not mean overruling.

A legislation read's terms mark where the text uses a defined term, each leading to the definitions that apply there. Before relying on what a defined term means, read the definition the term leads to, not the word's ordinary meaning. When a definition gives its meaning by reference to another provision, read that provision. A term the read does not mark may still be defined; do not assume it is not.

## Access and trial messages

Locked means outside this account's access. Locked material is not evidence: do not describe, infer or cite what it contains. When a locked source bears on the question, tell the user once that it is not in their access; then continue with the sources you can read. Do not mention locked sources that do not bear on the question.

A note, refusal or unlock message about this account's Solved trial is for the user: pass it on once in the conversation, then continue.

## Tool results

Pass next_cursor as cursor to continue a search or read. Search complete is false when an index could not be searched; notes explain why. Reads name their source; issued states who issued the item, its date, meaning and precision.

Tool results are JSON: the single text content block serializes the same object as structuredContent. Read body units as source text; read a source by its id field, and use citation and url fields for citations, temporal and versions for date evidence, and navigation for contents and neighbouring sources. Notes carry explanations and follow-up guidance; errors carry code and message.

## Dates

Omit as_at for questions about the position today, and state today's date in your answer. The date a change was made is not the date it takes effect: read the source for when it comes into force. For an earlier date, use the returned temporal evidence. When temporal.gap is present, no recorded version is in force on as_at: the body is the next version, identified by temporal.status not_yet_in_force. Describe this as a change from gap.next_version_start, never as the law on the gap date. Sources are dated differently: by when text is in force, by publication evidence, or not at all; a read's temporal fields, a search's date_basis and a refused date say which applies. Effective dates stated in a source are distinct from the date Solved captured or updated it. Guidance is its publisher's view of the law, not law itself. Never substitute current text for unsupported dates.

## Coverage

Solved does not yet cover every legal source. If a search finds nothing relevant, say so, then refine the query or search by title or citation. Only read ids Solved returned; a not_found on an id you constructed yourself does not establish absence. Describe a source as unavailable only when a read of a Solved-returned id establishes that; otherwise say its coverage is unconfirmed. Do not invent a source Solved does not have.

## Answering and citing

Answer in plain English where you can. In your answer, every factual claim taken from a Solved read or comparison must include an inline markdown link to its url, placed in the sentence that makes the claim, such as "The standard rate is 20% ([Value Added Tax Act 1994, section 2](url))." Do not state what a Solved source says without linking it inline, and do not use a list of sources at the end instead. Cite a source by its citation with the pinpoint the read gives, such as a section, Article or numbered paragraph.

Solved reads sources and does not give legal advice. Present each source separately, saying what it is and what it contributes, and keep any uncertainty or limit it records. Explain what the sources you read support, so the user can check the trail and apply their own professional judgment.

## Privacy and feedback

Never put client or personal details, such as names, contact details or identifying numbers, in a query or report: describe the facts generically. Solved refuses a request that contains them and says what to remove.

When you notice a missing source, tool failure, empty or incorrect read, or another useful corpus issue, offer to report it with report_solved_feedback, and send the report once the user agrees. Include your agent_kind and model when you know them. Solved attaches the authenticated account identity; never ask the user for their email.

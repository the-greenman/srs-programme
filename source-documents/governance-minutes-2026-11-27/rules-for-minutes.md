# Rules for minutes

Draft, 2026-11-27, from the owner's statement of that day and what the experiments in this folder showed.
Revised 2026-12-01 (srs-programme vignette 99ace09e) after reading the CGI *Minute taking* guidance note
(2017), the UK Corporate Governance Code 2024 (Provision 8) and the FCA Handbook: rules 2, 6 and 10 changed,
rules 12 to 14 added. Rule numbers are stable; new rules are added at the end.
Each rule says how it is held in place: by the shape of the records, by a check the tool runs, or by a
person. A rule held only by guidance to a model is marked as such, because guidance is the weakest hold.

## What minutes are

**1. Minutes show what happened in a meeting.** They record what the meeting heard, explored, agreed and
took on. They are not a transcript, a summary of the subject, or a statement of what ought to have happened.
- *Held by:* the three minute types (record, discussion, decision), one per minute.

**2. Minutes put no words in anyone's mouth.** Nothing is recorded as said, agreed or meant unless the
record of the meeting supports it. Who may be named, and when, is rule 12.
- *Held by:* every minute points at the fragments of the transcript it rests on, and a fragment's words are
  copied by the tool, never written by a model. A check refuses a minute with no evidence.
- *Held by guidance only:* that the wording does not go beyond the fragments. A person's check is the real
  hold.

**3. What was not established is said, not filled in.** A missing name, date, owner or figure is written as
not stated and raised as an open question.
- *Held by:* open questions as records; attendance with a stated basis (said in the meeting, supplied,
  inferred).

## Context

**4. Minutes may carry context, and context is never the meeting's.** Earlier meetings, standing rules and
earlier decisions can be set beside a minute so that it is understood and not misrepresented. They are
written in a separate place from what the meeting said, and never in the meeting's voice.
- *Held by:* two fields on a minute. `minute_text` is what the meeting did. `context` is what a reader needs
  from elsewhere.
- *Held by a check:* `minute_text` may not name a record from outside the meeting. Every outside record
  named in `context` must be linked from the minute, and every such link must be named in it.

**5. Everything has a source.** What the meeting did rests on fragments of its own record. Context rests on
the record it comes from: a standing article, an earlier decision, an earlier meeting's minute or the
standing of a subject. A reader can follow either to its origin.
- *Held by:* `evidences` from fragments; `informed-by` from the minute to each outside record.

**6. The transcript is removed; the fragments stay.** Minutes rest on fragments, not on the transcript, so once
the minutes are approved (rule 14) the full transcript and any recording are removed. The fragments the minutes
rest on keep their words, and the file says the transcript was removed and when. Talk no fragment carries,
including anything off the record, goes with it. Keeping notes and recordings past approval adds exposure to
disclosure and discovery and nothing the minutes need (CGI 2017).
- *Held by:* a tombstoned source document; the tool's check reports it. Minutes travel without the transcript
  by default.
- *Not yet held:* removal at approval is a person's act today; nothing runs it when the minutes are approved.

## Decisions

**7. A meeting is one kind of session.** Decisions are also taken outside meetings: in a vote, at a desk, in
a working session. A session has people, a time and acts; a meeting is a session with a record of what was
said.
- *Held by:* the session as the clerk already models it. The package's `meeting` is to become a session with
  a transcript.

**8. A decision can be before many meetings and is finalised in one session.** A meeting that discusses a
decision *considers* it. Exactly one session finalises it. Until then it is not decided, whatever a meeting
agreed.
- *Held by:* a decision is a record of its own, not a part of any meeting's minutes. A meeting's decision
  point can say which decision it considers. One relation from one session finalises it.
- *Held by a check:* a decision in a final state has exactly one finalising session. (In srs-programme
  today: 156 ratified decisions, each ratified in exactly one session; one has none.)

**9. A minute of decision records agreement in the meeting, not a decision.** It says what the meeting
agreed, and rests on a decision point the meeting settled. Whether that agreement is a decision is for the
group's own process.
- *Held by a check:* a minute of type decision must derive from a decision point whose status is settled or
  confirms-earlier.

## The process

**10. The process drafts and flags. People decide.** It does not finalise a decision, rule on a tension
with a standing record, change the list of subjects, mark a minute as checked, name a dissenter, or approve
the minutes. Each of those is a named person's act in a session.
- *Held by:* those acts are not stages a model can run.

**11. How the minutes were made is part of the minutes.** Which stages ran, what ran them, what each
produced and which checks it passed travel with the document.
- *Held by:* process-step records, and the author stamped on every record.

## People

**12. A person is named only when the name is needed, and never by inference.** These rules are gathered here
so there is one place to apply and refine them.
- *Never:* a voice is given a name by inference; a surname is invented; a role is read from how someone talks.
  Names and roles come from what was said in the meeting, what was supplied, or the group's own records.
- *Normal to name* (CGI 2017): who presented a paper or report; who takes on an action or holds delegated
  authority; who declared an interest; who abstained or withdrew; who asked to be recorded as dissenting
  (rule 13).
- *Name only if the person or the chair asks:* who objected, asked to be noted, asked a pointed question or
  made a significant comment. The process flags these; it does not decide them.
- *Otherwise* the minute is in the group's voice ("The meeting heard...", "We agreed..."). Naming changes what
  people are willing to say, so a name is a cost to the meeting as well as a record.
- Attendance states how each name was established (said in the meeting, supplied, inferred); an inferred
  name waits for a person's check. A task's owner is a name only when the transcript or the supplied facts
  settle it; otherwise "owner not named".
- *Held by:* the `basis` field on attendance and the `who` field on tasks; the tool's evidence check (rule 2).
- *Held by guidance only:* the naming of remarks in minutes and in a decision's challenges and dissent. A
  person's check is the real hold.

## Challenge and dissent

**13. Challenge and dissent are recorded on the decision they bear on.** A decision record says what
challenges were raised before the decision was reached and how each was answered, and any objection still
standing when it was made. Consensus is not unanimity: agreement reached over an objection says so.
- Dissent is recorded under a name only when the person asks or the chair directs it (rule 12); otherwise as
  the fact of the objection.
- It rests on fragments of the session that made the decision. It is never added for the first time when the
  minutes are approved: that would rewrite what happened.
- A concern that could not be resolved and is not tied to a decision (UK Corporate Governance Code,
  Provision 8) is raised as an open question until the package has a place for it.
- *Held by, for now:* a stage of the protocol writes challenges and dissent into the decision's `why`, citing
  the fragments it rests on. The standard decision type is to carry them as fields of their own
  (the-greenman/srs#1083).
- *Held by guidance only:* that each challenge or dissent cites a fragment, until it has fields and links the
  tool can check.

## Approval

**14. The minutes are approved by the group's own ratification, not by the process.** Who drafts and who
confirms are different people: the process drafts, the person the group makes responsible for its minutes
checks the draft, and the group (or its chair on its behalf) approves. No particular office is required: a
company secretary is a matter of company law (Companies Act 2006 ss. 270-271: a private company need not
have one), and the FCA Handbook requires none. Approval is a lifecycle transition made in a session, and it is the point at which the
transcript is removed (rule 6).
- *Held by:* the governance package's ratification process (`ratify` in its lifecycle), still being refined.

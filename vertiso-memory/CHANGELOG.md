# Copyright © 2026. Copyright Vertiso Corporation, all rights reserved.

# Vertiso Memory plugin changelog

## 2.0.1 — 2026-12-30

- Explain in the wrap-up skill that the scope option of remember accepts only
  tagged or user, and that the scope of a wrap-up goes in metadata.

## 2.0.0 — 2026-12-06

- Merge the action and project types and the old measurable intent type into one
  intent type. Stored memories keep their text and ids.
- Rename list_actions, complete_action, and purge_actions to list_intents,
  complete_intent, and purge_intents. A call by an old name works until 2.2.0
  and returns renamed_tool with the new name.
- Accept the types action, project, and objective on a write until 2.2.0, saved
  as intent. A read filter with an old type name finds the new type. A write
  with type intent stores work to do. For a measurable outcome, name the measure
  in the body of the intent. list_intents with measured set to true lists the
  intents that carry a measure, each with its measurable_outcomes.
- Rename the hello keys to open_intents and active_objectives, and remove the
  projects key. Use list_tags for projects.
- Rename the field that says what to do from action to directive, in
  list_intents, complete_intent, and GET /v1/intents.
- Move /v1/actions to /v1/intents and vmem actions to vmem intents. The old path
  and verb work until 2.2.0.
- Rename the web pages: the Actions board is the Intents board at /intents, and
  the old Intents page is Objectives at /objectives.
- Add the paused status. Paused work is not closed and is not in the open work.
  complete_intent with status paused sets it, and list_intents with status
  paused lists it. An intent that the text says waits on something starts as
  blocked, with blocked_on.
- Update the checkpoint and wrap-up skills for the one work type. A project is
  an intent memory that declares a project tag.

## 1.8.0 — 2026-11-30

- Add related_memories to get_memory and GET /v1/memories/:id: up to five
  memories that describe the same thing as part of this one, supersede part of
  it, or that this one supersedes, each with a one-sentence share of this
  memory's fragments. A supersession follows its chain to the latest memory.
- Add the compare_with parameter to get_memory and GET /v1/memories/:id. It
  returns each side's same_instance, superseded, supersedes, and unique share,
  and the texts behind the direct links between the two memories.
- Add related_summary to list_recent, search, GET /v1/memories, and POST
  /v1/search rows when another memory relates.
- Tell agents to write what is true now with remember, even when an older memory
  says otherwise, and to use update_memory only to correct a wrong record. The
  system shows memories that describe the same thing or replace each other; it
  never changes the older memory.
- Show the same relations on the web memory page and in vmem show, vmem ls, and
  vmem search. vmem show --compare <id> shows the pair detail.

## 1.7.0 — 2026-11-19

- Nest tags of every type up to four levels. In a typed tag the first colon ends
  the type and each later colon makes one more level (project:atlas:api). A
  typed path makes each missing level.
- Store a typed slash as a dash, for every type. project:atlas/api is now the
  flat tag atlas-api, not a child of atlas. Write project:atlas:api for the
  child.
- Return notices from remember, update_memory, handoff, POST /v1/memories, PATCH
  /v1/memories/:id, and POST /v1/handoff: too_deep for a path over four levels
  (no tag is made), and slash_is_not_a_level with a hint for the child form.
- Address a child card as knowledge/project/atlas:api. The old atlas/api address
  still reads the same card.

## 1.6.0 — 2026-11-13

- Declare a project by writing a memory of type project with the project tag,
  whose title's first words (up to a colon or dash) are the name. A tag you or
  an agent states does not confirm a project tag; a declaration does, or merging
  a confirmed tag into it. An undeclared project name in tags applies as
  proposed.
- Return project_tags from remember, update_memory, POST /v1/memories, and PATCH
  /v1/memories/:id.
- Add list_tags, GET /v1/tags, and vmem tags ls, with type, state, query,
  archived, limit, and offset.
- Name your declared projects in hello: five most recent, twenty with verbose,
  and the list_tags call for the rest.
- Treat a tags value with no type as your existing tag of that name, or else as
  a topic.

## 1.5.0 — 2026-11-07

- Start an action found in a memory not typed action as suggested; an action in
  a memory typed action opens directly. Changing a memory's type to action opens
  its suggested actions.
- Leave expired suggested actions and closed actions older than your Settings
  windows out of list_actions, GET /v1/actions, and vmem actions; nothing is
  deleted.
- Add suggested_within_days, closed_within_days, and include_expired to
  list_actions and GET /v1/actions, and --suggested-within-days,
  --closed-within-days, and --include-expired to vmem actions.
- Retire parking: hello no longer returns a parked count, and work parked and
  vmem actions --parked are accepted and ignored until a later release removes
  them. purge_actions deletes closed actions only.

## 1.4.0 — 2026-11-04

- Add the blocked status: complete_action takes status blocked with a required
  needs line saying what the agent needs from you.
- Add vmem block ID --needs TEXT, the CLI form of the same write.
- List blocked work in hello as waiting_on_you, each item with what it needs;
  vmem hello prints it as Waiting on you.
- Return open work by default from list_actions, GET /v1/actions, and vmem
  actions: open, blocked, and in_progress. Pass work or status for suggested,
  parked, or closed actions. overdue, undated, and older_than keep their own row
  sets.
- Add status_changed_by (user, the agent's source, or a job's label) and
  needs_from_user to every action result.

## 1.3.2 — 2026-10-09

- Return hello_version 2 from hello: connection ({id, name}, or null) replaces
  agent, REST hello no longer returns session_token, and the name input is
  ignored.
- Author each write by the connection that made it, or by you; a client can no
  longer choose or rename its author.
- Teach each skill's CLI fallback to run vmem --agent CLIENT COMMAND, with the
  client filled in per package; update vmem first (curl -fsSL
  https://memory.vertiso.ai/install.sh | sh), because older builds reject
  --agent.
- vmem mcp install creates a named connection for each client it sets up on the
  vmem bridge (not JetBrains); every vmem command accepts --agent.
- Build the VS Code extension with @vscode/vsce 4.0.0 (build tool only; no
  runtime change).

## 1.3.1 — 2026-09-30

- Use 'skip the CSV report' in the wrap-up example across all plugin packages.

## 1.3.0 — 2026-08-28

- Add include: ["constraints"] to recall — task-scoped rule rows in the same
  call as context.
- Add synthesis: false to recall — retrieval facts only, answer omitted,
  confidence "none".
- Declare the constraints section and its row shape in recall's output schema.
- Teach the one-shot in the hello primer's constraints pointer.
- vmem recall gains --constraints and --no-synthesis.

## 1.2.0 — 2026-08-28

- Lead the hello primer with user_agent_instructions and pinned standing rules.
- Replace the primer's static contract with the vertiso-memory://contract
  resource.
- Ship count-honest intent and action indexes with overdue and undated tallies.
- Inherit user-asserted root tags onto fragments as deterministic taggings, so
  each rule carries its tags.
- Reuse a just-started agent session instead of minting one per hello,
  collapsing double-fired SessionStart hooks.
- Stamp primer_version: 2 so clients can detect the new shape.

## 1.1.1 — 2026-08-21

- Audit touched actions, intents, and projects for witnessed completion at
  wrap-up.
- Complete finished actions with complete_action; archive finished intents and
  projects with explicit completion.
- Keep a project active while any in-scope work remains open, closing only its
  finished children.
- Report actions completed and projects archived alongside intents archived.
- Refresh checkpoint skill references to the full closure set.

## 1.1.0 — 2026-08-05

- Teach the wrap-up skill to record durable follow-ons as actions instead of new
  intents.
- Reserve new-intent proposals for measurable outcomes to achieve or maintain.
- Refresh checkpoint skill references to the intents-and-actions work model.

## 1.0.0 — 2026-07-12

- Repair Codex marketplace discovery and document the complete install flow.
- Clarify full-plugin and MCP-only installation paths for Cursor and Codex.
- Add opt-in diagnostics for the Claude Code SessionStart hook.
- Advertise exact MCP input and output schemas on protocol 2025-06-18.
- Ship plugin payload documentation, licenses, changelogs, and release guards.
- Ship approved canonical V-in-circle artwork across web, Cursor, and Codex
  surfaces.
- Disclose global availability for adults 18+ where permitted and supported,
  subject to sanctions, export controls, and applicable AI and data laws.
- Disclose deliberate memory capture, verbatim preservation, and responsible-use
  controls.

## 0.2.1 — 2026-07-11

- Publish the initial Claude Code, Cursor, and Codex plugin packages.

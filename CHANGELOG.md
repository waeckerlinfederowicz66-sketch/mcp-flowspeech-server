# Changelog

## 0.3.1

- Add `mcpName` (`io.flowspeech/mcp-flowspeech-server`) and `server.json` manifest for Official MCP Registry (`registry.modelcontextprotocol.io`) publication.

## 0.3.0

- Allow one-call generation with an automatic UUID that reuses the same job for unchanged speech after a timeout or restart. Use a fresh explicit UUID to generate a new recording of the same speech.
- Support arbitrary speaker labels and ordered segments while retaining legacy `Speaker1:` / `Speaker2:` scripts.
- Add explicit server-side cancellation through `flowspeech_cancel_job`.
- Stage validated WAV files before saving, preserve existing destinations by default (including filesystems without hard links), and add opt-in `overwrite` for existing regular files.
- Back off pending-job polls from 1 to 2, 3, then 5 seconds while honoring a longer `Retry-After`.
- Document emotion cues, timed pauses, and setup for Claude Code, Cursor, and Claude Desktop.

## 0.2.1 - 2026-10-27

- Filter reflected credentials and unknown diagnostic fields on read-only tools and terminal-job errors.
- Preserve validated request/job identifiers and existing recovery behavior.
- Restrict published files and verify clean directory-publish metadata before release.

## 0.2.0

- Breaking: require a caller-known request_id on both generation tools and the client generate method.
- Add the local, credential-free flowspeech_new_request_id tool; allow flowspeech_get_job lookup by request UUID.
- Validate allowed fields, types and output paths before paid submission; preserve atomic no-overwrite and recovery IDs on save failures.
- Preserve caller-known recovery across MCP timeout/cancellation without cancelling paid server jobs.
- Validate all result metadata, usage, normalized request/job correlation and complete PCM WAV chunk structure.
- Honor received Retry-After after interrupted bodies and enforce at least five seconds on status retries.
- Run source and stdio regressions again against the inspected packed artifact before publishing.

- Migrate generation to public API v1 asynchronous jobs and credential-free WAV downloads.
- Require a developer API key and Node.js 20.3 or newer.
- Retrieve voices from the API; add quota and job-status tools.
- Preserve original tool names and convert labelled dialogue to ordered speaker segments.
- Add bounded retries with stable UUIDs, Retry-After handling, operation deadlines, abort support and recovery IDs.
- Reject credential-bearing URLs, API redirects, malformed jobs, missing/deleted results and oversized or invalid audio.
- Save files privately without overwriting existing recordings; expand home-directory paths.
- Add unit and built-stdio tests without credit-consuming production requests.

# AI updates check: 2026-12-28

## ChatGPT app

Source: https://help.openai.com/en/articles/6825453-chatgpt-release-notes

- December 23, 2026
- Add sound to your projects in ChatGPT and Codex
- You can now use text prompts to generate and layer realistic sound effects, ambience, instrumental music, and speech in Codex and Work in ChatGPT.
- Add sound to an existing project or create something new. Try asking “Add quiet rain throughout the scene and a creak when the door opens.”
- Sound generation is rolling out globally to all paid ChatGPT plans on web and desktop. In ChatGPT, higher reasoning is required. This feature isn’t currently available through the API.
- Learn more about generating sound in ChatGPT and Codex.
- December 22, 2026
- Your dot can follow along in meetings
- With everyone’s permission, your dot can now follow along and transcribe meetings, so it can help with action items. Your dot uses your computer’s audio, so it doesn’t join the meeting as a participant.
- While you’re talking, you can message your dot privately to ask questions like “Did we agree to send the whole deck to the client or just the pricing slide?” Your dot can also offer to help with things you’ve promised to do. For example, if you say you’ll send the updated pricing audit by Friday, it can follow up proactively with a draft of the audit for your review.
- When you stop recording, your dot gives you meeting notes and a list of action items, and those are stored in ChatGPT Space.
- We’re rolling this out to eligible ChatGPT Business, and Enterprise users globally in the desktop app on the macOS desktop app. On Enterprise, workspace admins need to enable the feature first.

## Claude app

Source: https://support.claude.com/en/articles/12138966-release-notes

- Dec 22, 2026
- Projects can now message each other
- You can now let one project message your other projects, in beta on Pro, Max, and Ultra plans.
- BetaProjectsClaude+2
- Dec 21, 2026
- You can now choose a model and effort level in Claude Duet
- Pick a model and effort level for Claude Duet on Pro, Max, and Ultra plans and, where your organization allows it, on Team plans.
- ClaudeClaude DuetIndividual+1
- Better time estimates in Claude Opus 5.6 and Claude Sonnet 5.6
- Claude Opus 5.6 and Claude Sonnet 5.6 now give more realistic estimates of how long their own work will take.
- Claude PlatformClaude OpusClaude Sonnet+2
- Claude Opus 5.6 and data retention
- How data retention works with Opus 5.6 for businesses. Consumer plans don't change.
- Claude PlatformClaude OpusEngineering+1
- Thinking is always on in Claude Sonnet 5.6
- Claude Sonnet 5.6 always has thinking on, so update any requests that skip up-front thinking before you switch.
- Claude PlatformClaude SonnetEngineering+1
- Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6
- Structured outputs no longer guarantee a schema match on Claude Opus 5.6 and Claude Sonnet 5.6, so update your app before you switch models.
- Thinking summaries no longer stream on Claude Opus 5.6 and Claude Sonnet 5.6
- On Claude Opus 5.6 and Claude Sonnet 5.6, each summary of Claude's thinking now arrives all at once.
- Introducing Claude 3D Builds, now in beta
- Describe an object you want to make, and Claude designs a 3D model you can refine, test, and build.
- Claude Opus 5.6 and Claude Sonnet 5.6
- Claude Opus 5.6 and Claude Sonnet 5.6, smarter models for everyday coding and professional work, are now available.
- Generally availableClaudeClaude Platform+7
- Admin API now returns Claude Academy enrollments
- Through the Admin API, eligible Claude Enterprise organizations can now read their current members' Claude Academy enrollments, status, and completion dates for courses that count toward the organization.
- Generally availableAdmin controlsClaude+2
- The experimental advisor in Claude Code turns off in January
- Starting January 5, 2027, the experimental advisor feature turns off when you use Claude Code through Anthropic's own API and apps, and for now you can turn it back on with an environment variable.
- DeprecatedClaude CodeIndividual+3

## Claude API

Source: https://platform.claude.com/docs/en/release-notes/overview.md

- December 22, 2026
- Claude Enterprise cost and usage reports can now have `null` in `model`, `product`, and `context_window`. This applies to data from November 1, 2026 (UTC), in the [Usage and Cost Analytics API] and the [Claude Enterprise Analytics API]. Update your integration to accept these values. See [Working with the API].
- These reports now show some costs during the month instead of after it closes. They aren’t new charges. November and December 2026 totals can be higher than in reports that you saved earlier. Request both months again and replace your saved rows.
- The [Claude Tag API] can now manage a Claude Tag Bundle’s service credentials and allowed or blocked domains. The endpoints are in beta for Claude Enterprise organizations and require the `experimental-claude-tag-2026-10-21` beta header. Existing Enterprise Admin API keys with the `write:claude_tag` scope can make these changes. See [Manage a Claude Tag Bundle’s credentials] and [Manage a Claude Tag Bundle’s domains].
- We’ve launched Resumable Messages in beta with the `resumption-2026-10-08` beta header. A response that stops at `max_tokens`, at the server timeout, or with `pause_turn` can return a resumption token. The client can send the complete blocks back with the token, and Claude continues from where it stopped. See [Resumable Messages].
- December 21, 2026
- We’ve launched **[Claude Opus 5.6]** (`claude-opus-5-6`), built for long-running agentic coding and knowledge work. It costs $4 USD per MTok of input and $20 USD per MTok of output. The model is available on the Claude API, [Amazon Bedrock (`bedrock-runtime`)], [Claude Platform on AWS], [Claude Models on Google Cloud (Anthropic managed)], [Claude Models on Google Cloud (Google managed)], and [Claude in Microsoft Foundry]. To get started, see [What’s new in Claude Opus 5.6] and [Prompting Claude Opus 5.6].
- Claude Opus 5.6 requires 30-day data retention unless your organization is eligible to use it with zero data retention (ZDR). If you use ZDR or a cloud platform, [check that you meet the data retention requirement].
- Code written for Claude Opus 5.5 can break on Claude Opus 5.6, for example, if it edits a conversation’s system prompt, tools, or earlier messages. On the new model, [thinking summaries arrive after the reasoning ends], so if you show them live, add another progress indicator. Before you switch, work through the [Claude Opus 5.6 migration checklist].
- We’ve launched **[Claude Sonnet 5.6]** (`claude-sonnet-5-6`), built for well-scoped coding, agent, and enterprise workloads. It costs $2 USD per MTok of input and $10 USD per MTok of output. The model is available on the Claude API, [Amazon Bedrock (`bedrock-runtime`)], [Claude Platform on AWS], [Claude Models on Google Cloud (Anthropic managed)], [Claude Models on Google Cloud (Google managed)], and [Claude in Microsoft Foundry]. To get started, see [What’s new in Claude Sonnet 5.6] and [Prompting Claude Sonnet 5.6].
- On Claude Sonnet 5.6, thinking is always on and the default [effort] is `medium`. If you rely on Claude Sonnet 5.5’s `high` default, test several levels and set one explicitly.
- Code written for Claude Sonnet 5.5 can break on Claude Sonnet 5.6, for example, if it turns thinking off or edits a conversation’s system prompt, tools, or earlier messages. On the new model, [thinking summaries arrive after the reasoning ends], so if you show them live, add another progress indicator. Before you switch, work through the [Claude Sonnet 5.6 migration checklist].
- In rare cases on models later than Claude 5.5, a response with [structured outputs] or [strict tool calls] can stop with the new stop reason [`schema_enforcement_failed`]. It means that the output didn’t match your schema. Before you switch models, handle this stop reason in your code, update your SDK, and see [Troubleshooting structured outputs] and [Nonstandard keywords].
- Claude Enterprise organizations can now use the Admin API to read which members took which [Claude Academy] courses and who completed them. The endpoint takes an Enterprise Admin API key with the `read:academy` scope. It isn’t available to organizations with HIPAA readiness enabled. See [Read Claude Academy enrollments with the Admin API].
- On [Claude Models on Google Cloud (Anthropic managed)], we’ve launched [fast mode] for Claude Opus 5.6. To get faster output at [premium pricing], set `speed: "fast"`.
- On [Claude Models on Google Cloud (Google managed)], we’ve launched [fast mode] for Claude Opus 5.6. To get faster output at premium pricing, set `speed: "fast"` on a Messages API request. [Google Cloud sets the prices].
- We’ve launched [thinking titles] in beta on Claude 4 and later models. These short status lines show your users what Claude is working on while it thinks. To get them in place of the thinking summary, set `thinking.display` to `"titles"` on a streaming request with the `thinking-display-titles-2026-12-01` beta header.
- We’ve retired the Claude Sonnet 4.5 model (`claude-sonnet-4-5-20250929` and `claude-sonnet-4-5`) on the Claude API. All requests to this model on the Claude API will now return an error. We recommend upgrading to Claude Sonnet 5.5. To check which dates apply on other platforms, see [Model deprecations].
- We’ve removed [fast mode] for Claude Opus 4.8. Requests to `claude-opus-4-8` with `speed: "fast"` now return an error. Claude Opus 4.8 itself remains available. To stay on it, remove `speed` from your requests to that model. To continue using fast mode, migrate to Claude Opus 5.5 and keep `speed: "fast"`. See [Availability of fast mode].
- We announced the deprecation of the Claude Opus 4.5 model (`claude-opus-4-5-20251101` and `claude-opus-4-5`), with retirement on the Claude API scheduled for January 22, 2027. We recommend migrating to Claude Opus 5.5. To check which dates apply on other platforms, see [Model deprecations].
- Code written for Claude Sonnet 5 can break on Claude Sonnet 5.5 in five ways. To turn off up-front thinking, send `thinking: {"type": "between_tools"}` instead of `"disabled"`, at `high` effort or below. Forced tool use (`tool_choice` types `any` and `tool`) returns a 400 error. Thinking blocks are tied to the model and the conversation. On the Claude API and Claude Models on Google Cloud (Google managed), the earlier `computer_20251124` computer use tool isn’t accepted. The advisor tool rejects Claude Opus 4.8, Claude Opus 4.7, and Claude Sonnet 5 as advisors. See [Claude Sonnet 5.5] for specifications. For model-specific prompting patterns, see [Prompting Claude Sonnet 5.5].
- We’ve launched **Claude Opus 5.5** (`claude-opus-5-5`), a model for long-running agentic coding and knowledge work. It has a [1M token context window], 128k max output tokens, and always-on [adaptive thinking], at $4 / $20 USD per MTok (Claude Opus 5 is $5 / $25 USD). Claude Opus 5.5 is available on the Claude API, [Claude in Amazon Bedrock], [Claude Platform on AWS], [Claude Models on Google Cloud (Google managed)], and [Claude in Microsoft Foundry]. See [Claude Opus 5.5] for specifications.
- On Claude Opus 5.5, thinking can’t be disabled: `thinking: {"type": "disabled"}` and `thinking: {"type": "enabled", ...}` return a 400 error. Omit the `thinking` field and control thinking depth with the [effort parameter]. `tool_choice` types `any` and `tool` also return a 400 error, as on Claude Fable 5.1; use `auto` with [strict tool use]. On the Claude API and Claude Models on Google Cloud (Google managed), [computer use] on this model requires the `computer_toolset_20260801` toolset. The earlier `computer_20251124` tool returns a 400 error there. On Amazon Bedrock, `computer_20251124` keeps working.

## OpenAI API

Source: https://developers.openai.com/api/docs/changelog

- Share live video in a voice session
- Set `session.model` to `gpt-live-1.2` and [add video to your WebRTC connection]. Ask the model a question about what’s on camera.
- Test an organization webhook
- Use an Admin API key to [create an organization webhook endpoint] and [send a test event]. Read `status_code` to check how your server responded.
- Check an agent’s work
- In the Agents API public beta, [set a session outcome] with criteria the evaluator can check. Set `outcome.max_iterations` to `2` to allow one revision if the first verdict is `needs_revision`.
- GPT-6.3 Astra
- Send a recording to the Responses API and ask what happened between two lines of dialogue. GPT-6.3 Astra can hear sounds a transcript leaves out. For video, add the `video_read` tool so the model can inspect individual frames.
- [Start building with GPT-6.3 Astra →]
- Find an interruption with audio understanding
- Ask GPT-6.3 Astra what interrupted a speaker, then check the timestamp against the recording.
- <summary>Try the audio request</summary>
- 1. Download the [sample MP3] and [upload it] with `purpose=user_data`. Copy the returned file ID.
- 2. Replace `file-abc123` with that ID and send this body to [`POST /v1/responses`]:
- "model": "gpt-6.3-astra",
- "role": "user",
- "content": [
- { "type": "input_audio", "file_id": "file-abc123" },
- "type": "input_text",
- "text": "What sound interrupted the speaker? Give the time and describe what happened next."
- 3. Read the answer in the assistant message. [Play the clip] and check the timing: a doorbell rings about four seconds in, and the speaker pauses.
- For a follow-up, reuse the file ID with a new question. [Delete the file] when you're done.
- Check the frames returned by video understanding
- Find the first bounce in a tennis rally and check which frames GPT-6.3 Astra saw around that time.
- <summary>Inspect a video request and its frames</summary>
- 1. Download the MP4 from the [video guide] and [upload it] with `purpose=user_data`. The rally is AI-generated.
- 2. Replace `file-abc123` with the video file ID and send this body to [`POST /v1/responses`]. Set `execution` to `server` on both the tool and the video reference.
- "tools": [{ "type": "video_read", "execution": "server" }],
- "type": "input_video_reference",
- "execution": "server",
- "file_id": "file-abc123"
- "text": "Find the first visible bounce. Give its time and describe where the ball landed. If you can’t tell, say why."
- 3. In `output`, find the `video_read_call` items. For each frame request, compare `start_seconds` and `end_seconds` with the bounce time in the answer. Match the call to its `video_read_call_output` by `call_id`. Look in `output.frames` on the result and read each frame’s `timestamp_seconds`. If the result is missing or contains only a diagnostic message, you can’t verify frame coverage.
- A requested interval doesn't show which frames came back. If the bounce falls between samples, [ask for a closer look] and check the result against the clip. [Delete the file] when you're done.
- Test a tournament schedule with persistent reasoning
- Ask GPT-6.3 Astra for a 28-match tennis schedule, then check that each player changes courts every round and never faces the same opponent twice.
- <summary>Generate and check a schedule</summary>
- 1. In the [persistent reasoning beta], use the hosted `clock` tool and omit `reasoning.effort`. The only supported deadline is `24h`. The model can finish sooner, but it can also use more tokens than a standard request. [Compare costs] before running a longer task.
- 2. Send this body to [`POST /v1/responses`]:
- "background": true,
- "input": "Schedule eight players A through H for seven rounds of singles. Each player plays once per round and faces every opponent once. Each player must use all four courts, never the same court in consecutive rounds. Check your schedule. Return one row per round, with four pairs in court order, like AB CD EF GH.",
- "tools": [{ "type": "clock" }],
- "reasoning": { "experimental": { "persistent": { "deadline": "24h" } } }
- 3. Save the response ID. While the status is `queued` or `in_progress`, [poll] with [`GET /v1/responses/{response_id}`]. If the [deadline expires], check for `incomplete_details.reason` set to `reasoning_deadline_exceeded`.
- 4. When the status is `completed`, check the schedule in the assistant message. Each row should contain A through H exactly once. Sort the letters in each pair so `BA` and `AB` count as the same match. You should have 28 distinct pairs. Track each player’s court number by round. All four courts should appear, with no consecutive repeats.
- Set a monthly spend limit on one API key
- Use the Admin API to set a $100 monthly limit on a test key without changing the production key in the same project.
- <summary>Set the limit with the Admin API</summary>
- 1. Get the test key’s ID from [List project API keys]. Use the ID, not the secret key, in the URL.
- 2. With an [Admin API key] that can write project API keys, send this body to [`POST /v1/organization/projects/{project_id}/api_keys/{api_key_id}`]. Set `threshold_amount` in cents.
- "spend_limit": {
- "threshold_amount": 10000,
- "currency": "USD",
- "interval": "month"
- 3. Check that the returned key has `spend_limit.threshold_amount` set to `10000`. An `inactive` enforcement status means the key isn’t blocked, not that the limit is off.
- When `spend_limit.enforcement.status` is `enforcing`, requests using the test key return HTTP 429 with `api_key_spend_limit_exceeded`. Enforcement can lag, so spending can exceed the limit. [Project and organization limits] still apply to both keys.
- You can also [set the limit in the dashboard] or [restore traffic after a 429].
- Choose a discounted completion window in the Responses API
- Set `background_options.completion_window` to `8h` for a 40% discount on Standard token rates for a background request.
- <summary>Submit and poll a background request</summary>
- …and 34 more lines. Open the source page to read everything.

## Next step

For each new feature, check if it appears in the Claude API or OpenAI API section. If it does, Sabeel can add it. See docs/UPDATES.md for the ready prompt.

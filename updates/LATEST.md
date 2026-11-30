# AI updates check: 2026-11-30

## ChatGPT app

Source: https://help.openai.com/en/articles/6825453-chatgpt-release-notes

- November 23, 2026
- GPT-6.2, now in the chat tab
- We’re rolling out a version of GPT-6.2, optimized for the chat tab, for Plus, Pro, Business and Enterprise tiers. It’s better at handling more complex requests that involve following detailed instructions or finding information online. If you’re comparing hotels for a weekend trip, it can help you weigh trade-offs like price and location and recommend the one that best fits your priorities.
- It’s also better at knowing when to follow up. For example, if you ask whether something is on sale, ChatGPT can offer to let you know when the price drops.
- Better at understanding images and following instructions
- GPT‑6.2 is better at answering questions about the images you share. In our tests in the Chat tab, it scored 71.7% on image understanding, up from 47.4% for GPT‑6.
- On especially challenging prompts, GPT-6.2 followed instructions 78.1% of the time, up from 62.5% for GPT-6.
- At the lowest reasoning setting we tested, GPT‑6.2 scored 65% on an internal evaluation of expert-level tasks, up from 52% for GPT‑6.
- GPT‑6.2 was also better at finding answers to difficult questions on the web. On an internal version of BrowseComp, it outperformed GPT‑6 at all four reasoning settings. At Extra high, GPT‑6.2 scored about 10 percentage points higher (64.5% vs. 54.4%).
- Deploying GPT-6.2 safely
- GPT‑6.2 shows significantly improved performance on our teen safety evaluations, with the largest gains in emotional reliance, disordered eating, and age-restricted goods, services, and dangerous activities. In evaluations of policy compliance in challenging conversations, responses met our safety policies 91–94% of the time, up from 77–80% for GPT‑6. Read more in our system card.
- GPT‑6.2 starts rolling out globally to ChatGPT Plus, Pro, Business and Enterprise tiers today in the Chat tab. Enterprise availability depends on workplace admin settings. GPT‑6.2 in ChatGPT is powered by a version of GPT‑6.2 Sol for Plus, Pro, Business, and Enterprise tiers, and is tuned for everyday conversation. This update applies to the Chat experience in ChatGPT. The models powering Work and Codex are not changing as part of this release.

## Claude app

Source: https://support.claude.com/en/articles/12138966-release-notes

- November 24, 2026
- Monthly recap is out of beta
- The monthly recap (Reflect, in Settings) is now out of beta for Free, Pro, Max, and Ultra plans on the web, Claude Desktop, and Claude for iOS and Android. Recaps can now draw on your Claude Code sessions and Claude Cowork tasks in the cloud, and you can delete your stored recaps from the page. For more information, see See your monthly recap.
- Install artifacts as apps (beta)
- You can now install an artifact that Claude makes for you as an app on your Mac or Windows computer. It gets its own window and icon, opens like any other app, and can even interact with the operating system the way any other app might. This feature is currently in beta. For more information, see Install an app as an artifact.
- Send files to connected apps and save files from them (beta)
- Claude can now send a file to an app you've connected, or save a file that the app offers. File transfers with connectors are rolling out gradually in beta on Pro, Max, and Ultra plans, and on Team and Enterprise plans when an owner turns them on. For more information, see Send files to connected apps and save files from them.
- Use Claude Cowork on web, desktop, and mobile

## Claude API

Source: https://platform.claude.com/docs/en/release-notes/overview.md

- November 23, 2026
- A fix is live for an undercount of web searches in the [List User Activity] endpoint of the [Claude Enterprise Analytics API]. The top-level `web_search_count` did not count every search tool that Claude uses in chats, so it left out some searches. It now includes them, so it can be higher. Most of the added searches come from [Chat and Cowork unified].
- The web search fix applies to data for November 17, 2026 (UTC), and later, so counts that you already pulled for those days can change. It does not recount earlier days.
- A fix is live for an undercount in the [Get Connector Usage] endpoint of the [Claude Enterprise Analytics API]. In chats that the [session counting change] reached, `individual_auth_distinct_user_count` and `managed_auth_distinct_user_count` left out users who used a connector. For most organizations, these counts now include most of those users. They can be higher, and can show a number where they used to be `null`.
- The connector fix applies to data for November 19, 2026 (UTC), and later, so counts that you already pulled for those days can change. It does not recount earlier days.
- On November 24, 2026, a fix for an undercount of project activity in the [Claude Enterprise Analytics API] will go live. The [Get Chat Project Usage] endpoint leaves out some messages in project chats. One example is messages sent after a chat moves into a Cowork cloud session. After the fix, it will count most of those messages. `message_count`, `distinct_conversation_count`, and `distinct_user_count` can then be higher, and more projects can appear in the results.
- The [List User Activity] endpoint will change in the same way when you filter by `project_id`. `message_count` and `distinct_conversation_count` can be higher, `last_activity_date` can be later, and more users can appear. Without the filter, some of these messages count in `chat_cowork_unified_metrics.sessions.message_count`. So the chat `message_count` for a user can be higher with the filter than without it.
- The project fix will apply to data for November 20, 2026 (UTC), and later, so counts that you already pulled for those days can change. It does not recount earlier days.
- We announced the deprecation of the Claude Opus 4.5 model (`claude-opus-4-5-20251101` and `claude-opus-4-5`), with retirement on the Claude API scheduled for January 22, 2027. We recommend migrating to Claude Opus 5.5. See [Migrating from Claude Opus 4.5 or earlier]. To check which dates apply on other platforms, see [Model deprecations].
- We’ve launched [Enterprise Frontier Safeguards] (EFS) in beta on Claude Platform, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed). EFS is Zero Data Retention (ZDR) for eligible organizations that use [Claude’s most capable models]. Anthropic doesn’t retain your prompts and responses. Encrypted copies of them, called Sealed Safety Data, go to a bucket in your own cloud account. A workspace on Anthropic-managed storage isn’t on EFS, because Anthropic stores that workspace’s Sealed Safety Data. To get access, see [Setup guide].
- We’ve added two event types to [organization webhooks], which are in beta. We send `external_storage.failed` when a bucket that you use as [customer-owned storage] fails our daily check, and `external_storage.recovered` when it passes again.
- November 20, 2026
- The [Claude Enterprise Analytics API] has a new rule for when a chat in [Chat and Cowork unified] counts as a session.
- New rule:** A session starts the first time on a UTC day that Claude successfully runs a Bash command, creates a file, or edits a file in the chat. It ends when that day ends.
- Previous rule:** A chat counted as a session after it moved into a Cowork cloud session (a sandbox where Claude runs code), including on later days. Uploading some types of files could cause that move.
- Rollout:** The change reaches chats gradually, and existing chats can change later than new ones. Until then, a chat follows the previous rule. Activity from before then is not recounted. The API does not show which rule a chat follows.
- In [List User Activity], these counts can change. `chat` and `sessions` are the objects in `chat_cowork_unified_metrics`.
- Sessions:** `sessions.distinct_session_count` can be higher, or lower for some users.
- Messages:** They count in `chat` before the session starts and in `sessions` after. `message_count` can be higher or lower in each.
- Chats:** `chat.distinct_conversation_count` can be higher. A chat counts there on each day that it gets a message, even one that counts in `sessions`.
- Tool actions and file edits:** They count in `sessions` during the session. `action_count` and `file_edit_count` can be higher or lower.
- Connectors:** In most chats, `connectors_used_count` and `distinct_connectors_used_count` split the same way as messages. Added up across both objects, each can be higher or lower.
- Skills and plugins:** Their use counts in `sessions`, even on a day with no session.
- Artifacts:** Counts can move between `chat` and `sessions`.
- For chats that the change reached, the API does not get the names of some skills and plugins that Anthropic did not make, such as your own.
- List User Activity:** `distinct_skills_used_count` can leave out these skills. Added up across both objects, it can be lower.
- [Get Skill Usage]:** Spend for these skills can leave out these chats. `estimated_overage_spend` can be lower, and `attributed_list_price` can be lower or `null`.
- [Get Plugin Usage]:** These plugins can appear under the `plugin_name` value `third-party`.
- In [Get Connector Usage], `individual_auth_distinct_user_count` and `managed_auth_distinct_user_count` can leave out some users of chats that the change reached, so they can be lower.
- Other counts from the connector, skill, and plugin usage endpoints can be higher or lower.
- November 4, 2026
- We’ve added [error codes] to the SDK so you can handle one cause of an error without parsing the response body. Each API error now carries the API’s error code, message, and details, and each error code has its own exception class (in Go, a constant). To use error codes, update to the [latest version of the SDK]. See [Handle errors].

## OpenAI API

Source: https://developers.openai.com/api/docs/changelog

- Feature · Model: gpt-6.2-astra-healthcare · Model: gpt-6.2-sol-healthcare · Model: gpt-6-astra-healthcare · Model: gpt-6.1-sol-healthcare · API: v1/responses
- Released [Healthcare model configurations] for the Responses API, pairing select OpenAI models with a harness tailored to clinical questions. When the model uses [web search], it searches a dedicated index of medical sources.

## Next step

For each new feature, check if it appears in the Claude API or OpenAI API section. If it does, Sabeel can add it. See docs/UPDATES.md for the ready prompt.

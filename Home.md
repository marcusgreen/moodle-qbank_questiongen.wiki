# qbank_questiongen User Guide

This guide shows end users (teachers and course editors) how to generate AI‑powered questions with the `qbank_questiongen` plugin in Moodle.

## Prerequisites

- The site administrator has installed and configured the **local_ai_manager** plugin and set up at least one AI tool (LLM) for text‑to‑text and, if needed, image‑to‑text conversions.
- The site administrator has defined one or more generation **presets** via the plugin settings page.
- You have **editing** permission in the target question category or course.

## Accessing the Question Generator

Once the plugin is enabled, you can launch the AI question generator from the Question Bank:

1. Navigate to **Course administration > Question bank**.
2. Click **Generate AI questions** in the left menu.

![Generate AI Questions navigation](docs/images/qbank_questiongen_navigation.png)

## Generating Questions

The generation form lets you select between three modes:

| Mode                | Description |
|---------------------|-------------|
| **Topic**           | Enter a short topic. The AI uses its training data to create questions on that topic. |
| **Provide content** | Paste any text content (e.g. article, lecture notes). The AI will only use that text. |
| **Course contents** | Select activities from your course (pages, files, lessons, etc.). The plugin extracts the text and uses it exclusively. |

![Story form screenshot](docs/images/qbank_questiongen_storyform.png)

### Form fields

- **Preset**: Choose a predefined prompt setup (primer, instructions, example).
- **Number of questions**: How many questions to generate.
- **Add prefix**: (Optional) Prepend a custom identifier to each generated question name.
- **Send existing questions as context**: Instructs the AI to avoid duplicating questions already in the selected category.
- **Topic / Content / Course activities**: Depending on the mode, enter a topic, paste content, or pick course activities.

## After Submission

- Generation runs in the background (via Moodle cron). You can safely leave the page.
- Status messages display progress and completion.
- Once done, visit the target **Question Bank** category to review and edit the imported questions.

## Managing Presets

Site administrators with the **qbank/questiongen:manage** capability can add or edit presets:

1. Go to **Site administration > Plugins > Question bank > AI question generator > Presets**.
2. Click **Add preset** or **Edit** next to an existing one.
3. Define the primer (system prompt), instructions, and example format for AI generation.

## Notes & Tips

- Large or complex source content may consume many tokens – monitor usage costs.
- PDF and image extraction require an AI tool configured for image‑to‑text; otherwise those files are skipped.
- If generation fails or produces invalid XML, retry with adjusted prompts or smaller input.

---

*End of User Guide*

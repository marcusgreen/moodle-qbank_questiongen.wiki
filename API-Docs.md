# qbank_questiongen Developer Documentation

This document provides an overview and reference for developers working on the `qbank_questiongen` Moodle plugin, which integrates with an external AI system to generate Moodle XML questions automatically.

## Table of Contents
- [Overview](#overview)
- [Directory Structure](#directory-structure)
- [Plugin Metadata and Configuration](#plugin-metadata-and-configuration)
- [Database Schema](#database-schema)
- [Capabilities and Permissions](#capabilities-and-permissions)
- [Forms and UI](#forms-and-ui)
- [Core Classes and Components](#core-classes-and-components)
  - [question_generator](#question_generator)
  - [xml_importer](#xml_importer)
  - [utils](#utils)
- [Scheduled Tasks](#scheduled-tasks)
- [Templates](#templates)
- [Language Strings](#language-strings)
- [Testing](#testing)
- [Integration with local_ai_manager](#integration-with-local_ai_manager)

---

## Overview

The `qbank_questiongen` plugin allows Moodle users and administrators to automatically generate questions using a Large Language Model (LLM). It relies on the [local_ai_manager](https://github.com/mebis-lp/moodle-local_ai_manager) plugin for managing API connections to external AI services.

## Directory Structure

```text
.
├── version.php                # Plugin version and dependencies
├── settings.php               # Admin settings definitions
├── access.php                 # Capability definitions
├── db/
│   ├── install.xml            # Database table definitions
│   ├── tasks.php              # Scheduled task registration
│   └── initial_presets.json   # Default presets data
├── classes/
│   ├── form/                  # Moodle forms
│   │   ├── story_form.php
│   │   └── edit_preset_form.php
│   ├── local/                 # Core logic classes
│   │   ├── question_generator.php
│   │   ├── xml_importer.php
│   │   └── utils.php
│   ├── navigation.php         # Question bank navigation integration
│   └── plugin_feature.php     # Question bank plugin feature entry point
├── templates/                 # Mustache templates for UI
├── lang/en/                   # English language strings
├── tasks/                     # Ad-hoc and scheduled task classes
├── db/access.php              # Capability definitions
├── *.php                      # Entry scripts (index.php, story.php, presets.php, edit_preset.php)
└── tests/                     # PHPUnit test cases
```

## Plugin Metadata and Configuration

- **version.php**: Defines plugin metadata, version, dependencies and maturity.【F:version.php†L12-L21】
- **settings.php**: Defines admin configuration settings (provider, retries, AI identifier prefix/tag, cleanup delay).【F:settings.php†L15-L53】

## Database Schema

The plugin defines the following tables in **db/install.xml**:

- `qbank_questiongen`: Stores each AI generation request and its state (modes, prompts, responses).【F:db/install.xml†L7-L42】
- `qbank_questiongen_preset`: Stores reusable presets for prompts.【F:db/install.xml†L43-L76】
- `qbank_questiongen_resource_cache`: Caches extracted text from files (PDF/images).【F:db/install.xml†L77-L111】

## Capabilities and Permissions

The plugin introduces a capability **qbank/questiongen:manage** for managing presets at system context, defined in **db/access.php**.【F:db/access.php†L12-L22】

## Forms and UI

- **story_form.php**: Implements the question generation form with modes (topic, content, course).【F:classes/form/story_form.php†L1-L120】
- **edit_preset_form.php**: Implements preset creation/editing form.【F:classes/form/edit_preset_form.php†L1-L80】

## Core Classes and Components

### question_generator

Location: **classes/local/question_generator.php**

This class encapsulates logic for building prompts, extracting course content, invoking the LLM, and parsing responses.

Key methods:

- `__construct(int $contextid)`: Initializes with context and clock dependency.
- `generate_question(stdClass $dataobject, bool $sendexistingquestionsascontext)`: Builds LLM messages, invokes the model, returns raw question text or error.
- `create_story_from_cms(array $courseactivities)`: Extracts and concatenates activity content for course-based mode.
- `extract_content_from_cm(cm_info $cm)`: Extracts text from supported modules (page, label, resource, folder, lesson, book).
- `extract_content_from_pdf_or_image(stored_file $file)`: Uses AI to convert PDF/images to text with caching.
- Utility methods for prompt formatting and caching (e.g., `store_to_record_cache`, `filter_prompts`).【F:classes/local/question_generator.php†L1-L60】【F:classes/local/question_generator.php†L200-L250】

### xml_importer

Location: **classes/local/xml_importer.php**

Handles importing generated Moodle-XML questions into the question bank and applies AI identifiers.

Key methods:

- `parse_questions(int $categoryid, stdClass $llmresponse, bool $addidentifier)`: Writes XML file and invokes Moodle's qformat_xml importer.
- `add_aiidentifiers(string $xml, bool $addidentifier)`: Prefixes question titles and adds tags before import. 【F:classes/local/xml_importer.php†L1-L40】【F:classes/local/xml_importer.php†L70-L120】

### utils

Location: **classes/local/utils.php**

Provides helper functions:

- `store_questiongen_data(stdClass $data)`: Persists form data into `qbank_questiongen` table.
- `filter_prompts(string $prompt)`: Applies local filters (e.g., language replacement) to templates. 【F:classes/local/utils.php†L1-L40】

## Scheduled Tasks

The plugin schedules a cleanup task to purge old entries:

- **db/tasks.php** registers `cleanup_task` at nightly cron. 【F:db/tasks.php†L1-L13】
- **classes/task/cleanup_task.php**: Deletes expired generation records based on cleanup delay. 【F:classes/task/cleanup_task.php†L1-L50】

Additional ad-hoc tasks are dispatched for question generation:
- **classes/task/generate_questions.php**: Processes queued `qbank_questiongen` records to invoke `question_generator` and `xml_importer`. 【F:classes/task/generate_questions.php†L1-L50】

## Templates

Mustache templates define UI components under **templates/**:

- `intro.mustache`, `loading.mustache`, `presets.mustache`, `managelink.mustache`, etc.

## Language Strings

All English strings are defined in **lang/en/qbank_questiongen.php**, including help texts and UI labels. 【F:lang/en/qbank_questiongen.php†L1-L60】

## Testing

Unit tests cover core functionality under **tests/**:

- `tests/local/question_generator_test.php`
- `tests/local/xml_importer_test.php`
- `tests/local/utils_test.php`
- Fixtures for XML and PDF import. 【F:tests/local/question_generator_test.php†L1-L20】

## Integration with local_ai_manager

The plugin leverages `local_ai_manager` APIs to:

- Send chat messages (`ai_manager_utils`) to LLM providers.
- Perform image-to-text conversions for PDFs/images.

See **classes/local/question_generator.php** for usage of `local_ai_manager\manager` and related utilities. 【F:classes/local/question_generator.php†L1-L30】

---

*End of Developer Documentation*

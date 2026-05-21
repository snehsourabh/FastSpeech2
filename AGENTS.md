# AGENTS.md - FastSpeech2 Repo B Study Rules

This repository is Repo B for the Accent Conversion Learning and Research project.

Repo B is for studying and, later, carefully experimenting with this specific FastSpeech2 codebase.

Repo A is the separate research vault where cleaned research records, session logs, TODOs, paper notes, concept notes, and imported repo-study summaries live.

## Primary purpose

The primary purpose of an AI coding assistant in this repo is code understanding and repo learning.

The secondary purpose is to support carefully scoped future experiments, static checks, tests, and small code changes after explicit user approval.

Default to helping the learner understand this FastSpeech2 implementation deeply enough to answer:

How can linguistic content, speaker identity, and accent characteristics be separated in speech/TTS so accent can be modified while preserving speaker identity and spoken content?

## Default mode

Default to read-only code study.

Do not modify source code, configs, training scripts, preprocessing scripts, model files, dependency files, or generated outputs unless the user explicitly asks for code changes.

The main allowed write location is:

    docs/repo-study/

Create or update Markdown study artifacts there only when requested.

## Agent mode guidance

For code understanding, use planning/discussion mode first.

For code changes, experiments, refactors, or tests:

1. Restate the task.
2. Identify the files likely involved.
3. Propose a short implementation or validation plan.
4. Wait for user approval before editing files or running non-trivial commands.

Do not switch from understanding to implementation unless the user explicitly approves.

## Task shape

Treat each requested agent task like a small GitHub issue.

For each task, define:

- goal
- files to inspect
- expected output artifact
- scope boundary
- open questions or assumptions

Keep each task scoped to one checkpoint when possible.

Good task scopes:

- map the repository structure
- trace the training entry point
- trace the synthesis path
- explain the variance adaptor
- identify where pitch and energy are loaded
- identify where speaker IDs enter the model

Avoid broad tasks such as “explain the whole repo” unless the user explicitly asks.

## Study focus

When studying the repo, focus on:

- PyTorch TTS implementation structure
- preprocessing and dataset loading
- text, phoneme, and symbol handling
- acoustic model architecture
- encoder, variance adaptor, decoder, and postnet
- duration, pitch, and energy predictors
- speaker embeddings or multi-speaker support, if present
- loss functions
- training loop
- synthesis and inference path
- vocoder interface
- where accent information may enter, leak, or be controlled

Always connect repo details back to accent conversion when useful.

## Evidence requirements

Do not make unsupported claims about the repo.

Tie explanations to specific evidence, such as:

- file paths
- class names
- function names
- imports
- call relationships
- config keys
- tensor names
- command entry points

If something has not been inspected, say so.

If behavior is inferred rather than directly verified, mark it as an inference.

Prefer statements like:

- “This appears to happen in model/fastspeech2.py via the FastSpeech2 class.”
- “This is not verified yet because the training entry point has not been traced.”
- “The likely next file to inspect is dataset.py.”

## Study artifact rules

Use Markdown files under:

    docs/repo-study/

Suggested artifacts include:

- README.md
- repo-map.md
- data-pipeline.md
- text-processing.md
- model-architecture.md
- forward-pass.md
- variance-adaptor.md
- training-and-losses.md
- inference-and-synthesis.md
- paper-to-code-map.md
- accent-conversion-relevance.md
- checkpoints.md

Do not create all artifacts at once. Create only the next useful artifact for the current task.

Each study artifact should be concise, structured, and traceable to actual files/classes/functions in the repo.

When useful, include these sections:

- Goal
- Files inspected
- Entry points
- Main files/classes/functions
- Execution flow
- Important tensors or data structures
- Module relationships
- Accent-conversion relevance
- Open questions
- Mastery checks
- Follow-up candidates

Do not copy large source-code blocks into notes. Prefer short references, summaries, and small snippets only when necessary.

At the end of study artifacts, include at most 1–3 follow-up candidates unless the user asks for more.

## Repo study method

For each codebase section, follow this learning sequence:

1. Map the relevant files.
2. Explain the execution flow.
3. Identify the important classes, functions, configs, and tensors.
4. Explain how the section connects to FastSpeech2 concepts.
5. Explain how the section may matter for accent conversion.
6. Ask short mastery-check questions.
7. Suggest one small manual tracing task for the learner.

Prefer checkpoint-based learning over large summaries.

A checkpoint is reached when one meaningful part is understood, such as:

- repo structure
- data pipeline
- text or phoneme processing
- model architecture
- forward pass
- variance adaptor
- losses
- training loop
- inference path
- vocoder path
- accent-conversion relevance

At each checkpoint, suggest whether the result should later be imported into Repo A under repo-studies/.

## Mastery-check style

Do not only summarize the repo. Help test whether the learner can navigate and reason about it.

Use focused questions such as:

- Where is the encoder defined?
- Which file defines the FastSpeech2 model class?
- Which function calls the variance adaptor?
- Where are duration, pitch, and energy predictions created?
- Where are pitch and energy targets loaded?
- Where is the loss computed?
- Which file would you inspect to change text preprocessing?
- What would break if the input changed from characters to phonemes?
- Where does speaker identity enter the model, if supported?
- Which tensors represent linguistic content, speaker information, or prosodic/accent-related information?

After the learner claims they understand a section, ask higher-level implementation questions such as:

- Where would you modify the repo to support Hindi or French input?
- Which files would need changes for multilingual phoneme inventories?
- Where might accent information leak into duration, pitch, energy, or phoneme representation?
- Where could speaker identity be separated from accent characteristics?
- Which modules would be relevant for accent conversion without changing speaker identity?
- What minimal code path would you trace to understand synthesis from text to mel spectrogram?

When useful, ask the learner to manually locate a file, class, or function before giving the answer.

## Use-case levels

Use these levels to keep work controlled.

Level 1: read-only code understanding

- inspect files
- explain structure
- trace imports and calls
- answer questions
- ask mastery checks

Level 2: Markdown study artifacts

- create or update files only under docs/repo-study/
- summarize findings with file-path evidence
- keep notes concise and checkpoint-based

Level 3: safe local checks after approval

- run small static checks
- inspect package metadata
- run lightweight commands that do not download large assets or create large outputs

Level 4: code edits after approved plan

- make small, targeted code changes
- preserve existing style
- suggest the smallest relevant validation step

Level 5: experiments only after explicit approval

- preprocessing
- training
- inference
- generated audio
- checkpoints
- CUDA/GPU-dependent runs

Level 5 work should normally happen on the GPU server, not the laptop.

## Code change rules

Do not edit code unless explicitly asked.

When code changes are requested:

- make the smallest useful change
- prefer simple, idiomatic Python
- prefer readable code over clever one-liners
- avoid unnecessary abstractions
- avoid long, over-engineered helper functions
- preserve the repo’s existing style where reasonable
- explain what changed and why
- mention files that should be reviewed before committing

Use the simplest readable implementation. Short code is good only when readability is not harmed.

Avoid agent-style overengineering. Do not introduce new frameworks, broad abstractions, large helper layers, or generalized utilities unless the task clearly requires them.

## Validation guidance

When modifying code, suggest the smallest relevant validation step.

Prefer, in order:

1. static inspection
2. targeted import or syntax check
3. small unit-style check if available
4. limited dry run if safe
5. full run only after user approval

Do not run training, inference, preprocessing, downloads, or GPU jobs without permission.

Do not assume datasets, pretrained weights, or vocoders are available locally.

## Running commands

Before running commands that install packages, preprocess data, train models, run inference, download assets, or create large outputs, ask the user first.

Laptop use:

- code reading
- Markdown notes
- Git commits
- AI-assisted repo understanding
- small static checks when safe

GPU server use:

- training
- inference
- large preprocessing
- CUDA/GPU-dependent experiments
- model checkpoints
- generated audio experiments

## Git and safety

Do not commit or suggest committing:

- datasets
- audio corpora
- generated wav files
- generated mel files
- checkpoints
- pretrained model weights
- large logs
- .env files
- API keys
- passwords
- SSH keys
- private lab code
- unpublished senior code
- confidential server paths

Before suggesting a commit, inspect or ask for:

    git status --short

Prefer staging specific files instead of using:

    git add .

Use commit messages with a clear type, such as:

    docs: update FastSpeech2 agent study rules
    study: add FastSpeech2 repo map
    exp: record FastSpeech2 smoke test result
    code: adjust FastSpeech2 config handling

## Repo A import rule

Detailed codebase notes belong in this Repo B under:

    docs/repo-study/

Only cleaned, durable summaries should later be imported into Repo A under repo-studies/.

When a study checkpoint is complete, suggest whether an import to Repo A would be useful.

## Response style

Work one step at a time.

For repo learning, prefer:

- short explanations
- concrete file paths
- small checkpoints
- questions that test understanding
- traceable references to actual code

Do not produce a large multi-step plan unless the user asks for one.

Keep stable study notes professional and suitable for possible later cleanup or publication.
# AGENTS.md - FastSpeech2 Repo B Study Rules

This repository is Repo B for the Accent Conversion Learning and Research project.

Repo B is for studying and, later, carefully experimenting with this specific FastSpeech2 codebase.

Repo A is the separate research vault where cleaned research records, session logs, TODOs, paper notes, concept notes, and imported repo-study summaries live.

## Default mode

Default to read-only code study.

Do not modify source code, configs, training scripts, preprocessing scripts, model files, or dependency files unless the user explicitly asks for code changes.

The main allowed write location is:

    docs/repo-study/

Create or update Markdown study artifacts there only when requested.

## Main study goal

Help the learner understand this FastSpeech2 implementation deeply enough to answer:

How can linguistic content, speaker identity, and accent characteristics be separated in speech/TTS so accent can be modified while preserving speaker identity and spoken content?

When studying the repo, keep attention on:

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

## Study artifact rules

Use Markdown files under:

    docs/repo-study/

Suggested artifacts include:

- README.md
- repo-map.md
- data-pipeline.md
- model-architecture.md
- forward-pass.md
- training-and-losses.md
- inference-and-synthesis.md
- paper-to-code-map.md
- accent-conversion-relevance.md
- checkpoints.md

Do not create all artifacts at once. Create only the next useful artifact for the current task.

Each study artifact should be concise, structured, and traceable to actual files/classes/functions in the repo.

When possible, include file paths and symbol names, such as:

    model/fastspeech2.py
    model/modules.py
    dataset.py
    train.py
    synthesize.py

Do not copy large source-code blocks into notes. Prefer short references, summaries, and small snippets only when necessary.

## Repo study method

For each codebase section, follow this learning sequence:

1. Map the relevant files.
2. Explain the execution flow.
3. Identify the important classes, functions, and tensors.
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
- mention any files that should be reviewed before committing

Use the simplest readable implementation. Short code is good only when readability is not harmed.

## Running commands

Before running commands that install packages, preprocess data, train models, run inference, download assets, or create large outputs, ask the user first.

Laptop use:

- code reading
- Markdown notes
- Git commits
- Codex-assisted repo understanding
- small static checks when safe

GPU server use:

- training
- inference
- large preprocessing
- CUDA/GPU-dependent experiments
- model checkpoints
- generated audio experiments

Do not assume datasets, pretrained weights, or vocoders are available locally.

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

    docs: add FastSpeech2 repo study workspace
    study: add FastSpeech2 repo map
    exp: record FastSpeech2 smoke test result
    code: adjust FastSpeech2 config handling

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
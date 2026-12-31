# Digest — turn what you read into something you can try

## The problem

I built Digest for myself because I couldn’t keep up with the AI content I subscribe to on Substack and by email. Unread issues kept piling up. Even when I came across something useful, I rarely had the time to go through it and apply it to my context.

## How Digest solves it

Digest turns newsletters, articles, and videos into a short briefing so I can keep up and see which ideas are relevant to my work. It can also understand videos without transcript using speech, screenshots, or both.

Digest connects the most relevant ideas to a task I’m already working on. It suggests up to two experiments I can run in under 30 minutes, each with a clear way to tell whether it helped. I use what I learn to improve how I work or make a specific change to a project.

Digest is designed to get better with use. Feedback shows which experiments helped in practice and which suggestions need work.

I've used Digest as a personal tool since March 2026. I'm preparing a separate MIT-licensed release.

## How it works

**Recommended setup.** Keep a short `GOALS.md` file or similar note that describes your role, your goals, what you’re working on, and what you want to improve. This context helps Digest pick ideas that fit your work and suggest experiments you can actually use. If you start without a note, Digest asks about your work and what you want to achieve before suggesting experiments.

1. **Digest reads the sources.** It opens pasted or queued article links and fetches available English captions for YouTube videos. For a local video without captions, it extracts timestamped screenshots and transcribes speech when the local speech tool is available. If Gmail is configured, it reads messages from senders the user has approved.
2. **Digest confirms the task and the outcome.** It uses context from the conversation or an optional goals note. If either detail is missing, it asks for it before finishing the briefing. The user can skip the questions and get a briefing on its own.
3. **Digest connects ideas to the work.** It looks for relevant links between today’s sources and earlier notes. It suggests an experiment only when there’s a specific action the user can take with tools they have access to. Each suggestion includes its source, steps, estimated time, and a way to tell whether it helped.
4. **Digest saves the briefing before updating progress.** It saves a dated briefing even when there are no experiments. It removes only the links it successfully read and recorded. It keeps links it could only read in part or could not read at all so it can try them again. It marks emails as processed only after it has fetched the full batch and saved the briefing.
5. **Digest gets better with use (optional).** `/digest review` asks a few short questions about past experiments. That feedback helps improve future versions of Digest so its suggestions are more relevant to the work you actually do.

## Design decisions

**Ask what success means.** An early test user said “recurring report,” and Digest inferred that speed was the goal. The same task could also be about accuracy or finding better insights. The revised interview asks about the task and the desired outcome separately when both are missing. That answer determines what the experiment measures.

**Limit Gmail to approved senders.** Gmail is optional. When it is configured, Digest uses a list of senders chosen by the user. It searches with a one-day overlap and checks message IDs it has already seen. A newsletter email may contain only a preview, which the briefing labels.

**Use what the video actually shows.** A demo can show a setting that the speaker never names. Digest can check screenshots from an authorized local copy and include the timestamp in the briefing. It labels which details came from captions, speech-to-text, or screenshots.

**Keep sources available for retry.** Digest reports when it has only part of an article or when a video’s essential details are missing. If a link has no usable captions or accessible video file, Digest can ask for a file or screenshots. It keeps queued links it could only read in part or could not read at all. A second run on the same day appends to the dated digest.

## Evaluation and feedback

Digest is designed to get better with use. Feedback shows which experiments helped in practice and which suggestions need work.

Digest guides you through the review one prompt at a time. Run `/digest review` and it shows up to three recent experiments. It flags any missing source or success check for you. Pick one experiment and Digest asks whether it fit your goal and whether you tried it. You can add a short note or skip any question.

If you opt in to occasional prompts, Digest can ask one quick question after a briefing about an earlier experiment. You can reply “Tried it,” “Skipped it,” or “Haven’t tried it yet.” Feedback stays alongside your saved briefings.

When updating the skill, the person making the change reviews their own saved runs or examples users choose to share. They note where each run first went wrong. Recurring problems become pass/fail tests that can be run before and after a change. For example, if a user names a reporting task without saying what they want to improve, Digest passes the test if it asks about the desired outcome before suggesting an experiment.

## Architecture

```mermaid
flowchart TD
    S["Start with one or more sources"] --> M["Email from approved senders"]
    S --> A["Article link"]
    S --> Y["YouTube link with captions"]
    S --> V["Local video"]
    M --> B["Read available sources"]
    A --> B
    Y --> B
    V --> W["Timestamped screenshots and optional speech-to-text"]
    W --> B
    C["Conversation and optional goals note"] --> D["Confirm task and desired outcome"]
    B --> E["Write briefing"]
    D --> E
    E --> F["Add up to two experiments when useful"]
    F --> G["Save dated digest"]
    G --> H["Update progress for recorded sources"]
    G --> I["Use past digests for context in future runs"]
```

The skill uses one Markdown workflow and a local settings file. One Python script cleans downloaded captions. Another samples a local video for screenshots and can use on-device speech recognition. Notes, source lists, raw video evidence, and saved briefings belong in the user's private working folder.

## Try it

The public release is in preparation. It includes a Claude Code quickstart, example settings, an optional Gmail sender list, and a sample run. Start with a public article, a YouTube video with captions, or a local video. Then answer the context questions or ask for a briefing alone.

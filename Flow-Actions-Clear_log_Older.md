# Clear log data older then (Days)

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

Remove older log data by age.

## Arguments and output

**Number** is days and must be a finite number of at least 1; invalid or smaller values fail without clearing. The action has no output tokens. With file storage, cleanup removes whole daily files, not a rolling 24-hour window; it keeps today plus the requested preceding calendar days. A removal may add a confirmation entry. Temporary backlog cleanup instead compares individual timestamps.

## Example

> **Warning:** deletion cannot be undone. Export anything you need first.

Create a test Flow with this action and Number `7`. Run it once, then inspect [App settings](App-Settings): daily files older than the retained period are gone. Use [automatic retention](App-Settings#retention-and-timeline) for recurring cleanup.

![Illustration comparing clearing the whole log with keeping today's file and seven earlier days](images/log-cleanup.svg)

*Illustration: file-backed cleanup uses a calendar-day cutoff.*

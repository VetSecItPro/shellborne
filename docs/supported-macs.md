---
layout: default
title: Supported Macs
description: Which Macs and which macOS versions Shellborne runs on, and how that changes.
---

# Supported Macs

Shellborne runs on Macs with Apple silicon, on macOS 27 and later.

## What that means

- Every build is arm64 only: each binary inside a release carries one arm64 slice and nothing else.
- Every build targets macOS 27, so a Mac on an earlier macOS cannot open it.
- No code path is kept for any other processor.

## When this changes

The lowest supported macOS changes on evidence, not on a date. When a release raises it, you are told before that
release ships: the release notes of the release before it, and this page, name the new lowest version. The release
before it keeps running unchanged on the Macs where it is installed.

The term lint (tools/gates/term-lint) reads this page and turns away any calendar date or span of time in it
(Plan-Step P0.12.5, P0.12.9).

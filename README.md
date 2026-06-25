# Intelligent Model Router Agent

An AI routing prompt that classifies each request and chooses the best-fit GitHub Copilot Pro model category before responding.

## Overview

This repository provides a ready-to-use prompt for an intelligent model-routing agent that:

- evaluates complexity, scope, reasoning depth, code intensity, and urgency
- prefers the simplest model that can solve the task well
- escalates only when deeper reasoning or more autonomy is genuinely needed
- keeps model selection mostly invisible unless explanation is useful

## Files

- `agent-prompt.md` - Main routing prompt
- `model-catalog.md` - Quick reference for model categories and escalation
- `examples/routing-examples.md` - Sample routing decisions

## Usage

Use `agent-prompt.md` as the core system prompt.

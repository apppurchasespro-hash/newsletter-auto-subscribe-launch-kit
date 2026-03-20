# Extension Brief: Newsletter Auto-Subscribe

## Overview
- **Name**: Newsletter Auto-Subscribe
- **Version**: 1.0.0
- **Core Purpose**: Automate the process of subscribing to multiple newsletters from a CSV list, featuring email aliasing (Gmail `+` syntax) and semi-automated form filling to handle CAPTCHAs and bot protection.

## Full Feature List
- **Bulk Subscription Automation**: Processes newsletter URLs from a CSV file.
- **Smart Email Aliasing**: Automatically generates Gmail aliases (e.g., `user+tag@gmail.com`) for better inbox organization and filtering.
- **Intelligent Form Detection**: Heuristics-based detection of email fields on subscription pages.
- **Semi-Automated Workflow**: Automatically fills email fields and highlights submit buttons, while allowing users to manually handle CAPTCHAs.
- **CSV Support**: Parses standard newsletter data (Title, Description, Category, URL, etc.).
- **Progress Tracking**: Real-time status updates and logging for bulk operations.
- **Gmail Integration**: Optional OAuth linking for seamless email management.
- **Customizable Settings**: Control delays, auto-close behavior, and privacy options.
- **Subscription History**: Local logging of all subscription attempts.

## Permissions & Access
- **storage**: Save user settings, email preferences, and subscription history.
- **tabs**: Open and manage newsletter subscription pages.
- **scripting**: Inject logic to detect and fill email forms on external websites.
- **alarms**: Manage timed operations or background tasks.
- **optional_host_permissions (http/https)**: Access any website provided in the CSV to perform subscriptions.
- **identity (inferred from README)**: Used for Gmail OAuth integration.

## Target Audience
- **Knowledge Workers & Researchers**: Who need to stay updated on multiple niche topics.
- **Marketing Professionals**: Monitoring competitors or industry trends.
- **Content Creators**: Curating information from various sources.
- **"Newsletter Junkies"**: Users who subscribe to dozens of newsletters and want to keep their main inbox clean using aliases.

## Supported Languages
- **Interface**: English (Primary).
- **Target Newsletters**: Supports newsletters in any language (CSV filtering mentioned En, Fr, De).

## Monetization Model
- **Current Status**: Free / Open Source (MIT License).
- **Potential**: Freemium (Basic bulk sub for free, advanced ML form detection or auto-confirmation for premium).

## Technical Details
- **Third-Party Services**: Google/Gmail API (via OAuth).
- **Privacy/Data Concerns**: Handles user email addresses; README states all data is stored locally and no tracking is used.

## Strengths & Weaknesses
- **Strengths**: Solves the "cluttered inbox" problem with built-in aliasing; handles the tedious part of bulk subscribing while remaining compliant with bot protections.
- **Weaknesses**: Requires manual click for each sub (due to CAPTCHAs); limited to standard form structures.

## Value Proposition
"The ultimate tool for power-readers to bulk-subscribe to newsletters while keeping their inbox organized with instant Gmail aliasing."

<p align="center">
  <img src="public/og-image.png" alt="Protocol Buddy" width="400">
</p>

# Protocol Buddy

> **Note**: This is a public documentation repository. The source code is maintained in a private repository.

**Live App**: https://protocolbuddy.online/

A Next.js web application with health protocols for supplements, diets and exercise, based on published research, with dosage calculators and session timers. It includes an AI Q&A assistant and a paywall system with Stripe integration.

## Features

- **Protocol System**: Extensive library of evidence-based health protocols covering vitamins, minerals, antiparasitics, metabolic support, detoxification, and more
- **Protocol Stacks**: Curated multi-protocol combinations (e.g. Sleep, Longevity, Cognitive) that pair complementary protocols toward a shared goal
- **Dosage Calculators**:
  - Weight-based calculations (kg/lb)
  - Liquid dose converter (mg/ml calculations)
  - Powder solution calculator (dissolving powders in liquid)
  - Static dosing options
- **Session Timers**: Guided timers for protocols you do rather than take (breathing, meditation, walking, interval training and more), with weekly progress
- **Supplement Tools**: Cost comparison and capsule supply planner, plus a Key Facts summary on every protocol
- **AskBuddy**: AI Q&A widget that answers health questions and links to relevant protocols
- **Guides**: Long-form guides covering dosage calculation, safety/research, and protocol explainers
- **Protocol Search**: Whole-word keyword search across protocol names, descriptions, instructions, and cautions
- **Calendar Integration**: Set reminders and add protocols to your calendar
- **Print to PDF**: Export protocols and dosage information as PDF documents
- **Saved Protocols**: Bookmark and manage your favorite protocols
- **Payment Integration**: Metered paywall (a few free views, then monthly, annual or lifetime access) with Stripe checkout and a self-serve billing portal
- **Email**: Consent-based sign-up list with one-click unsubscribe, a digest of new content, and an access-link recovery email
- **About & AI Discoverability**: An About page and `llms.txt`; AI answer and search crawlers are welcome, AI training crawlers are blocked
- **User Tracking**: Vercel KV storage for access state management
- **Dark Mode**: Theme support with next-themes

## Tech Stack

### Frontend

- **Next.js 15** with App Router and Turbopack
- **React 18** with TypeScript
- **Radix UI** components for accessible UI
- **Tailwind CSS** for styling
- **next-themes** for dark mode support

### Backend & Services

- **Upstash Redis** for user data storage, free-tier counters and rate limiting
- **Stripe** for payment processing and subscription management
- **Vercel AI SDK** powering AskBuddy with OpenAI gpt-4o-mini
- **Brevo** for transactional and list email
- **React Hook Form + Zod** for form validation

## Core Architecture

### Protocol System

- **Protocol Definition**: Each protocol is a TypeScript object with standardized schema
- **Protocol Interface**: Dosage calculations, categories, and safety information
- **Categories**: Vitamins, minerals, antiparasitics, metabolic support, detoxification, circulation, cognitive, immune support, pain relief, respiratory, antibacterial, antiviral, anti-inflammatory

### Dosage Calculators

- **Weight-based Calculator**: Supports both kg and lb with min/max dosing per kg; switching units never changes a dose
- **Liquid Dose Converter**: For liquid supplements with mg/ml calculations
- **Powder Solution Calculator**: Calculate concentrations when dissolving powders in liquids
- **Static Dosing**: For non-weight-based protocols
- **Form Validation**: Zod schemas with comprehensive error handling
- **Visual Aids**: Concentration flow visualization for better understanding

### Protocol Stacks

- **Curated Combinations**: Multi-protocol stacks (Sleep, Longevity, Cognitive, and more) pairing protocols that work synergistically toward a shared goal
- **Rationale**: Each stack explains the mechanism behind why its component protocols are combined

### AskBuddy (AI Q&A)

- **AI-Powered Answers**: Answers health questions and links to relevant protocols
- **Relevance Guardrails**: Constrained to known protocols to prevent hallucinated recommendations
- **Safety Replies**: Overdose and fatal-dose questions get a fixed redirect to a healthcare professional, never AI advice
- **Cost Limits**: Per-IP request caps and a free-question allowance

### Guides

- **Long-form Content**: Guides covering dosage calculation, safety/research, and protocol explainers
- **Reciprocal Linking**: Guides link back to their related protocol pages

### Protocol Search

- **Whole-word Matching**: Search across protocol names, keywords, descriptions, instructions, and cautions without false-positive substring matches

### Payment & Access Control

- **Stripe Integration**: Checkout sessions for premium access, with automatic access revocation on subscription cancellation or refund
- **User Tracking**: Upstash Redis storage for user access state and saved protocols
- **Paywall Component**: A metered paywall that keeps content readable to search engines and AI assistants while the calculators are the premium feature
- **Identity**: Email-based access is verified with a signed proof, never by the email alone

### State Management

- **Zustand**: Lightweight state management for global app state
- **React Hook Form**: Form state and validation
- **next-themes**: Theme persistence and dark mode

## Notes

All rights reserved.

**Disclaimer**: This app provides educational information only and is not a substitute for professional medical advice. Always consult a healthcare provider before starting any supplement or treatment protocol.

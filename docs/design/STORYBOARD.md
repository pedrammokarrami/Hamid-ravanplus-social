# MINDVERSE 2.0 — Complete Experience Storyboard

## Scene 00: Threshold Arrival (`ArrivalPortal.tsx`)
1. **Beat 1 (Identity)**: Deep obsidian field (`#030407`) + faint holographic horizon shader + centered spaced `MINDVERSE` lockup (`Plus Jakarta Sans`) and dual orbital rings.
2. **Beat 2 (Breath & Entry)**: Single unhurried inhale-exhale progress arc fills smoothly (`Enter MINDVERSE` or auto-bypass via `?autostart=1`), morphing outward via scale + opacity expansion into Scene 01.

## Scene 01: Universe Home (`UniverseHomeView.tsx`)
Follows a strict **5-Step Progressive Disclosure Storyboard** (replacing the old multi-card KPI dashboard):
1. **Step 1 — Identity Anchor**: Translucent cosmic canvas with subtle holographic horizon glow and clean typographic orientation.
2. **Step 2 — Entering the Universe**: Gentle ambient particles and an interactive featured Meditation Portal teaser (`Nordic Aurora` / live breath preview).
3. **Step 3 — Personalized Calm Greeting**: Context-aware greeting for the active persona (`Alex Mercer`, `Sara K.`, etc.) + single subtle mood check-in / Sanctuary launch action without stat-box clutter.
4. **Step 4 — Meaningful Social Resonance**: Featured calm reflections from trusted voices and mutual friends—editorial full-bleed / spacious reading cards, no SaaS stat widgets.
5. **Step 5 — Curated Discovery**: Progressive disclosure drawers/triggers into **Psychology Academy (18 Domains)**, **AI Educational Companion**, **Verified Experts**, **Community Events**, and **Private Wellness Vault** via clean spatial cards and sheets—never dumped simultaneously above the fold.

## Scene 02: Connect (`ConnectView.tsx`)
Contextual floating segmented control transitions smoothly between 3 uncluttered views:
- **A. People**: Minimal spatial discovery cards (avatar, name, short bio, shared interests/clubs, mutual indicator when permitted, single `Add Friend` / `Connected` action). Adult-to-minor safety filters apply automatically.
- **B. Conversations**: Clean iMessage/Telegram-inspired Inbox list leading directly into **Scene 03 Full-Screen Chat** with shared-element visual continuity.
- **C. Requests**: Dedicated, quiet queue for Friend Requests, Message Requests, and Club Invitations.

## Scene 03: Full-Screen Chat (`ChatExperience.tsx`)
1. Selecting any conversation smoothly expands from the inbox list into a focused, full-viewport spatial conversation canvas (`>= 85%` screen height dedicated to dialogue).
2. Minimal header (Avatar, Name, E2EE / Safety subtitle, Audio/Video Call triggers, Search/Pinned drawer trigger).
3. Clean message bubbles with read receipts (`Sent` / `Read`), live peer typing indicator animation, voice playback wave, reply quotes, pinned strip, and **contextual action popover** (React, Reply, Forward, Edit, Delete, Pin) shown only on selection/hover/long-press—never 8 permanent buttons per bubble.
4. Single uncluttered composer bar: Attachment menu button + Auto-growing text input + Voice recording toggle / Send action.

## Scene 04: Clubs — 3-Level Morphing Community (`ClubsView.tsx`)
1. **Level 1 — Club Discovery**: Visual category filter (`All`, `Psychology`, `Mindfulness`, `Parenting`, `Sleep`, `Personal Growth`, `Emotional Intelligence`, `Family`, `Child Development`, `Meditation`) + editorial full-cover glass cards.
2. **Club Entry Choreography**: Clicking a club expands its cover image and title smoothly via Framer Motion `layoutId` shared-element transition + GSAP staggered surface emergence into Level 2.
3. **Level 2 — Club Home**: Atmospheric cover banner transforms into the backdrop gradient, displaying Club Identity, Member count, Join/Leave control, Featured post, Upcoming Event highlight, and `Enter Space` CTA.
4. **Level 3 — Club Space**: Contextual segmented switch between **Feed** (community discussions & reflections), **Rooms** (text channels, live audio room, video meeting stage), and **Events** (RSVP workshops & gatherings), keeping roles/moderation cleanly inside a contextual drawer rather than permanently crowding the screen.

## Scene 05: Immersive Full-Screen 3D Meditate (`MeditateView.tsx` + `MeditationCanvas.tsx`)
1. Full-viewport WebGL 3D world selector (`Nordic Aurora`, `Twilight Forest`, `Cosmic Horizon`, `Midnight Ocean`, `Alpine Ridge`, `Zen Courtyard`, `Glass Pavilion Rain`, `Amber Shore`).
2. Active meditation minimizes HUD to **three essential floating glass controls**: **Pause / Resume**, **Sound**, and **Exit**—plus a discreet **Session Drawer** trigger when the user wants to adjust breathing cadence (`Coherent 5.5s`, `Box 4-4-4-4`, `Calm 4-7-8`), soundscape mixer, or view the accessible transcript.

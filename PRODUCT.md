# Product

<!-- impeccable:product-schema 1 -->

Source: written 2026-12-14 from Dan's confirmed decisions in the project memory (months of thread history), not from a fresh interview. Lines marked (inferred) are not confirmed.

## Platform

web

## Users

- Hungarian hobby keepers of isopods (ászkák) and other arthropods: mostly beginners to mid-level hobbyists who want facts first, with beginner-friendly warmth.
- They shop mostly on phones (Chromium first, then iPhone Safari); the PC layout follows.

## Product Purpose

Ízeltláb (izeltlab.hu) is Dan's small isopod breeding shop in Budapest: a WooCommerce shop (Storefront child theme "Ízeltláb", Codex species-card plugin, Bolt back-office plugin). It sells live isopods now and other arthropods (springtails, roaches, spiders) plus supplies (Kiegészítők). Success = more sales and trust: buyers understand each species and keep them alive.

## Positioning

A breeder's own shop where every species is shown as a collectible "Codex" card (a Pokédex-like handheld device card with number, difficulty pill, power bars), with care knowledge coming straight from the breeder.

## Operating Context

- Dan runs the shop alone, is a beginner in WordPress, and wants set-and-forget tools; content must be easy for him to fill (text + photos) in wp-admin.
- Hosting: Rackhost shared cPanel (1 GB), WP Super Cache; first load must look final with zero layout jumps.

## Capabilities and Constraints

- Customer-facing text is Hungarian (translation file); code and admin labels English.
- Care facts come only from Dan's Isopod Book (Chapter 1 only so far: general biology, pill bug vs sow bug, sea-to-land gradient, family table). Never invent care values.
- Prices without VAT (alanyi adómentes EV).
- Every Codex card change also applies to the PC card.

## Brand Commitments

- Name "Ízeltláb", logo "ízeltláb" in mono bold with a white/yellow dashed underline.
- Voice: playful, slightly archaic Hungarian, no loan words (bolt, tudnivaló, ráadás); isopods spoken of as little persons ("akik", "kedvelik"). One or two playful touches per text, natural Hungarian word order, serious factual blocks for care.
- Pokédex reference stays subtle; Dan prefers minimal decoration and small effects.

## Evidence on Hand

- Real species photos and Codex data in the live shop (izeltlab.hu).
- Isopod Book Chapter 1: https://claude.ai/artifact/BG37ergECYpC3LZnkHiNWw
- No testimonials, reviews or care-sheet figures exist yet: do not fabricate them.

## Product Principles

1. Facts first, warmth second: credible numbers and cause-and-effect, sourced from the book.
2. Phone first, and the first screen must already look final.
3. Dan must be able to fill and change content himself without code.
4. Extras never change the established look unless Dan approves.

## Accessibility & Inclusion

(inferred) WCAG AA contrast for body text; reduced-motion respected (the theme already does this).

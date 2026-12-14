# FUTURE_PE_01 — AI Website Copy Generator for Local Businesses

**Intern:** Rashmi Ranjan Pati  
**CIN ID:** `FIT/DEC26/PE4268`  
**Track:** Prompt Engineering (`PE`) — Future Interns  

## Project Overview
This repository contains a structured **Prompt Engineering system** that generates conversion-focused, website-ready copy (**Homepage + Services + Strong CTAs**) for diverse local businesses. Each output is tailored to the business type, target audience, and brand voice.

## Repository Structure
- `prompts/system_prompt.md` — Reusable master prompt template with structured variables and output constraints.
- `prompts/prompt_chain.md` — Multi-step prompt workflow (Brand Discovery → Value Proposition & Services → CTA Optimization).
- `outputs/01_salon_copy.md` — Complete website copy for a local salon (*Glow & Grace Salon*).
- `outputs/02_cafe_copy.md` — Complete website copy for a neighborhood cafe (*Roast & Ritual Cafe*).
- `outputs/03_clinic_copy.md` — Complete website copy for a dental & wellness clinic (*CareFirst Dental Clinic*).
- `outputs/04_agency_copy.md` — Complete website copy for a digital marketing agency (*PulseCraft Digital*).

## Prompt Engineering Techniques Used
1. **Role & Persona Framing:** Assigns the model the role of a Senior Conversion Copywriter specializing in local SMBs.
2. **Parameterized Templates:** Uses explicit input variables (`{business_type}`, `{city}`, `{tone}`, `{usp}`, `{cta_goal}`).
3. **Structured Output Schema:** Enforces clear sections (Hero Headline, Subheadline, Value Proposition, Service Cards, Trust Signals, Primary & Secondary CTAs).
4. **Tone Adaptation:** Adjusts vocabulary, sentence rhythm, and emotional triggers per industry (warm/luxurious for salon, cozy for cafe, reassuring for clinic, sharp/ROI-focused for agency).

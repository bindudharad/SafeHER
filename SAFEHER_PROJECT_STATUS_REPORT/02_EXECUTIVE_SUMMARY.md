# 02 — Executive Summary

## What SafeHER Is (Plain English)
SafeHER is a digital safety and evidence-preservation platform designed for people experiencing online harassment, impersonation, blackmail, non-consensual image threats, or deepfake abuse. It helps a user safely **document** what happened, **protect** their evidence with strong encryption, **analyse** suspicious images or abusive messages, and **respond** by organizing a structured case and complaint report.

## Who It Is For
- Survivors of digital abuse, cyberstalking, sextortion, and image-based harassment.
- Support advocates and investigators who need verifiable, tamper-evident evidence records.

## Key Capabilities & Technologies
- **Encrypted Evidence Vault**: Files are locked using AES-256-GCM encryption before being saved to disk (`backend/security/`), with SHA-256 digital fingerprints and chain-of-custody logs.
- **Authenticity & Face Checks**: Official `c2pa-python` (v0.39.0) checks Content Credentials signatures; `RetinaFace` locates faces; `filetype`, `ExifRead`, and `ImageHash` verify true file formats, EXIF/GPS tags, and perceptual similarity.
- **AI & Multilingual NLP**: Effort-AIGI (CLIP ViT-L/14) checks for AI-generated images, DeepfakeBench Xception checks facial crops, ViT screens NSFW content, and MuRIL / XLM-R / Toxic-BERT + contextual rules analyze English, Hindi, Hinglish, Kannada, and Romanized Kannada threats.
- **Frontend**: React 19, TypeScript, Tailwind CSS, Vite 8 (with code-splitting), i18n (`en`, `hi`, `kn`), Quick Exit, and Emergency Drawer.

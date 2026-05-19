A GenAI + NLP web application that generates realistic fake news articles and detects misinformation using the Anthropic Claude API with rule-based linguistic analysis.
Built as a GenAI internship project demonstrating applied NLP, prompt engineering, and LLM integration.

Module 1 — Fake News Generator

Generates realistic fake articles on any topic
6 misinformation types: Conspiracy, Fabrication, Exaggeration, Misattribution, Misleading Context, Satire
Adjustable article length (short / medium / long)
Lists every injected falsehood and technique used — for research transparency

Module 2 — Fake News Detector

Classifies any article as: FAKE / LIKELY FAKE / UNCERTAIN / LIKELY REAL / REAL
Confidence score (0–100%) with visual bar
Risk level: LOW / MEDIUM / HIGH / CRITICAL
Chain-of-thought reasoning from the LLM
Fact-check suggestions for further verification

Tech Stack
LayerTechnologyFrontendHTML, CSS, Vanilla JavaScriptAI / LLMAnthropic Claude API (claude-sonnet-4-20250514)NLP 
signalsRule-based regex (runs client-side)HostingGitHub Pages

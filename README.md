# Social Monitoring System

> Intelligent monitoring for concealed tobacco-related content on social platforms — NLP + image recognition + network mapping.

## Background

Illicit tobacco sales have moved to social media with layered concealment: coded language (暗语), disguised packaging, cross-platform funneling. This system detects, analyzes, and maps such content for regulatory use.

## Features

- 🧠 **Dynamic slang library** — auto-updating coded-word database (口粮, 爆珠, 茶叶, 充电宝, and new variants)
- 📝 **Text analysis** — BERT+BiLSTM classifier for concealed tobacco content, funnel-comment detection
- 🖼️ **Image/video recognition** — cigarette packaging detection (YOLOv5), smoking action recognition, e-cigarette detection (YOLOv7)
- 🔀 **Multimodal fusion** — cross-attention alignment of text/image/video features
- ⚠️ **Risk scoring** — automated risk assessment → manual review queue
- 🕸️ **Network mapping** — cross-platform funneling graph, community detection

## Compliance

- PIPL-compliant data collection
- Differential privacy for user data
- Minimum-necessary data principle

## Status

🟡 Idea — See [PRD.md](./PRD.md) for full specification.

## License

MIT
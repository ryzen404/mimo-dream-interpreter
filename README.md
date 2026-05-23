# AI Dream Interpreter — MiMo V2.5 Multi-Agent System

A multi-agent AI system that analyzes dreams using psychology, symbolism, emotion detection, and pattern recognition — powered by **MiMo V2.5**.

## Architecture

The system uses a **4-agent pipeline**, each specialized in a different aspect of dream analysis:

| Agent | Role | Model |
|-------|------|-------|
| 🧠 Psychology Agent | Freudian & Jungian interpretation | MiMo V2.5 |
| 🔮 Symbolism Agent | Cross-cultural symbol analysis | MiMo V2.5 |
| 💭 Emotion Agent | Sentiment & mood mapping | MiMo V2.5 |
| 📊 Pattern Agent | Recurring theme detection | MiMo V2.5 |

## How It Works

1. User describes a dream (natural language)
2. Input is routed to all 4 agents in parallel
3. Each agent analyzes from its specialized perspective
4. A **Synthesis Agent** combines all outputs into a unified interpretation
5. Mood tags and a dream-inspired color palette are generated

## Tech Stack

- **Frontend**: HTML5, CSS3 (custom properties, grid, animations), Vanilla JS
- **AI Model**: MiMo V2.5 (Xiaomi MiMo — multimodal, multi-agent)
- **Architecture**: Parallel multi-agent pipeline with synthesis layer

## Pain Points Solved

- **Single-perspective analysis** → Multi-agent approach covers psychology, culture, emotion, and patterns
- **Generic interpretations** → Context-aware analysis using mood input and life context
- **No visual feedback** → Dream-inspired color palette and mood tags for emotional grounding

## Why MiMo V2.5?

MiMo V2.5 excels at structured reasoning and multi-step analysis, making it ideal for coordinating multiple specialized agents. Its strong performance on Chinese and English text enables cross-cultural dream symbol analysis that other models struggle with.

## Live Demo

[View Live →](https://dream-interpreter-mimo.vercel.app)

## License

MIT

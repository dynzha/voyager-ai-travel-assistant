# Voyager AI: Travel Assistant Chatbot

A travel chatbot that combines **classic NLP** (spaCy entity extraction and VADER sentiment analysis) with **Google Gemini**, served through a custom **Gradio** chat interface styled like a mobile messaging app.

Built as a **group project** at Universiti Teknologi MARA (UiTM).

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dynzha/voyager-ai-travel-assistant/blob/main/Voyager.ipynb)

![Voyager AI chat interface](images/voyager-chat-interface.png)
*The working Gradio chat interface: a trip request, then a halal-food follow-up. Voyager remembers the trip details and adds the dietary preference.*

---

## How it works

```
User message (Gradio chat interface)
   │
   ├─► Commands ──────── hi / help / bye → fixed replies
   ├─► Travel filter ─── off-topic questions are politely refused
   ├─► Sentiment ─────── travel word lists + VADER → Positive / Neutral / Negative
   ├─► Entities ──────── spaCy NER + regex → destination, date, budget (RM), number of people
   ├─► Memory ────────── remembers trip details and dietary needs across messages
   ├─► Missing details ─ reminds the user what is still needed
   │
   └─► Gemini 2.5 Flash, prompted with all of the above
          → Travel suggestion, tips and missing-detail reminder
```

## Features

- **Chat interface:** a custom Gradio UI with message bubbles, a Voyager AI header and a send button. `share=True` gives a temporary public link that also works on a phone.
- **Entity extraction:** spaCy named entities (places, dates, money) plus regex for Malaysian Ringgit budgets (`RM6,000`) and group size (`3 people`, `4 pax`), with a fallback list for destinations typed in lowercase.
- **Sentiment analysis:** travel-specific negative words (e.g. *cancelled*, *delayed*, *expensive*) are checked first, then VADER. When the user is frustrated, Voyager answers with empathy first.
- **Conversation memory:** destination, date, budget, number of people and dietary needs are remembered, so follow-ups like "what about hotels?" still use the trip details.
- **Dietary awareness:** detects halal, vegetarian and vegan preferences, allergies and "no pork", and keeps food suggestions consistent with them.
- **Clean formatting:** Gemini's answer is reformatted into spaced sections and numbered points for the chat bubbles.
- **Missing-detail reminders:** asks for the destination, date, budget or group size if they haven't been given yet.
- **Topic guard:** refuses non-travel questions (e.g. "solve my math homework").

### Example

```
I want to visit Japan in December with RM6000 for 3 people
```
Extracted entities:
```python
{'Destination': ['Japan'], 'Date': ['December'], 'Budget': ['RM6000'], 'Travellers': ['3']}
```

## App design

![Voyager app screens designed in Figma](images/voyager-app-screens.png)
*Mobile app UI designed in Figma: home, the Voyager AI chatbot, destination details and the trip budget planner.*

I designed a full Voyager mobile app prototype in **Figma** (about 60 screens): onboarding, sign-in, home, booking, wishlist, search, a budget planner, a weather widget, settings and the Voyager AI chat screen. The Gradio interface follows the same chat layout.

## Tech stack
Python · spaCy (`en_core_web_sm`) · VADER Sentiment · Google Gemini API (`google-genai`) · Gradio · Google Colab · Figma

## How to run

1. Click **Open in Colab** above.
2. Get a free API key from [Google AI Studio](https://aistudio.google.com/).
3. In Colab, open **Secrets** (the key icon in the left sidebar), add a secret named `GEMINI_API_KEY`, and turn on notebook access.
4. Run all cells. The last cell opens the chat interface and prints a public `gradio.live` link.

> The API key is never stored in the notebook. Don't paste your key into a code cell.

## Limitations
- Destination detection works best for well-known places and the destinations in the fallback list.
- Memory lasts only for the current session and is shared by everyone using the same running notebook.
- Recommendations come from Gemini and should be checked before booking.

## Team
Group project.

**My part (Masdiana Mahasim):** the chatbot notebook (NLP, Gemini integration, memory and the Gradio interface) and the Figma app prototype. My teammates handled the documentation and report.

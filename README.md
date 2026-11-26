# Voyager: AI Travel Assistant

A travel chatbot that combines **classic NLP** (spaCy entity extraction and VADER sentiment analysis) with **Google Gemini** to give structured, personalised travel recommendations.

Built as a **group project** at Universiti Teknologi MARA (UiTM).

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dynzha/voyager-ai-travel-assistant/blob/main/Voyager.ipynb)

![Voyager app screens designed in Figma](images/voyager-app-screens.png)
*Mobile app UI designed in Figma: home, the Voyager AI chatbot, destination details and the trip budget planner.*

---

## How it works

```
User message
   │
   ├─► Command check ── hi / help / bye → fixed replies
   ├─► Travel filter ── off-topic questions are politely refused
   ├─► Sentiment ────── travel word lists + VADER → Positive / Neutral / Negative
   ├─► Entities ─────── spaCy NER + regex → destination, date, budget (RM), travellers
   ├─► Memory ───────── remembers trip details across messages
   ├─► Budget logic ─── budget per person → Budget / Mid-Range / Comfort traveller
   │
   └─► Gemini 2.5 Flash, prompted with all of the above
          → Destination overview, hotels, food, transport,
            attractions, budget tips, travel tips
```

## Features

- **Entity extraction:** spaCy named entities (places, dates, money) plus regex for Malaysian Ringgit budgets (`RM6,000`) and group size (`3 people`, `4 pax`), with a fallback list for destinations typed in lowercase.
- **Sentiment analysis:** travel-specific negative words (e.g. *cancelled*, *delayed*, *expensive*) are checked first, then VADER. When the user is frustrated, Voyager starts with an empathetic sentence.
- **Conversation memory:** a destination given in one message is remembered for follow-ups like "recommend hotels".
- **Follow-up questions:** asks for the destination if a hotel, flight, food or itinerary question doesn't include one.
- **Budget profiling:** calculates budget per person and classifies the traveller type.
- **Topic guard:** refuses non-travel questions (e.g. "solve my math homework").
- **Structured output:** Gemini answers in a fixed format with 7 sections.

### Example

```
I want to visit Japan in December with RM6000 for 3 people
```
Extracted entities:
```python
{'Destination': ['Japan'], 'Date': ['December'], 'Budget': ['RM6000'], 'Travellers': ['3']}
```
→ RM2,000.00 per person → **Mid-Range Traveller** → Gemini recommendation.

## App design
Alongside the chatbot, I designed a full Voyager mobile app prototype in **Figma** (about 60 screens): onboarding, sign-in, home, booking, wishlist, search, a budget planner, a weather widget and settings. The chatbot screen uses the same 7-section answer format that the notebook asks Gemini to produce.

## Tech stack
Python · spaCy (`en_core_web_sm`) · VADER Sentiment · Google Gemini API (`google-genai`) · Google Colab

## How to run

1. Click **Open in Colab** above.
2. Get a free API key from [Google AI Studio](https://aistudio.google.com/).
3. In Colab, open **Secrets** (the key icon in the left sidebar), add a secret named `GEMINI_API_KEY`, and turn on notebook access.
4. Run all cells. The last cell starts the chat: type `help` to see example prompts and `bye` to exit.

> The API key is never stored in the notebook. Don't paste your key into a code cell.

## Limitations
- Destination detection works best for well-known places and the destinations in the fallback list.
- Memory lasts only for the current session.
- Recommendations come from Gemini and should be checked before booking.

## Team
Group project.

**My part (Masdiana Mahasim):** the chatbot notebook (NLP, Gemini integration and chat logic) and the Figma app prototype. My teammates handled the documentation and report.

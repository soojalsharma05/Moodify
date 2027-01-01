# Moodify

Drop in a photo and get a playlist that matches its mood.

**Try it here:** https://huggingface.co/spaces/SoojalSharma/Moodify

A rainy street and a birthday party shouldn't get the same music. Moodify looks at a picture, guesses the mood, and pulls matching songs from YouTube.

## How it works

```
Your photo
    |
    v
CLIP compares it with 18 mood descriptions
    |
    v
Top mood + top 5 scores
    |
    v
YouTube Data API search for that mood
    |
    v
6 music videos
```

I didn't train a model for this. [CLIP](https://huggingface.co/openai/clip-vit-base-patch32) already understands how images and text relate, so it can pick between moods it was never specifically trained on (zero-shot classification). Each mood is described in plain text, for example *"a soft peaceful calm quiet serene nature photo"*, so changing or adding a mood mostly means editing a few lines in `app.py`.

**Moods:** happy, sad, angry, fearful, surprised, excited, peaceful, romantic, nostalgic, dreamy, hopeful, mysterious, intense, playful, awe, triumphant, horror, anticipation

## Project structure

```
Moodify/
├── app.py             # the whole app
├── requirements.txt   # Python packages
├── README.md
├── LICENSE
└── .gitignore
```

Inside `app.py`:

| Part | What it does |
|---|---|
| `MOOD_*` dictionaries | Descriptions, search queries, colours and emojis for each mood |
| `predict_mood` | Scores the photo against every mood with CLIP |
| `get_songs` | Searches YouTube and handles missing keys or API errors |
| `run` | Connects the two and builds the playlist HTML |
| Gradio layout | Image upload, mood box, score chart and playlist |

## Built with

Python, PyTorch, Hugging Face Transformers, Gradio and the YouTube Data API v3.

## Run it locally

You'll need Python 3.10 or newer and a [YouTube Data API key](https://developers.google.com/youtube/v3/getting-started).

```bash
git clone https://github.com/soojalsharma05/Moodify.git
cd Moodify
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export YOUTUBE_API_KEY="your-key"   # Windows PowerShell: $env:YOUTUBE_API_KEY="your-key"
python app.py
```

Open the link printed in the terminal. The first run takes longer because the CLIP model has to download. Without an API key, mood detection still works, but you won't get any songs.

## Limitations

- Colour and lighting can sway the result a lot. A happy moment shot at night may come out as "mysterious".
- Some moods overlap, such as fearful and horror.
- The scores only compare these 18 moods with each other. They aren't a measure of accuracy.
- Each mood has one fixed search query, so similar photos get similar songs.
- YouTube's free quota limits the number of searches per day.

## Ideas for later

- Mix the top two moods when the scores are close
- Let the user choose a language or genre
- Test on a labelled set of photos to measure accuracy

## License

MIT

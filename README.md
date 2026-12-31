# Moodify

Drop in a photo and get a playlist that matches its mood.

**Try it here:** https://huggingface.co/spaces/SoojalSharma/Moodify

A rainy street and a birthday party shouldn't get the same music. Moodify looks at a picture, guesses the mood, and pulls matching songs from YouTube.

## How it works

1. You upload a photo.
2. [CLIP](https://huggingface.co/openai/clip-vit-base-patch32) compares it with 18 short text descriptions, one for each mood (for example, *"a soft peaceful calm quiet serene nature photo"*).
3. The closest description wins, and the app shows the top 5 moods with their scores.
4. The winning mood is turned into a search query for the YouTube Data API, which returns 6 music videos.

I didn't train a model for this. CLIP already understands how images and text relate, so it can classify moods it was never specifically trained on (zero-shot classification). Changing or adding a mood mostly means editing a few lines of text in `app.py`.

**Moods:** happy, sad, angry, fearful, surprised, excited, peaceful, romantic, nostalgic, dreamy, hopeful, mysterious, intense, playful, awe, triumphant, horror, anticipation

## Built with

Python, PyTorch, Hugging Face Transformers, Gradio and the YouTube Data API v3.

## Run it locally

You'll need Python 3.10 or newer and a [YouTube Data API key](https://developers.google.com/youtube/v3/getting-started).

```bash
git clone https://github.com/soojalsharma05/Moodify.git
cd Moodify
pip install -r requirements.txt

export YOUTUBE_API_KEY="your-key"     # Windows PowerShell: $env:YOUTUBE_API_KEY="your-key"
python app.py
```

Then open the link printed in the terminal. The first run takes longer because the CLIP model has to download.

Without an API key, mood detection still works, but you won't get any songs.

## Where it falls short

- Colour and lighting can sway the result a lot. A happy moment shot at night may come out as "mysterious".
- Some moods overlap (fearful and horror, for instance), so their scores can be close.
- The scores only compare these 18 moods with each other. They aren't a measure of how accurate the guess is.
- Songs come from a fixed search query per mood, so results don't vary much between similar photos.
- YouTube's free quota limits how many searches can be made in a day.

## Ideas for later

- Mix the top two moods when the scores are close
- Let the user choose a language or genre
- Test it on a labelled set of photos to measure accuracy

## License

MIT

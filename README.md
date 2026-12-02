# Gujarati API

REST API for Gujarati dictionary entries and pronunciation audio. Sikho and GujaratiWordOTD use the live deployment at https://gujarati.shivvtrivedi.com.

## Features

- Get all words with pagination
- Search for words by keyword
- Get specific word details by ID
- Get exact Gujarati word matches
- Get typeahead suggestions
- Get random words for practice
- Stream word and example audio

## Getting Started

### Prerequisites

- Python 3.8 or later to run the API
- Python 3.12 for the GitHub Actions test job

### Installation

1. Clone the repository:
   ```
   git clone https://github.com/shiv213/GujaratiAPI.git
   cd GujaratiAPI
   ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Run the application:
   ```
   python main.py
   ```

   The dictionary file is already in the repository at `data/gujarati_words_google_enhanced.json`. The API loads that file.

4. Open your browser and navigate to:
   ```
   http://localhost:8000/docs
   ```

### Tests

Install the runtime packages and the test-only packages, then run the suite from the repository root:

```
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest tests/test_words_api.py tests/test_word_data_quality.py tests/test_runtime_requirements.py
```

`requirements-dev.txt` (pytest and httpx) is for local tests and CI. `requirements.txt` stays limited to FastAPI, Uvicorn, and Pydantic so Railway installs are unchanged. The data-quality tests read the committed dictionary and audio files, so run pytest from the repository root. GitHub Actions runs this suite on every push and pull request.

### API Endpoints

- `GET /` - Service name, version, and a link to the docs

- `GET /api/v1/words` - Get all words with pagination
  - Query parameters:
    - `skip` (optional): Number of items to skip (default: 0)
    - `limit` (optional): Maximum number of items to return (default: 25, max: 500)

- `GET /api/v1/words/search` - Search for words containing a keyword
  - Query parameters:
    - `keyword` (required): Keyword to search for
    - `skip` (optional): Number of matching items to skip (default: 0)
    - `limit` (optional): Maximum number of matching items to return (default: 25, max: 500)

- `GET /api/v1/words/suggest` - Get typeahead suggestions
  - Query parameters:
    - `keyword` (required): Gujarati or romanized text to suggest from
    - `limit` (optional): Maximum number of suggestions to return (default: 10, max: 100)

- `GET /api/v1/words/random` - Get random words for practice or discovery
  - Query parameters:
    - `limit` (optional): Maximum number of random words to return (default: 10, max: 100)

- `GET /api/v1/words/count` - Get the total number of word entries

- `GET /api/v1/words/by-word/{word}` - Get all entries matching a Gujarati word exactly

- `GET /api/v1/words/{word_id}` - Get a word by its ID

- `GET /api/v1/audio/word/{word_id}` - Get the audio file for a word

- `GET /api/v1/audio/example/{word_id}` - Get the audio file for an example sentence

Interactive docs are at `/docs`.

## Sikho Integration

Sikho should treat this API as its dictionary and audio layer:

- Use `id` as the stable key for saved words, audio playback, dictation, and examples.
- Use `word`, `ipa`, `romanization`, `definitions`, `example`, `example_romanization`, and `example_translation` for word cards.
- Use `word_audio_url` and `example_audio_url` instead of parsing `word_audio` or `example_audio` paths.
- Use `/words/suggest` for search/typeahead when adding words to My Words.
- Use `/words/by-word/{word}` when the Akshara Explorer needs dictionary entries for exact Gujarati text.
- Keep akshara segmentation, matra labels, virama/conjunct detection, ra-form detection, and schwa-deletion teaching in Sikho's literacy layer.

## Data Structure

The API uses the following data model for words:

```json
{
  "id": "0",
  "word": "અકબંધ",
  "ipa": "/\\k.b\\n.d˙\\/",
  "romanization": "akbndh",
  "definitions": [
    {
      "pos": "adj.",
      "definition": "1. intact. 2. neither opened nor broken."
    }
  ],
  "example": "તેની ડાયરી અકબંધ હતી, કોઈએ તેને ખોલી ન હતી.",
  "example_romanization": "teni dayri akbndh hti, koie tene kholi n hti.",
  "example_translation": "His diary was intact, no one opened it.",
  "example_audio": "audio/examples/0.mp3",
  "word_audio": "audio/words/0.mp3",
  "example_audio_url": "/api/v1/audio/example/0",
  "word_audio_url": "/api/v1/audio/word/0",
  "has_example_audio": true,
  "has_word_audio": true
}
```

## Data enhancement scripts

Scripts at the repository root and in `scripts/` were used to build and correct the dictionary and its audio. The API does not import them, and they are not needed to serve words or audio on Railway.

Running the enhancement scripts requires Anthropic, Tavily, and/or Gemini credentials, which are separate from the runtime deploy:

- `enhance_gujarati_words.py` uses Anthropic and Tavily keys
- `fix_gujarati_spelling.py` uses `GEMINI_API_KEY`
- `scripts/audit_example_pairs_gemini.py` uses Vertex AI Gemini through `gcloud`

The other scripts in `scripts/` apply reviewed correction manifests or regenerate audio. Leave this set unused for normal development and deploys. Several of them write the live dictionary file or MP3s in place.

## Contributing

Contributions are welcome. Please open a pull request.

## License

**License: TBD.**

Flag for Shiv: this repository has no `LICENSE` file. Add one after a license is chosen.

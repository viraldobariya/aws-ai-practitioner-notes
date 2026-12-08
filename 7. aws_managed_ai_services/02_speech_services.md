# Speech Services: Transcribe and Polly

## Amazon Transcribe — speech to text

Transcribe converts spoken audio into text using **Automatic Speech Recognition (ASR)**, a deep-learning technique, quickly and accurately enough for production use. Two features matter beyond plain transcription: **Redaction** automatically removes Personally Identifiable Information from the output (names, phone numbers, and similar), and **Automatic Language Identification** handles multi-lingual audio without you having to specify the language up front.

Classic use cases: transcribing customer service calls (for later analysis — often feeding straight into Comprehend for sentiment/entity extraction), automating closed captioning and subtitling for video, and generating searchable metadata for a media archive so you can full-text-search across hours of recorded audio.

### Improving accuracy on domain-specific speech

Out of the box, Transcribe can mishear uncommon words — a technical term, an acronym, a brand name — the classic failure mode being something like hearing *"a USA my crow services"* when the speaker actually said *"AWS Microservices."* Two tools fix this, and they fix different things:

- **Custom Vocabularies** — add specific words or phrases (brand names, acronyms, jargon), optionally with pronunciation hints, to increase the chance Transcribe recognizes a word it wouldn't otherwise know.
- **Custom Language Models** — train on your own domain-specific *text* so Transcribe learns the broader *context* a word tends to appear in, which helps especially with large volumes of domain-specific speech.

The practical rule: use **both together** for the highest accuracy — a vocabulary fixes individual unfamiliar words, a language model fixes the surrounding context those words tend to show up in, and neither fully substitutes for the other.

### Toxicity Detection

A more recent, ML-powered capability: Transcribe can flag **voice-based toxicity**, using both speech cues (tone and pitch) and the text content itself — catching categories like sexual harassment, hate speech, threats, abuse, profanity, insults, and other graphic content. This matters because text-only toxicity detection (the kind Comprehend or a content filter would do on a transcript) misses tone entirely — a sarcastic or aggressive *delivery* of an otherwise neutral sentence is exactly what the voice-based signal is built to catch.

## Amazon Polly — text to speech

Polly is the mirror image of Transcribe: it turns text into lifelike speech using deep learning, letting you build applications that genuinely *talk* — audiobooks, IVR phone systems, voice-enabled chatbots, accessibility features.

A handful of features make Polly's output production-usable rather than just a generic robotic voice:

- **Lexicons** — define how specific text should be read aloud. Without one, "AWS" gets read as three separate letters; a lexicon entry maps it to "Amazon Web Services" instead (or "W3C" to "World Wide Web Consortium").
- **SSML (Speech Synthesis Markup Language)** — markup tags embedded in your text that control pronunciation and delivery directly: `<break time="2s"/>` for a pause, `<emphasis level="strong">` for vocal emphasis, or a whispered delivery for a specific phrase.
- **Voice engines** — Polly offers multiple synthesis engines (standard, neural, long-form, and generative), trading off cost against how natural the output sounds; the generative and long-form engines in particular are tuned for content meant to be listened to for extended periods, like audiobooks.
- **Speech marks** — metadata encoding exactly where each sentence or word starts and ends in the generated audio, which is what makes lip-syncing an animated avatar or highlighting words as they're spoken (karaoke-style captions) possible.

**Production insight:** the lexicon/SSML combination is where most of the real engineering effort in a Polly-based product actually goes — getting raw generated speech to sound acceptable is easy, but getting your product's own brand names, numbers, and awkward phrasing to read naturally takes deliberate lexicon work, tested against real example sentences, not a one-time setup you can forget about.

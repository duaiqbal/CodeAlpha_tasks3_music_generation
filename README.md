# CodeAlpha_Music_Generation

**CodeAlpha Artificial Intelligence Internship — Task 3: Music Generation with AI**

## Description

This project builds an AI system that learns musical patterns from a set of
MIDI files and generates new, original note/chord sequences using an
LSTM (Long Short-Term Memory) recurrent neural network. The generated
sequences are converted back into a playable MIDI file.

## Objective

Demonstrate a complete AI music-generation pipeline: MIDI data collection →
preprocessing → LSTM model training → sequence generation → MIDI output —
using a lightweight architecture that runs on a normal laptop, without any
paid APIs or GPU requirement.

## Features

- Automatic scanning of a `data/midi/` folder for training files
- MIDI parsing and note/chord extraction using `music21`
- Sequence + vocabulary preprocessing, cached to disk for reuse
- Small, configurable LSTM model (Embedding → LSTM → Dropout → LSTM → Dense)
- Configurable training (epochs, batch size via command line)
- Temperature-controlled generation (more conservative or more creative output)
- Clear, beginner-friendly error messages (missing files, corrupt MIDI, etc.)
- Output saved as a standard `.mid` file playable in any MIDI player/DAW

## Technologies Used

- Python 3.10 / 3.11
- TensorFlow / Keras (LSTM model)
- music21 (MIDI parsing and reconstruction)
- NumPy

## Project Structure

```
CodeAlpha_Task3_Music_Generation/
│
├── data/midi/          # Put your training MIDI files here
├── processed/           # Auto-generated: cached sequences + vocabulary
├── models/               # Auto-generated: trained model
├── generated/             # Auto-generated: output MIDI files
├── src/
│   ├── prepare_data.py    # MIDI -> sequences
│   ├── train.py             # Builds + trains the LSTM
│   ├── generate.py           # Generates new MIDI music
│   └── utils.py              # Shared helper functions
├── config.py                 # All tunable settings in one place
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

### 1. Install Python 3.10 or 3.11
Download from [python.org](https://www.python.org/downloads/) if not already installed.

### 2. Create a virtual environment

Windows PowerShell:
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Windows Command Prompt:
```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

### 3. Upgrade pip and install dependencies
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## How to Run

### Step 1 — Add MIDI files
Place 5–20 `.mid` or `.midi` files into `data/midi/`. A small set of
public-domain classical piano MIDIs works well for a demo. If this folder
is empty, `prepare_data.py` will stop and tell you exactly what's missing.

### Step 2 — Preprocess the data
```bash
python src/prepare_data.py
```
This extracts notes/chords from every MIDI file, builds a vocabulary, and
saves the results to `processed/`.

### Step 3 — Train the model
```bash
python src/train.py --epochs 20
```
Adjust `--epochs` and `--batch_size` as needed. The trained model is saved
to `models/music_lstm_model.keras`.

### Step 4 — Generate new music
```bash
python src/generate.py --length 200 --temperature 1.0
```
The generated file is saved to `generated/generated_music.mid`. Open it in
any MIDI player, DAW, or notation software (e.g. MuseScore) to listen.

## How the AI Model Works

1. **MIDI parsing (music21):** Each MIDI file is parsed into a stream of
   `Note` and `Chord` objects. Notes become pitch strings (e.g. `C4`);
   chords become dot-separated pitch-class strings (e.g. `4.8.11`).
2. **Sequencing:** All extracted tokens across every file are combined into
   one long sequence. A vocabulary (unique token → integer ID) is built,
   and sliding windows of `SEQUENCE_LENGTH` tokens become training inputs,
   with the token immediately following each window as the target output.
3. **Model:** An Embedding layer turns token IDs into dense vectors, two
   stacked LSTM layers learn temporal patterns across the sequence, and a
   final Dense+softmax layer predicts a probability distribution over the
   vocabulary for "what note/chord comes next."
4. **Training:** The model is trained with categorical cross-entropy loss
   to predict the next token given the previous `SEQUENCE_LENGTH` tokens.
5. **Generation:** Starting from a random seed sequence from the training
   data, the model repeatedly predicts the next token, samples one (using
   temperature-scaled sampling for controllable randomness), appends it,
   and slides the window forward. The resulting token sequence is converted
   back into `music21` Note/Chord objects and written out as a MIDI file.

## Limitations

- Musical quality depends heavily on the size and quality of the MIDI
  dataset, training duration, and model size — this is a small
  demonstration model, not a research-grade music generator.
- Fixed note spacing (no rhythm/duration modeling) is used for simplicity.
- No audio (WAV/MP3) rendering is included by default — output is MIDI,
  which is the pipeline's required minimum deliverable. Audio rendering
  would require an additional tool such as FluidSynth and a soundfont,
  which is optional and not required to demonstrate the pipeline.

## Future Improvements

- Model note duration/rhythm in addition to pitch
- Use a larger, more diverse MIDI dataset
- Add attention mechanisms or a Transformer-based model
- Add optional audio rendering via FluidSynth

## Testing

Manual verification checklist:
1. Run `prepare_data.py` with an empty `data/midi/` folder → confirm a
   clear error message appears instead of a crash.
2. Add MIDI files, re-run `prepare_data.py` → confirm `processed/` files
   are created and event/vocabulary counts are printed.
3. Run `train.py --epochs 5` for a quick smoke test → confirm the model
   trains without shape errors and saves to `models/`.
4. Run `generate.py` → confirm `generated/generated_music.mid` is created
   and opens correctly in a MIDI player.

## Screenshots

_(Add screenshots of training output and the generated MIDI file here for submission/demo.)_

## GitHub Usage

Suggested repository name: `CodeAlpha_Music_Generation`

```bash
git init
git add .
git commit -m "Task 3: AI Music Generation with LSTM"
git branch -M main
git remote add origin https://github.com/<your-username>/CodeAlpha_Music_Generation.git
git push -u origin main
```

Do **not** commit `.venv/`, `processed/*.pkl`, `models/*.keras`, or
`generated/*.mid` — these are excluded via `.gitignore` since they are
large and fully reproducible from the code + your MIDI dataset.

## CodeAlpha Internship Note

This project was completed as part of the CodeAlpha Artificial Intelligence
Internship, Task 3: Music Generation with AI.

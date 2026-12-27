[README.md](https://github.com/user-attachments/files/36883314/README.md)
# IRCM speech encryption: listening example

Audio example for the paper "Multi-Level Lossless Speech Encryption in the Integer Wavelet Domain Using a 2D
Hyperchaotic Map" (M. Yousefi Sorkhi and S. Tabibian).

Open the page: `index.html` (published with GitHub Pages).

| File | Content |
|---|---|
| `audio/original.wav` | original sentence, 16 kHz, 16-bit, mono, 9.81 s |
| `audio/encrypted.wav` | encrypted (same length and format) |
| `audio/decrypted.wav` | decrypted with the right key, bit-identical to the original |
| `audio/wrong_key.wav` | decrypted with a key that differs by 1e-14 in one parameter |
| `audio/demo_spectrogram.png` | waveforms and spectrograms of the four files |

The encrypted and wrong-key files are full-scale noise: lower the volume before playing them.

Audio source: utterance 251-136532-0000 of the LibriSpeech corpus, dev-clean set (V. Panayotov, G. Chen,
D. Povey and S. Khudanpur, "Librispeech: an ASR corpus based on public domain audio books," ICASSP 2015,
doi:10.1109/ICASSP.2015.7178964), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/);
converted from FLAC to WAV and encrypted. The results in the paper use TIMIT, which may not be redistributed.

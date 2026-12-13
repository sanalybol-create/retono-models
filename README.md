# Retono — public files

Public files for **Retono: Karaoke & Chords**, an Android app that changes the key and tempo of songs, removes vocals or instruments and shows chords. All processing happens on the phone.

- [Privacy policy](PRIVACY.md)
- [Support & feedback](../../issues) — questions, bug reports and ideas are welcome (English or Russian).

## What is here

| Folder | Contents |
|---|---|
| `models/` | Vocal/instrument separation models the app downloads on first use (2, 4 and 5 tracks; `htdemucs/`: high-quality 6 tracks). |
| `lame-jni/` | The exact LAME MP3 encoder source code built into the app, with the JNI wrapper and build script. |
| `play/` | Short screen recordings used for the Google Play foreground-service declaration. |

## Licenses

- **Separation models** — converted to ONNX from [Spleeter](https://github.com/deezer/spleeter) by Deezer Research (MIT License). The 2-track model comes from the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) export (Apache License 2.0); the 4- and 5-track models were converted from the original Spleeter checkpoints. The 5-track files are split into parts under 20 MB for CDN delivery and joined by the app.
- **4-track separation model** (`models/scnet/`) — [SCNet](https://github.com/starrytong/SCNet) by Weinan Tong et al. (MIT License; the author confirmed the released weights may be redistributed with attribution), official MUSDB checkpoint, exported to ONNX without its STFT stage; weights stored as float16, split into parts under 20 MB.
- **High-quality separation model** (`models/htdemucs/`) — [Demucs v4](https://github.com/facebookresearch/demucs) `htdemucs_6s` by Meta AI (MIT License), exported to ONNX without its STFT stage (the app computes the STFT); weights stored as float16. `htdemucs_6s_v2` is the same network with its attention computed in blocks of queries, and `htdemucs_6s_encoder` + `htdemucs_6s_decoder` are v2 cut in two at the decoder, run one after the other (identical output, about a third of the memory on the phone). Split into parts under 20 MB for CDN delivery and joined by the app.
- **LAME** — GNU Lesser General Public License 2.0, see `lame-jni/lame/COPYING`. You may rebuild `libmp3lame` from `lame-jni/` with the Android NDK (`CMakeLists.txt`) and replace the library in the app.

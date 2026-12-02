# Tazawwad Quran – downloadable files

Files that the Tazawwad Quran app downloads after it is installed, so that the
app itself stays small. They are published as releases by
`.github/workflows/publish.yml`:

| Release | Files | Used for |
|---|---|---|
| `fonts-v1` | `p1.ttf` … `p604.ttf` | One font per Mushaf page (QPC V2) |
| `model-v1` | `encoder.int8.onnx`, `decoder.int8.onnx`, `tokens.txt` | Offline recitation (speech recognition) |

The app checks every downloaded file against the SHA-256 hashes in
`fonts.sha256` and `model.sha256` and discards a file that does not match.

# Third-party notices

iiVoiceOver's own code is MIT. Native dependencies and voice assets
retain their separate licenses. No Python runtime or Qt library is required.

- Component: Native libpiper; Pinned source: OHF-Voice/piper1-gpl `619f513580c04dff5ef9a680f6f3f6979ed94d2e`; License / notice: GPL-3.0, upstream `COPYING`
- Component: eSpeak NG; Pinned source: espeak-ng/espeak-ng `212928b394a96e8fd2096616bfd54e17845c48f6`; License / notice: GPL-3.0-or-later, upstream `COPYING`; language data retain upstream terms
- Component: ucd-tools; Pinned source: Included in the pinned eSpeak NG source; License / notice: Upstream `COPYING` and Unicode `COPYING.UCD` notices
- Component: Open JTalk frontend; Pinned source: tsukumijima/open_jtalk `4a1ef70897689d2ee6b8f9be35454a3a4b15b289`; License / notice: Upstream BSD / MeCab notices, copied from the native dependency
- Component: ONNX Runtime; Pinned source: Microsoft 1.22.0 native CPU distribution; License / notice: MIT, `LICENSE`, `ThirdPartyNotices.txt`, `Privacy.md`
- Component: nlohmann/json 3.11.2; Pinned source: Header supplied by pinned libpiper; License / notice: MIT; Niels Lohmann; installed `nlohmann-json-MIT.txt` and header notices
- Component: uni-algo; Pinned source: Header supplied by pinned libpiper; License / notice: Public domain or MIT; full installed header notice
- Component: en_US-ljspeech-medium; Pinned source: rhasspy/piper-voices `c10ece1aade47bb51c153c893d14e5bf8e5b7117`; License / notice: Repository metadata: MIT; voice MODEL_CARD: public-domain LJ Speech data, trained from scratch

The voice is an English single-speaker model. Its upstream model card and
source/hashes are preserved in `models/` and installed with the package.
The dataset identifies its text, recordings and annotations as public domain:
<https://keithito.com/LJ-Speech-Dataset/>. The model card is preserved from
<https://huggingface.co/rhasspy/piper-voices/blob/c10ece1aade47bb51c153c893d14e5bf8e5b7117/en/en_US/ljspeech/medium/MODEL_CARD>.
Other Piper voices have independent terms and are not licensed by this notice.

The build downloads native dependency sources and SHA-256-verified inference
and model archives. `cmake/PatchPiper.cmake` makes these local libpiper changes:
exception-safe construction, disabling ONNX telemetry after environment
creation, UTF-8 conversion of ONNX paths on Windows, C++23 compilation, and
restricting native ONNX library lookup to the supplied distribution.
Rebuilding this repository applies the same patch. Fetched sources remain in
`build/`; upstream notices install under `share/licenses/iiVoiceOver/`.
Open JTalk is built by libpiper, but this initial API accepts only
eSpeak-phonemized voice configurations.

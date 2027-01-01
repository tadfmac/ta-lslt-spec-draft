# ta-lslt

**Loosely Synchronized Leaderless Timelines**

[日本語は下にあります](#日本語)

**Read online: [https://tadfmac.github.io/ta-lslt-spec-draft/](https://tadfmac.github.io/ta-lslt-spec-draft/)** (English, and the Japanese translation)

ta-lslt is a small protocol with which devices on different kinds of local networks share one time base and any number of timelines: computers in an IP network, a device on a USB cable, battery-powered devices on a radio link that knows nothing of IP. A device that is attached to two networks connects them by itself. There is no leader and no server. The time base is not the time of day; ta-lslt does not replace NTP. Any device can change a timeline, changes can be agreed on before they take effect, and devices that were separated return to one time base and one state when they can communicate again. It carries no audio, video, lighting levels, or device control, only the time and how far each timeline has progressed. It is meant for things that have to happen together: sound and lighting in an installation, instruments that share a tempo, exhibits that repeat a programme.

It does not depend on a particular lower layer. The specification defines its use over UDP, over a line between two devices (UART, USB serial, USB-MIDI), and over simple radio systems such as ESP-NOW and [ta-link](https://github.com/tadfmac/ta-link-spec-draft). A second document describes bridges to systems that do not use ta-lslt: how a timeline follows MIDI Time Code, MIDI Clock, an NTP server, or the clock of a computer or an audio output, and how MIDI Time Code, MIDI Clock, and Open Sound Control are produced from a timeline.

ta-lslt does not encrypt or authenticate messages, and must not be used for functions on which the safety of people depends.

## Status

Both documents were submitted to the IETF as individual Internet-Drafts on 2027-01-01: the main document, version 0.0.16, as [draft-kodama-talslt-01](https://datatracker.ietf.org/doc/draft-kodama-talslt/), and the bridge document, version 0.0.3, as [draft-kodama-talslt-bridge-00](https://datatracker.ietf.org/doc/draft-kodama-talslt-bridge/). The submitted texts are tagged with these names in this repository; `draft-kodama-talslt-00` (2026-12-31) was version 0.0.15. An Internet-Draft is a working document, not a standard, and the IETF has not endorsed it.

This repository holds the **editor's copies**, where the next revisions are prepared. They can be ahead of the submitted revisions.

| | |
|---|---|
| Specification version | 0.0.16 (draft-kodama-talslt-01) |
| Version of the bridge document | 0.0.3 (draft-kodama-talslt-bridge-00) |
| Version field in messages | 1 (0x01) |
| Intended status | Experimental |

Read the main document first; the bridge document is only needed to connect MIDI, NTP, the clock of a computer or an audio output, or Open Sound Control.

The Organization identifier is the Company ID EA:2D:31. The UDP port (57684) is not final: it is for experiments only and must not be used in products. The same applies to the MIDI identifier 0x7D.

Version 0.0.16 corrects an error: when three time bases met one after the other, all devices could agree on wrong positions. It also adds tests for implementations (Appendix B) and clarifies rules. The messages are unchanged, and devices with 0.0.15 and 0.0.16 can work together.

This repository contains the specification only. The reference implementation (C99 core, links over UDP, MIDI, serial lines, ESP-NOW, and ta-link, converters, an Arduino library for ESP32, and a module for web pages; Apache License 2.0) is in [tadfmac/ta-lslt](https://github.com/tadfmac/ta-lslt).

## Files

| File | Content |
|---|---|
| [`draft-kodama-talslt-01.md`](draft-kodama-talslt-01.md) | Source (kramdown-rfc). **The English text is normative.** |
| [`out/draft-kodama-talslt-01.txt`](out/draft-kodama-talslt-01.txt), [`.html`](out/draft-kodama-talslt-01.html), [`.xml`](out/draft-kodama-talslt-01.xml) | Rendered draft |
| [`draft-kodama-talslt-01.ja.md`](draft-kodama-talslt-01.ja.md), [`out/draft-kodama-talslt-01.ja.html`](out/draft-kodama-talslt-01.ja.html) | Unofficial Japanese translation |
| [`draft-kodama-talslt-bridge-00.md`](draft-kodama-talslt-bridge-00.md) | Bridges between ta-lslt and other systems: source. **The English text is normative.** |
| [`out/draft-kodama-talslt-bridge-00.txt`](out/draft-kodama-talslt-bridge-00.txt), [`.html`](out/draft-kodama-talslt-bridge-00.html), [`.xml`](out/draft-kodama-talslt-bridge-00.xml) | Rendered draft |
| [`draft-kodama-talslt-bridge-00.ja.md`](draft-kodama-talslt-bridge-00.ja.md), [`out/draft-kodama-talslt-bridge-00.ja.html`](out/draft-kodama-talslt-bridge-00.ja.html) | Unofficial Japanese translation |
| [`tools/render_ja.py`](tools/render_ja.py) | Renders the Japanese translation to HTML with the same style |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CONTRIBUTING.ja.md`](CONTRIBUTING.ja.md) | How to contribute, and the terms (English is authoritative) |

## License and patents

- The text of this specification (the drafts, the translation, and the rendered files in `out/`) is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE). Copyright (c) 2026 Hideyuki Kodama (TripArts Music).
- `tools/render_ja.py` is licensed under the MIT License. See [tools/LICENSE](tools/LICENSE).
- **The author does not assert any patent rights against implementations of this specification.** Anyone may implement it without fee or membership. The full promise, and the one asked of contributors, is in [CONTRIBUTING.md](CONTRIBUTING.md).
- The author cannot promise that no one else holds a patent that covers an implementation. If you make or sell a product, please check this for the countries concerned.

## Rendering

English (needs [kramdown-rfc](https://github.com/cabo/kramdown-rfc) and [xml2rfc](https://pypi.org/project/xml2rfc/)):

```sh
kramdown-rfc draft-kodama-talslt-01.md > draft.xml
xml2rfc --v2v3 draft.xml -o out/draft-kodama-talslt-01.xml
xml2rfc --text --html out/draft-kodama-talslt-01.xml
```

Japanese (after the English HTML; needs `pip install markdown`):

```sh
python3 tools/render_ja.py draft-kodama-talslt-01.ja.md out/draft-kodama-talslt-01.html out/draft-kodama-talslt-01.ja.html
```

The bridge document is rendered in the same way.

## Acknowledgments

The protocol was designed and implemented with the help of an AI coding assistant.

---

## 日本語

**ブラウザーで読む：[https://tadfmac.github.io/ta-lslt-spec-draft/](https://tadfmac.github.io/ta-lslt-spec-draft/)**（英語と日本語訳）

ta-lslt は、違う種類のローカルなネットワークの機器が、1 つのタイムベースと、その上の任意の数の「タイムライン」を共有するための、小さなプロトコルです。IP のネットワークのコンピューター、USB のケーブルの先の機器、IP を使わない無線の、電池で動く機器などです。2 つのネットワークにつながった機器は、設定しなくても 2 つをつなぎます。運ぶのは、共有する時間と、それぞれのタイムラインがどこまで進んだかだけです。音声、映像、照明の値、機器の制御は運びません。リーダーもサーバーもありません。タイムベースは実際の時刻ではなく、NTP の代わりではありません。どの機器でもタイムラインを変更でき、変更は効く前に合意できます。離れていた機器は、再び通信できるようになれば、1 つのタイムベースと 1 つの状態に戻ります。インスタレーションの音と照明、テンポを共有する楽器、演目を繰り返す展示など、同時に起きてほしいもののためのプロトコルです。

まず[本体の日本語訳](draft-kodama-talslt-01.ja.md)を読んでください。MIDI、NTP、コンピューターや音声の出力のクロック、Open Sound Control とつなぐ方は、続けて[ブリッジの文書の日本語訳](draft-kodama-talslt-bridge-00.ja.md)を読んでください。正は英語版です。

特定の下位層に依存しません。仕様は、UDP、シリアル接続（UART、USB シリアル）、USB-MIDI 接続、ESP-NOW や [ta-link](https://github.com/tadfmac/ta-link-spec-draft) のようなコネクションレス無線の上での使い方を定めます。ta-lslt を使わないシステムとのブリッジは、もう 1 つの文書に書いています。タイムラインを MIDI タイムコード、MIDI Clock、NTP サーバー、コンピューターや音声の出力のクロックに従わせる方法と、タイムラインから MIDI タイムコード、MIDI Clock、Open Sound Control を作る方法です。

暗号化も認証もしません。人の安全に関わる機能に使ってはいけません。

### 状態

2 つの文書を、個人の Internet-Draft として、2027-01-01 に IETF へ提出しました。本体（0.0.16）は [draft-kodama-talslt-01](https://datatracker.ietf.org/doc/draft-kodama-talslt/)、ブリッジの文書（0.0.3）は [draft-kodama-talslt-bridge-00](https://datatracker.ietf.org/doc/draft-kodama-talslt-bridge/) です。提出した版には、このリポジトリで同じ名前のタグを付けています。`draft-kodama-talslt-00`（2026-12-31）は 0.0.15 でした。Internet-Draft は作業中の文書であり、標準ではなく、IETF が承認したものでもありません。

このリポジトリにあるのは**編集中の版**で、次の改訂を準備する場所です。提出した版より先に進んでいることがあります。0.0.16 では、3 つのタイムベースが順に出会うと、全員が誤った位置で一致することがある不具合を直し、実装の試験（付録 B）を足し、あいまいだった規則をはっきりさせました。メッセージは変わらず、0.0.15 の機器とも一緒に動きます。

組織の識別子は、Company ID の EA:2D:31 です。UDP のポート（57684）は、最終のものではありません。実験だけに使い、製品に使ってはいけません。MIDI の識別子 0x7D も同じです。

このリポジトリにあるのは、仕様だけです。リファレンス実装（C99 のコア、UDP・MIDI・シリアル接続・ESP-NOW・ta-link のつながり、コンバーター、ESP32 用の Arduino ライブラリー、Web ページ用のモジュール。Apache License 2.0）は [tadfmac/ta-lslt](https://github.com/tadfmac/ta-lslt) にあります。

### 許諾と特許

- 仕様の文章は CC BY 4.0、`tools/render_ja.py` は MIT License です。
- **著者は、この仕様の実装に対して特許の権利を主張しません。** 誰でも、費用も会員の資格もなしに実装できます。詳しくは [CONTRIBUTING.ja.md](CONTRIBUTING.ja.md) にあります。
- ほかの人が、実装に関わる特許を持っていないことは、保証できません。製品を作る方や売る方は、対象の国について確かめてください。

# ta-lslt

**Loosely Synchronized Leaderless Timelines**

[日本語は下にあります](#日本語)

ta-lslt is a small protocol with which devices on different kinds of local networks share one time base and any number of timelines: computers in an IP network, a device on a USB cable, battery-powered devices on a radio link that knows nothing of IP. A device that is attached to two networks connects them by itself. There is no leader and no server. The time base is not the time of day; ta-lslt does not replace NTP. Any device can change a timeline, changes can be agreed on before they take effect, and devices that were separated return to one clock and one state when they can communicate again. It is meant for things that have to happen together: sound and lighting in an installation, instruments that share a tempo, exhibits that repeat a programme.

It does not depend on a particular lower layer. The specification defines its use over UDP, over a line between two devices (UART, USB serial), and over simple radio systems such as ESP-NOW and [ta-link](https://github.com/tadfmac/ta-link-spec-draft). It also describes bridges to systems that do not use ta-lslt: how a timeline follows MIDI Time Code, MIDI Clock, or an NTP server, and how other programs follow a timeline.

ta-lslt does not encrypt or authenticate messages, and must not be used for functions on which the safety of people depends.

## Status

This is the **editor's copy** of an individual Internet-Draft, written in the IETF format. **It has not been submitted to the IETF**, and it is changing often. The boilerplate in the rendered text ("This Internet-Draft is submitted ...") describes the document as it will be once submitted.

| | |
|---|---|
| Specification version | 0.0.14 |
| Version field in messages | 1 (0x01) |
| Intended status | Experimental |

The Organization identifier is the Company ID EA:2D:31. The UDP port (57684) is not final: it is for experiments only and must not be used in products.

There is no published implementation yet.

## Files

| File | Content |
|---|---|
| [`draft-kodama-talslt-00.md`](draft-kodama-talslt-00.md) | Source (kramdown-rfc). **The English text is normative.** |
| [`out/draft-kodama-talslt-00.txt`](out/draft-kodama-talslt-00.txt), [`.html`](out/draft-kodama-talslt-00.html), [`.xml`](out/draft-kodama-talslt-00.xml) | Rendered draft |
| [`draft-kodama-talslt-00.ja.md`](draft-kodama-talslt-00.ja.md), [`out/draft-kodama-talslt-00.ja.html`](out/draft-kodama-talslt-00.ja.html) | Unofficial Japanese translation |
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
kramdown-rfc draft-kodama-talslt-00.md > out/draft-kodama-talslt-00.xml
xml2rfc --text --html out/draft-kodama-talslt-00.xml
```

Japanese (after the English HTML; needs `pip install markdown`):

```sh
python3 tools/render_ja.py draft-kodama-talslt-00.ja.md out/draft-kodama-talslt-00.html out/draft-kodama-talslt-00.ja.html
```

## Acknowledgments

The protocol was designed and implemented with the help of an AI coding assistant.

---

## 日本語

ta-lslt は、違う種類のローカルなネットワークの機器が、1 つのタイムベースと、その上の任意の数の「タイムライン」を共有するための、小さなプロトコルです。IP のネットワークのコンピューター、USB のケーブルの先の機器、IP を知らない無線の、電池で動く機器などをそろえます。2 つのネットワークにつながった機器は、自分で 2 つをつなぎます。リーダーもサーバーもありません。タイムベースは実際の時刻ではなく、NTP の代わりではありません。どの機器でもタイムラインを変更でき、変更は効く前に合意できます。離れていた機器は、再び通信できるようになれば、1 つのタイムベースと 1 つの状態に戻ります。設備の音と照明、テンポを共有する楽器、演目を繰り返す展示など、一緒に起きる必要があるもののために作っています。

特定の下位層に依存しません。仕様は、UDP、シリアル接続（UART、USB シリアル）、USB-MIDI 接続、ESP-NOW や [ta-link](https://github.com/tadfmac/ta-link-spec-draft) のようなコネクションレス無線の上での使い方を定めます。ta-lslt を使わないシステムとのブリッジ（MIDI タイムコード、MIDI Clock、NTP サーバーにタイムラインを従わせる方法と、ほかのプログラムがタイムラインに従う方法）も書いています。

暗号化も認証もしません。人の安全がかかる機能に使ってはいけません。

### 状態

個人の Internet-Draft の**編集中の版**で、IETF にはまだ提出していません。頻繁に変わります。版は 0.0.14 です。

組織の識別子は、Company ID の EA:2D:31 です。UDP のポート（57684）は、最終のものではありません。実験だけに使い、製品に使ってはいけません。公開している実装は、まだありません。

### 許諾と特許

- 仕様の文章は CC BY 4.0、`tools/render_ja.py` は MIT License です。
- **著者は、この仕様の実装に対して特許の権利を主張しません。** 誰でも、費用も会員の資格もなしに実装できます。詳しくは [CONTRIBUTING.ja.md](CONTRIBUTING.ja.md) にあります。
- ほかの人が、実装に関わる特許を持っていないことは、保証できません。製品を作る方や売る方は、対象の国について確かめてください。

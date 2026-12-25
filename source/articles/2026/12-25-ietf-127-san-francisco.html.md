---
title: "IETF 127 San Franciscoの個人的まとめ"
date: 2026-12-25 22:15 +0900
tags: 
- ietf
---

![](2026/ietf-127-san-francisco.png)

## IETF 127
<https://datatracker.ietf.org/meeting/127/proceedings>

IETF 127は2026年11月14日〜20日にアメリカ、サンフランシスコで開催されました。例によって以下は個人的な感想を無責任に書き散らかしたものです。内容の誤りなどについては責任を取りませんし、まとめもAIによって生成したものです。

はちゃめちゃに公開が遅れたうえに、今回は[北陸Ruby会議02が被ってしまった](/2026/hokurikurk02/)のでどのセッションも聞けていません。被ったといっても初日(hackathon day)だけではありますけど……というか、ボイコット運動もあった[^boycott-ietf127]んですが、結局SFで開催されましたね。まあ会場抑えるのとか大変だし、もしキャンセルとなったらキャンセル料とかもあるでしょうし……

[^boycott-ietf127]: 経緯については[IETF 122のときのブログに書いた](/2025/ietf-122-bangkok/)んですが、当時のキャンペーンページがtakeoverされておる……wayback machineで見ると2026-07-16にはのっとられてますね。

WGの記載はscheduleの順のような、そうでないような感じです。

## aipref
* <https://ietf-wg-aipref.github.io>
* <https://datatracker.ietf.org/meeting/127/session/aipref/>
* [IETF 127 aipref まとめ：robots.txt への選好付与の互換性問題と AI-use の範囲（3案） - Draft Chamber](https://draft-chamber.unasuke.dev/s/z6UPN9U6Cg4cJ2jKA5msNTQc)

> The AI Preferences Working Group will standardize building blocks that allow for the expression of preferences about how content is collected and processed for Artificial Intelligence (AI) model development, deployment, and use.

aipref wgのcharterは上のようになっています。というかIETFでAIが関連するwgってどんなのがあるのかについてちょっと調べてみました。

[IETF 127 AI関連WG/BoFまとめ（agentproto, dawn, AUDIT, vcon, wimse/oauth, aipref, webbotauth, mlcodec, net4ai, nmrg） - Draft Chamber](https://draft-chamber.unasuke.dev/s/BGtAkPFxCLZYHiLTJTXa6Nhr)

agentprotoとかaipref、webbotauthは名前でわかりやすいですが、vconやauditなど全然知らなかったwgがあるな〜と思っています。そして積極的に追うには多いという……

[Workload Authorization Grant: an open standard for secure agent access | Claude by Anthropic](https://claude.com/ja/resources/articles/workload-authorization-grant) も、wimseで議題に挙がってましたね。

## squad

* <https://datatracker.ietf.org/group/squad/about/>
* [IETF 127 SQUAD BoF まとめ(QUIC + IP multicast による大規模配信) - Draft Chamber](https://draft-chamber.unasuke.dev/s/qCQvWqJsNB3psUoNe7Pf7EkL)

これはwgではなくbofではあって、でもQUICに関連するのでちょっと見ておこうかと思ったものです。QUICとIP multicastを用いて大規模な配信を行うためのアーキテクチャについて。課題は明かになり、ただしまだWGにはならずBoFのまま進みそう。Flexicastは面白そうな取り組みで、Multipath QUICを拡張してmulticastを実現するっぽく。

## happy
* <https://datatracker.ietf.org/meeting/127/session/happy/>
* [IETF 127 HAPPY WG まとめ：HEv3 は WGLC へ、Firefox/Chromium/Swift の実装報告、エラーレポートは対象を絞る方向 - Draft Chamber](https://draft-chamber.unasuke.dev/s/iReyU654Hbi9RDrfLB3Uf4a3)

(スライドがちょっとグロい……) HEv3はWGLCに進みそう。

## masque
* <https://datatracker.ietf.org/meeting/127/session/masque/>
* [IETF 127 MASQUE WG セッションまとめ - Draft Chamber](https://draft-chamber.unasuke.dev/s/SoF7mJNoLTGkV5Vqx81C7D5A)

WGのcloseが見えてきている段階……？

## tiptop
* <https://datatracker.ietf.org/meeting/127/session/tiptop/>
* [IETF 127 TIPTOP WG セッションまとめ：ユースケースは IESG へ、アドレス空間は天体単位か組織単位かで継続議論 - Draft Chamber](https://draft-chamber.unasuke.dev/s/pnmsa4B4MGUARz52umd7qvTb)

たしかにNTPどうするというのはありそうですね……時刻合わせもそうだし、そもそも地球時間を使うのかどうかとかも。

## moq
* <https://datatracker.ietf.org/meeting/127/session/moq/>
* [IETF 127 MOQ WG まとめ（全3セッションの文字起こし反映版）：moq-uri は採択コールへ、fill fetch の制限は結論出ず、SSTS は現設計を維持、次の相互運用ターゲットは draft-24 - Draft Chamber](https://draft-chamber.unasuke.dev/s/XTAXp2bzVWCaeLXfSnLsxCCA)

IETF外ですが、もともとDemuxedという年イチの配信系技術のカンファレンスが会場が抑えられなくて？開催できなくなったので、代わりに2026年10月8日にDEMOQEDという名のイベントが開催されています。

* <https://moqalliance.org/demoqed-2026/>
    * <https://moqalliance.org/demoqed-2026/videos/>
    * 録画があるのは嬉しいけど、資料へのlinkはないんですかね？
* <https://moq.dev/blog/demoqed/>

また、moqあたりの技術を追っている日本の方が増えているようで、嬉しい限りです(自分は全然追えてないので)。

[DEMOQED 2026で見えたMoQの現在地 - supurazakoの文字ログ](https://supurazako.com/posts/demoqed-2026/)


## plants
* <https://datatracker.ietf.org/meeting/127/session/plants/>
* [IETF 127 PLANTS WG セッションまとめ - Draft Chamber](https://draft-chamber.unasuke.dev/s/fkEvNrhoSHxT8XPnNxcJ9NQL)

[#pqc\_study](https://web-study.connpass.com/event/404826/)に参加して、post-quantam関連はどのwgを見ればいいのかというのを質問したところ、plants、pquip、uta、ipsec、ssh related、cfrg、saagあたりというお話だったのでひとまずplantsの会議の内容を見てみることにしました。

この会議以降にPQ関連で色々ありましたが……話されている内容はMTCだなあという感想です。

## quic
* <https://datatracker.ietf.org/meeting/127/session/quic/>
* [IETF 127 QUIC WG まとめ（議事録・録画文字起こし・ML投稿より） - Draft Chamber](https://draft-chamber.unasuke.dev/s/cXg5Jz9faCnuJ4N9S9aJhWmi)

QUIC-LBの導入状況がなかなか興味深いですね。qlogがRFCになるのはいつのことやら……

## tls
* <https://datatracker.ietf.org/meeting/127/session/tls/>
* [IETF 127 TLS WG まとめ（会議＋メーリングリスト 10/16〜11/22） - Draft Chamber](https://draft-chamber.unasuke.dev/s/dhwJMhyyk7obamfr7Nqu93tj)

HSTSのようにPQによる接続を要求できるようにする仕組みはなかなか興味深い気はしつつ、これはTLS wgの話なのかというのはごもっともという感じですね。HTTP headerであるべきかTLS extensionであるべきかも。

## webtrans
* <https://datatracker.ietf.org/meeting/127/session/webtrans/>
* [IETF 127 WebTransport WG まとめ：フロー制御は「SETTINGS を待つ」か「常に有効」かを ML で合意確認へ、反映後に改めて WGLC - Draft Chamber](https://draft-chamber.unasuke.dev/s/rWdo4VsPEhNLJAPGA3Pp1uob)

フロー制御についてどうするか、が決まればWGLCに進むという流れだったみたいですね。

## scone
* <https://datatracker.ietf.org/meeting/127/session/scone/>
* [IETF 127 SCONE WG まとめ：リチャータせず2文書を仕上げてクローズへ、appman は -04 で WGLC、ECHO と qlog は QUIC WG へ - Draft Chamber](https://draft-chamber.unasuke.dev/s/QCiUue7RdkTTkzeTNDcU76y4)

こちらもWGのクローズが見えてきているという状況？

## ccwg
* <https://datatracker.ietf.org/meeting/127/session/ccwg/>
* [IETF 127 CCWG まとめ：BBR は WGLC 目前、Reno/CUBIC の整理と新提案（CUBACK・C4）が議論の焦点 - Draft Chamber](https://draft-chamber.unasuke.dev/s/qLpsg7BVuzrTs8dYYpcvWxXY)

hackathonでの取り組みが面白そうですね。Netflixからクラウドゲーミングに関係するdraftが出されていて、そういえばNetflixでゲームできるんだったとなりました。

## httpapi
* <https://datatracker.ietf.org/meeting/127/session/httpapi/>
* [IETF 127 HTTPAPI WG まとめ：Idempotency-Key のエラーは Problem Types で区別へ、RateLimit は -12 で大幅改訂、Events Query の採択コールは IETF 128 直後 - Draft Chamber](https://draft-chamber.unasuke.dev/s/eurxJDbFvFxRxms8qjMaKWu5)

Idempotency-Key復活！Idempotency-Key復活！！

## httpbis
* <https://datatracker.ietf.org/meeting/127/session/httpbis/>
* [IETF 127 HTTPBIS WG まとめ：Resumable Uploads は2回目の WGLC へ、Unbound DATA は標準化トラックでの採択コールを検討、Signature-Key の共通ヘッダー化には反対が強い - Draft Chamber](https://draft-chamber.unasuke.dev/s/XmtPMAUxc8SB68BWFLjeMQcT)

Resumable UploadsがまたWGLCに進めたのは嬉しいですね。402 Payment Requiredが標準として定義されるようになるかも？

## おわりに
IETF 127を駆け抜けてきました。IETFを見始めた116 Yokohamaの頃を思い出せば、あの頃はQUIC以外のWGについては全然アンテナを張っていられませんでしたが、今では興味のあるdraftや面白そうなdraftが様々なWGに存在していて、視野が広がったなと感じます。そのぶん大変な思いをしてもいますが……

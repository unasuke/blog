---
title: "QUIC実装月報 2026年12月"
date: 2026-12-27 21:00 +0900
tags: 
- quic
- quic-impl-monthly-report
---

![](2026/quic-impl-monthly-report-202612-raiha-quic-v2.png)


Translated by AI (and reviewed by me) from handwritten Japanese text. (日本語が後に続きます)

## QUIC v2 support
Since the previous monthly report, I had the opportunity to speak with kazuho at YAPC::Tokyo 2026, during which I realized I had completely forgotten to support QUIC v2. Consequently, I have been working on adding support for QUIC v2.

* [Add QUIC version 2 and version negotiation (RFC 9369, RFC 9368) by unasuke · Pull Request #11 · unasuke/raiha](https://github.com/unasuke/raiha/pull/11)
* [Support QUIC v2 and version negotiation by unasuke · Pull Request #32 · unasuke/quic-ruby](https://github.com/unasuke/quic-ruby/pull/32)

## Creating a Demo Site
This also came up during my conversation with kazuho, who suggested that once QUIC v2 is supported, I consider posting it to the QUIC WG mailing list. I thought that made sense, but I decided to first create a website that serves as a demo for each implementation, and I have been working on that. Work stalled at several points—for instance, [quic-interop/quic-interop-runner](https://github.com/quic-interop/quic-interop-runner) was flagged on GitHub and became inaccessible during the implementation process, and I had to temporarily pause work requiring Terraform due to the HashiCorp incident. Since then, I've become busy with the RubyWorld Conference and the kosendj, so I haven't been able to get anything done. I'm thinking of launching the site and posting it to the mailing list by the end of next month.


## QUIC v2への対応
前回の月報以降、YAPC::Tokyo 2026にてkazuhoさんとお話しする機会があり、そこでQUIC v2に対応するのをすっかり忘れていることに気付きました。という訳で、QUIC v2への対応を進めていました。

* [Add QUIC version 2 and version negotiation (RFC 9369, RFC 9368) by unasuke · Pull Request #11 · unasuke/raiha](https://github.com/unasuke/raiha/pull/11)
* [Support QUIC v2 and version negotiation by unasuke · Pull Request #32 · unasuke/quic-ruby](https://github.com/unasuke/quic-ruby/pull/32)

## デモ用サイトの作成
これもkazuhoさんと話したときのことですが、QUIC v2に対応したらquic wgのMLに流してみてはどうかというアドバイスを頂きました。それは確かにな～と思ったのですが、どうせならそれぞれの実装のデモとなるWebサイトを作ってからにしようと思い、そのようなものを作っています。実装の途中で[quic-interop/quic-interop-runner](https://github.com/quic-interop/quic-interop-runner)がGitHub側でflaggedとなり見えなくなったり、HashiCorpのインシデントでterraformが必要な作業を一旦中断したりしたタイミングで作業が止まってしまい、そこからRubyWorld Conferenceや高専DJ部などで自分が多忙になったので何もできていません。来月中には立ち上げてMLに流そうかと考えています。

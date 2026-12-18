---
title: "Metal3.ioリリースチーム"
summary: "CNCF Incubating ProjectであるMetal3.ioのリリースチームに所属"
date: 2026-09-26
description: "Metal3.ioプロジェクトにおけるリリースチームとしての活動。"
tags: ["Kubernetes", "Metal3", "Go", "OSS"]
showDate: false
showReadingTime: false
showWordCount: false
---

Kubernetesでベアメタルマシンを管理するOSS、[Metal3.io](https://metal3.io/)のリリースチームとして活動しています。

## Metal3とは

Metal3は、物理サーバーの登録やOSイメージのプロビジョニングから、Kubernetesクラスターの構築・更新までをKubernetes APIで管理するOSSです。
Metal3.io自体もKubernetes上で動作し、KubernetesのリソースとAPIをインターフェースとして利用します。

2019年にRed Hatによって開始され、同年にEricssonが参加しました。
2020年9月にCNCF Sandboxへ入り、2025年8月に[CNCF Incubating Project](https://www.cncf.io/blog/2025/08/27/metal3-io-becomes-a-cncf-incubating-project/)へ昇格しました。

## 活動内容

リリースチームの一員として、各コンポーネントのリリース作業やパッチ修正などを行っています。

変更内容と依存関係を確認し、リリースノートの作成、テスト結果の確認、パッケージ更新、リリース後の成果物の検証などを行います。

## Contributions

- [OCI image URLs without checksum](https://github.com/metal3-io/cluster-api-provider-metal3/pull/3522)
- [Fix Linux detection for kubectl installation in Leap CI](https://github.com/metal3-io/cluster-api-provider-metal3/pull/3723)
- [Run zizmor for release branch PRs](https://github.com/metal3-io/baremetal-operator/pull/3644)
- [[release-0.14]Run zizmor for release branch PRs](https://github.com/metal3-io/baremetal-operator/pull/3675)
- [Bump OpenTelemetry to v1.45.0](https://github.com/metal3-io/ip-address-manager/pull/1636)
- [CAPM3 v1.13.5 release](https://github.com/metal3-io/cluster-api-provider-metal3/pull/3760)
- [IPAM v1.13.6 release](https://github.com/metal3-io/ip-address-manager/pull/1642)
- [IPAM v1.14.1 release](https://github.com/metal3-io/ip-address-manager/pull/1639)
- [BMO v0.14.2 release](https://github.com/metal3-io/baremetal-operator/pull/3726)
- [Bump Go to 1.26.9, osv-scanner to v2.6.0 and go group dependencies](https://github.com/metal3-io/baremetal-operator/pull/3723)
- [BMO v0.13.6 release](https://github.com/metal3-io/baremetal-operator/pull/3722)
- [CAPM3 v1.14.2 release](https://github.com/metal3-io/cluster-api-provider-metal3/pull/3840)
- [Bump BMO to v0.14.2, IPAM to v1.14.2, Go to 1.26.9, osv-scanner to v2.6.0 and Go dependencies](https://github.com/metal3-io/cluster-api-provider-metal3/pull/3838)

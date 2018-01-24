* [お問い合わせ先](#howto)
* [端末からどのような情報を取得していますか？](#info)
* [SDK のログ出力は抑制できますか？](#log)
* [バージョン番号はどういう意味がありますか？](#version)


<a name="howto"></a>
## お問い合わせ先

- 担当者へお問い合わせください

<a name="info"></a>
## 端末からどのような情報を取得していますか？

- 次の情報を取得しています

| 名称 | API | 詳細 |
| --- | --- | --- |
| advertising ID | `AdvertisingIdClient.Info getId()` | ユーザーがオプトアウト設定をしている場合には取得しない |
| OS バージョン | `Build.VERSION.RELEASE` | `2.2`, `4.0.3 ` など |
| 端末名称 | `Build.MODEL` | `Nexus One`, `X06HT` など |
| 言語設定 | `Locale.getDefault().getLanguage()` | `ja`, `en` など |
| 国コード | `Locale.getDefault().getCountry()` | `JP`, `US` など |

<a name="log"></a>
## SDK のログ出力は抑制できますか？

次のコードを任意の場所に書いてください

```Java
RFP.setMuteLogOutput(true);
```

<a name="version"></a>
## バージョン番号はどういう意味がありますか？

[semver](http://semver.org/) に従います
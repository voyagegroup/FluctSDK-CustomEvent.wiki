## 概要

本手順書は`AdMob/DFPメディエーション`において、  
カスタムイベントを利用してfluctの広告を表示するためのものとなります。  
カスタムイベントの導入ガイドと合わせてご参照ください。

[AdMob カスタムイベント導入ガイド](https://developers.google.com/mobile-ads-sdk/docs/admob/android/custom-events?hl=ja)

[DFP カスタムイベント導入ガイド](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/custom-events?hl=ja)

## 前提条件

- FluctSDKがアプリに導入済みであること

    FluctSDKの導入ができていない場合は、[SDKの導入方法](https://github.com/voyagegroup/FluctSDK-Android/wiki/SDK%E3%81%AE%E5%B0%8E%E5%85%A5%E6%96%B9%E6%B3%95)の下記手順を行ってください。

    * app/build.gradle への追加
    * app/src/main/AndroidManifest.xml へ追加

## 導入手順

### ステップ 1：広告ユニットID / 広告ユニットコード を受け取る

弊社で 広告表示用のID / コード を発行する必要がございますので、  
弊社営業担当までお問い合わせください。

### ステップ 2：アプリへ FluctCustomEvent を追加する

build.gradle 内の dependencies に FluctCustomEvent を追加してください。
```gradle
dependencies {
    ...
    // FluctCustomEvent
    compile 'jp.fluct:FluctCustomEvent:1.0.0'
    ...
}
```

### ステップ 3：広告を設置して表示確認をする

AdMob/DFPの導入手順に沿って、バナー広告もしくはインタースティシャル広告を設置してください。  
ステップ1でお渡しした 広告ユニットID / コード を設定することで、FluctSDKを介して広告が表示されます。
- AdMob
	- [バナー広告](https://developers.google.com/mobile-ads-sdk/docs/admob/android/banner?hl=ja)
	- [インタースティシャル広告](https://developers.google.com/mobile-ads-sdk/docs/admob/android/interstitial?hl=ja)
- DFP
	- [バナー広告](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/banner?hl=ja)
	- [インタースティシャル広告](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/interstitial?hl=ja)


設定項目は下記のようになっております。

* Select Network: `Custom Event`
* Parameter: 弊社より発行したMediaID(例: `0000000108`)
* Label: 任意の文字列
* Class Name
  * バナー: `jp.fluct.customevent.FluctCustomEventBanner`
  * インタースティシャル: `jp.fluct.customevent.FluctCustomEventInterstitial`

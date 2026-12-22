# Android SDK Fluct メディエーション

# はじめに

Arutana の広告がない広告枠では、Fluct の広告を代わりに表示できます（メディエーション）。
本項では、Fluct の広告を表示するためにアプリに追加するもの（Fluct アダプターと FluctSDK）と、その設定を示します。
本項の手順 2 以降には、Arutana SDK の導入手順に追加する作業だけを記載しています。Arutana SDK のほかの手順書で済んでいる場合がある作業には、その旨を書いています。

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

### 対応バージョン

Android 8.0 以降(API Level 26)
Arutana SDK 0.1.7 以降
Fluct アダプター 0.0.1
FluctSDK 9.17.1 以降（動作を確認した版: 9.17.1）

FluctSDK 9.17.0 以前では、インタースティシャル広告で Fluct の広告を表示するとアプリが強制終了します。必ず 9.17.1 以降を使ってください。

Google Mobile Services のライセンスがない端末（Fire OS 搭載端末など）と、ブラウザアプリが入っていない端末は、FluctSDK が対応していません。

### Fluct の広告を表示する条件

次の条件をすべて満たす場合に、Fluct の広告を表示します。

- 広告枠に、Arutana の担当者が Fluct の設定をしている
- Arutana から配信する広告がない
- アプリに Fluct アダプターと FluctSDK が組み込まれている

広告 ID（Advertising ID）の利用は、Fluct の広告を表示する条件ではありません（後述の「広告 ID の扱い（任意）」を御覧ください）。

次の場合は Fluct の広告を表示せず、これまでどおりの通知をします。

- 通信エラー・オフラインなど、Arutana の広告を取得できなかった場合
- 表示回数の上限（フリークエンシーキャップ）に達している場合

### 対応する広告

| 広告 | Fluct の広告 |
|---|---|
| バナー広告 | 320×100 のバナー |
| インタースティシャル広告 | 300×250 のバナーを、Arutana のインタースティシャル（モーダル）の中に表示 |
| 動画広告 | 対象外 |

### 導入の流れ

1\. Arutana SDK を導入します（導入済みの場合は不要）
<br>↓<br>
2\. Fluct アダプターを追加します
<br>↓<br>
3\. FluctSDK を追加します

必ず行う作業は、手順 1〜3 です。広告表示の実装（コード）と proguard の設定の変更は不要です。

広告 ID の扱いは任意の設定です。アプリの方針に合わせて、後述の「広告 ID の扱い（任意）」で選んでください。FluctSDK を追加すると、広告 ID の権限がアプリに自動で追加されるので、広告 ID を利用しないアプリは確認してください。

# 1. Arutana SDK を導入する

Fluct の広告は、Arutana のバナー広告・インタースティシャル広告の枠に表示します。Arutana SDK を導入していない場合は、先に次の手順で Arutana SDK を導入し、Arutana の広告を表示できるようにしてください。

- [SDK インストール手順](https://github.com/Locationvalue/arutana_Android_SDK/blob/main/doc/sdk_install.md)
- [バナー広告導入手順](https://github.com/Locationvalue/arutana_Android_SDK/blob/main/doc/banner_ad.md)（バナー広告で Fluct を表示する場合）
- [モーダル広告導入手順](https://github.com/Locationvalue/arutana_Android_SDK/blob/main/doc/modal_ad.md)（インタースティシャル広告で Fluct を表示する場合）

Arutana SDK を導入済みで、Arutana の広告を表示できている場合、この手順は不要です。

# 2. Fluct アダプターを追加する

### ダウンロードする

配布リポジトリの libs から `arutana-fluct-adapter-0.0.1.aar` をダウンロードしてください。

### プロジェクトに追加する

1\. ダウンロードした `arutana-fluct-adapter-0.0.1.aar` を、アプリモジュールの libs フォルダに置きます。

2\. アプリレベルの build.gradle ファイルを開き、dependencies 配下に以下のステートメントを追加します。

```
dependencies {
    // 以下を追加
    implementation files('libs/arutana-fluct-adapter-0.0.1.aar')
}
```

# 3. FluctSDK を追加する

FluctSDK は、Fluct アダプターには含まれていません。アプリに追加してください。

1\. FluctSDK の Maven リポジトリを追加します。プロジェクトレベルの build.gradle ファイル（または settings.gradle ファイル）の repositories 配下に、以下のステートメントを追加します。

```
repositories {
    google()
    // 以下を追加
    maven {
        url 'https://voyagegroup.github.io/FluctSDK-Android/m2/repository'
        content {
            includeGroupByRegex("jp\\.fluct.*")
            // FluctSDK が依存する OMID ライブラリ（Fluct 用ビルド）
            includeGroup("com.iab.omid.library")
        }
    }
}
```

2\. アプリレベルの build.gradle ファイルを開き、dependencies 配下に以下のステートメントを追加します。

```
dependencies {
    // 以下を追加
    implementation 'jp.fluct:FluctSDK:9.17.1'
}
```

詳しくは、Fluct のスタートガイドを御覧ください。
https://voyagegroup.github.io/FluctSDK-Doc/#/fluctsdk-android/start

### 権限について

FluctSDK が必要とする権限（`android.permission.INTERNET`、`android.permission.ACCESS_NETWORK_STATE`）は Arutana SDK に含まれており、ビルド時にアプリへ自動で追加されるので、追加は不要です。
広告 ID の権限（`com.google.android.gms.permission.AD_ID`）は必須ではありません。後述の「広告 ID の扱い（任意）」を御覧ください。

### proguard について

Arutana SDK と Fluct アダプターには、必要な proguard の設定を同梱しています。アプリ側での追加の設定は不要です。

### Google Play のデータセーフティー

FluctSDK が収集するデータは、Fluct の次のページを御覧ください。広告 ID を利用するかどうかに関わらず、データセーフティーの申告に含めてください。
https://voyagegroup.github.io/FluctSDK-Doc/#/fluctsdk-android/others/data-safety

# 広告 ID の扱い（任意）

本項の設定は任意です。広告 ID を利用しなくても、Fluct の広告は表示されます。

### FluctSDK を追加すると、広告 ID の権限が自動で追加されます

FluctSDK は、広告 ID を取得するライブラリ（`com.google.android.gms:play-services-ads-identifier`）を使っています。このライブラリに `com.google.android.gms.permission.AD_ID` の権限が含まれているため、FluctSDK を追加すると、アプリの AndroidManifest.xml に書かなくても、ビルド時にこの権限がアプリへ追加されます。
この権限があると、FluctSDK は広告 ID を取得して広告のリクエストに使います（ユーザーが広告 ID の利用を拒否している場合を除きます）。

Arutana の配信で広告 ID を利用するかどうかは、この権限とは別です。[Advertising ID を利用した配信実施時の実装方法](https://github.com/Locationvalue/arutana_Android_SDK/blob/main/doc/advertising_id.md) の実装をしない限り、Arutana SDK は広告 ID を利用しません。

### 広告 ID を利用する場合（Fluct の推奨）

Fluct は、Android 12（API Level 31）以降をサポートする場合、この権限を付けることを強く推奨しています。権限は自動で追加されているので、追加の作業はありません。

Google Play Console で、広告 ID の申告をしてください。必要に応じて、アプリのプライバシーポリシーや利用者への説明も見直してください。

### 広告 ID を利用しない場合

権限を取り除いて広告 ID の取得を止められるのは、targetSdkVersion 33 以上のアプリだけです。targetSdkVersion 32 以下のアプリでは、権限を取り除いても FluctSDK は広告 ID を取得します（ユーザーが広告 ID の利用を拒否している場合を除きます）。Fluct アダプターには広告 ID の取得を止める設定がないため、広告 ID を利用しない場合は targetSdkVersion を 33 以上にしてください。

アプリの AndroidManifest.xml に次の行を追加し、自動で追加された権限を取り除いてください。

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools" ...>
    <uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
</manifest>
```

- 権限を取り除くと、広告 ID を取得できなくなり、ユーザーが広告 ID の利用を拒否している場合と同じ扱いになります。Fluct の広告は表示されますが、配信される広告が減る場合があります。
- この設定はアプリ全体に効きます。Arutana の配信やほかの SDK で広告 ID を利用している場合は、取り除かないでください。
- 権限が取り除かれたかは、Android Studio で AndroidManifest.xml を開き、Merged Manifest タブで確認できます。

# 広告の表示について

### バナー広告

- Fluct の広告は、Arutana の広告と同じく、配置先の View の幅いっぱいに、320:100 の比率を保って拡大・縮小して表示します。配置先の View の高さを固定している場合は、その高さに収まる大きさにします。
- 広告の大きさは読み込み時に決まります。画面の回転などで View の大きさが変わった場合は、`start()` を呼び直してください。
- 読み込み時に配置先の View が非表示（`GONE`）などで幅が決まっていない場合は、320×100dp で表示します。
- Fluct は、320×100 の枠にも 320×50 の広告を返すことがあります（Fluct の仕様）。その場合は、広告の領域の上下の中央に表示します。
- Fluct SDK 側で広告のローテーションを行うことはありません。ただし、アドネットワークによっては、タグ側の仕様により一定時間ごとに広告が自動で切り替わる場合があります。
- 広告を更新する場合は、Arutana の広告と同じく `start()` を呼び直してください。

### インタースティシャル広告

- Fluct の 300×250 の広告を、Arutana のインタースティシャルの中に表示します。
- Fluct の広告を表示している間は、「詳細はこちら」ボタンと注意書きを表示しません。
- `preload()` / `show()` の呼び出しはこれまでどおりです。Fluct の広告を表示した場合も、`show()` は true を返します。

### Listener の通知

Fluct の広告も、Arutana の広告と同じ Listener メソッドで通知します。

| 状況 | バナー広告 | インタースティシャル広告 |
|---|---|---|
| Fluct の広告を受信した | onReceiveAd | arutanaInterstitialReceiveAd |
| Fluct の広告もなかった | onFailedToReceiveAd（ArutanaErrorCode.NO_AD） | arutanaInterstitialFailedToReceiveAd（ArutanaErrorCode.NO_AD） |
| Fluct の広告がタップされた | onClickAd | arutanaInterstitialDidTapAd |
| 受信した Fluct の広告が、後から表示できなくなった | onFailedToReceiveAd（ArutanaErrorCode.NO_AD） | arutanaInterstitialFailedToReceiveAd（ArutanaErrorCode.NO_AD）※ |

Fluct の広告の受信を 5 秒待っても完了しない場合は、Fluct の広告もなかったものとして通知します。

Fluct の広告は、受信を通知した後でも、Fluct 側のエラーで表示できなくなることがあります。その場合は、受信の通知の後に失敗を通知します。バナー広告では枠が空になるので、必要に応じて広告を取り直すか、枠を隠してください。

※ インタースティシャル広告では、まだ表示していない広告だけが対象です。この通知の後に `show()` を呼ぶと false が返り、その広告は表示されません。表示中の広告で起きた場合は、空のモーダルを残さないようモーダルを閉じ、arutanaInterstitialClose を通知します。

### Fluct の設定について

Fluct アダプターは、fluct の指定により、広告を読み込む前に `FluctExperimentalSettings.setBannerOmsdkSignalDisabled(true)` を呼びます。この設定は FluctSDK 全体に効くため、アプリで Fluct のバナー広告を直接使っている場合は、そのバナーにも適用されます。

### テストモードについて

Fluct のバナー広告にはテストモードがありません。`setEnableTestMode(true)` を指定しても、Fluct からは通常の広告が返ります。
テストモードを有効にすると、Fluct アダプターの詳細なログを出力します。

# うまく表示されない場合

まず、ログを出力して状況を確認してください。ログは Logcat に `ArutanaSDK` のタグで出力されます。

## Code {.tabset}

### Kotlin

```
// 確認が済んだら削除してください
LogUtils.setLogLevel(Log.DEBUG) // io.dearone.arutana.utils.LogUtils
arutana.setEnableTestMode(true) // Fluct アダプターの詳細なログも出力します（インタースティシャル広告も同じメソッドです）
```

### Java

```
// 確認が済んだら削除してください
LogUtils.setLogLevel(Log.DEBUG); // io.dearone.arutana.utils.LogUtils
arutana.setEnableTestMode(true); // Fluct アダプターの詳細なログも出力します（インタースティシャル広告も同じメソッドです）
```

## {-}

| ログ | 原因と対処 |
|---|---|
| `Mediation adapter is not available.` | Fluct アダプターまたは FluctSDK が見つかりません。`arutana-fluct-adapter-0.0.1.aar` と FluctSDK の dependencies を確認してください |
| `Mediation failed.` | Fluct の広告を受信できませんでした（エラーが `type=TIMEOUT` の場合は、5 秒以内に受信できなかったことを示します）。Fluct がエラーを返した場合は、直前の `onFailedToLoad` のログに Fluct のエラーコードが出力されます |
| `Mediation start.` が出ない | Arutana の広告を受信したか、広告枠に Fluct の設定がありません。広告枠の設定は Arutana の担当者にお問い合わせください |

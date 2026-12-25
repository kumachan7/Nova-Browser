Nova Browser（Androidネイティブ版）

このZIPはAPKではなく、Android Studioでビルドするためのプロジェクトです。
HTML iframeではなくAndroid WebViewでページをアプリ内表示します。

機能:
・Brave Search検索
・タブ追加/切替（タブを長押しで閉じる）
・戻る/進む/再読み込み
・ブックマーク/閲覧履歴
・ファイルダウンロード
・ページ共有

注意:
WebViewでも100%すべてのサイトを表示できる保証はありません。
サイト側がWebViewを拒否する場合、DRMや特殊な認証などは利用できないことがあります。
Brave本体の広告ブロックやプライベート機能と同等ではありません。

ビルド:
Android Studioでこのフォルダを開き、Gradle Sync後に Build > Build APK(s)。
必要: Java 17、Android SDK 35。Gradle 8.9 / Android Gradle Plugin 8.7.3。
APKは app/build/outputs/apk/debug/app-debug.apk に生成されます。

アプリ名:
app/src/main/AndroidManifest.xml の android:label="Nova Browser" を変更。
アイコン:
app/src/main/res/drawable/ic_nova.xml を差し替えてください。

## 概要
各デバイスプラグインが持っているファイルにアクセスするためのAPI。<br>Javascriptからは、バイナリを直接操作することができない。その為にURIという形にして返却することになる。<br>その為にFile Receive APIでファイルを取得する際には、Filesプロファイルを経由して取得できるURIにしている。<br>例えば、Javascriptでは、取得したURIが画像の場合には、imgタグのsrcに設定して画像を表示する。<br>テキストの場合には、XMLHttpRequestでテキストを取得する。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--files">GET /files</a></td><td>各デバイスプラグインが持っているファイルにアクセスする。</td></tr>
    </tbody>
</table>


## <a name="get--files">GET /files</a>

### 種別
one-shot

### 概要
各デバイスプラグインが持っているファイルにアクセスする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>uri</td><td>string</td><td>Yes</td><td>リソースのURL。デバイスプラグインが持つファイルのURI。</td></tr>
    </tbody>
</table>

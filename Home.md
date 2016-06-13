コマンド一覧 

<table>
    <tr>
        <td>Pin</td>
        <td>ON</td>
        <td>OFF</td>
        <td>備考</td>
    </tr>
    <tr>
        <td>D2</td>
        <td>c</td>
        <td>C</td>
        <td>Err(点滅)</td>
    </tr>
    <tr>
        <td>D3</td>
        <td>d</td>
        <td>D</td>
        <td>Warn</td>
    </tr>
    <tr>
        <td>D4</td>
        <td>e</td>
        <td>E</td>
        <td>NG</td>
    </tr>
    <tr>
        <td>D5</td>
        <td>f</td>
        <td>F</td>
        <td>OK</td>
    </tr>
    <tr>
        <td>D8</td>
        <td>i</td>
        <td>I</td>
        <td>Testing</td>
    </tr>
    <tr>
        <td>D9</td>
        <td>j</td>
        <td>J</td>
        <td>Building(点滅)</td>
    </tr>
    <tr>
        <td>A5</td>
        <td>t</td>
        <td>T</td>
        <td>Sound t:NG T:OK</td>
    </tr>
</table>

A3:Buttonを押すとD2:ErrLEDをOFFにします。

Arduinoを使った、シンプルなXFDです。

配線図
![配線図](https://raw.github.com/wiki/Blue-Tone/AlarmBoy/images/AlarmBoy_Fritzing.jpg)

概念図
![概念図](https://raw.github.com/wiki/Blue-Tone/AlarmBoy/images/Overview.jpg)


#設定
##node-serialport設定
nodeインストール
NODE_PATH 環境変数にパスを登録。windows 7 の場合, C:/Users/ユーザー名/AppData/Roaming/npm/node_modules
npm install -g serialport

確認
C:\AlarmBoy\tool\win\node-serialport\SerialTest.bat
を実行

##Jenkins設定 
###プラグイン
Post build task　https://wiki.jenkins-ci.org/display/JENKINS/Post+build+task

api token設定

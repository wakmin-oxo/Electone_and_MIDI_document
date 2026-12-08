# Arduinoを用いたMIDIデバイス製作

## 目次

- [6 Arduinoを用いたMIDIデバイス製作](#6-arduinomidi)
  - [6.1 Arduinoの基礎](#61-arduino)
    - [6.1.1 Arduinoとは](#611-arduino)
    - [6.1.2 Arduinoボード](#612-arduino)
    - [6.1.3 Arduino言語](#613-arduino)
    - [6.1.4 Arduino始めの一歩　Lチカ](#614-arduino-l)
    - [6.1.5 Arduinoとシリアル通信](#615-arduino)
  - [6.2 MIDI ソフトウェア設計 (Arduino MIDI Library)](#62-midi-arduino-midi-library)
  - [6.3 MIDI ハードウェア設計](#63-midi)
    - [6.3.1 MIDI OUT](#631-midi-out)
    - [6.3.2 MIDI IN](#632-midi-in)
  - [6.4 電子電気回路部品の紹介](#64)
  - [6.5 フォン端子とその他のインターフェース](#65)
    - [6.5.1 フォン端子](#651)
    - [6.5.2 その他のインターフェース](#652)

---

## 6 Arduinoを用いたMIDIデバイス製作

この章ではMIDIデバイスの製作に役立つArduinoの説明と、回路設計に関する簡単な説明を与える。ただし、Arduinoの文法等に関する詳細な解説はしない。



この章の参考書

- MIDI1.0規格書

  きちんとしたものを作るなら、まず規格を参照しなくてはいけない。

- Arduinoのすすめ

  Arduinoを解説しているサイトは多いが、その中で私が最もお世話になったサイト。

- Arduino 日本語リファレンス

  Arduino言語についての説明。

- Arduino MIDI Libraryの使い方

  Arduinoを使ってMIDIを処理するなら間違いなく使うライブラリの詳細な解説。もしこの方がMIDI Libraryの紹介を書いていなければ、私は本稿のようなハックはしていなかった。



### 6.1 Arduinoの基礎

#### 6.1.1 Arduinoとは

**Arduino**はマイコンの一種で、ArduinoボードにArduino言語を書き込んで使う。Arduinoができることは単純で、せいぜい「電圧の値を読む」「電圧を出力する」「計算する」ことしかできない。しかし、それらを組み合わせれば、大いに役立つデバイスを工夫次第で作ることができる。Arduino開発環境であるArduino IDEは、[公式サイト](https://www.arduino.cc/en/software)[^96]から無料でダウンロードできる。

#### 6.1.2 Arduinoボード

Arduino公式が出しているハードウェアにはいくつか種類がある。以下に代表的なArduinoボードを紹介する。

- Arduino UNO

  Arduinoの主要モデルである。インターネット上に情報が多いので、分からないことがあったときに解決策にたどり着く可能性が高い。初心者はまずこれを買うのが良い。

- Arduino Leonardo

  ArduinoをqwertyキーボードとしてWindowsに認識させることができる。

- Aruduino MEGA

  UNOと比べて約3倍多くピンソケットを装備しており、メモリも大きい。MIDI開発の観点から言うと、ハードウェアシリアルに対応しているソケットを4対持っていることが最大の特徴である。

- Arduino Pro Mini

  私が最もよく使っているArduino。書き込み装置がボード上に存在しないため自分で用意する必要がある。実際の運用において書き込み装置は不要であるから、その分コストとサイズを抑えることができる。出力電圧が3.3Vのものが存在し、それを使う場合は3.3V用の仕様でハードウェアを設計することになる。

Arduinoはオープンソースであり、ハードウェアに関しても多くの互換品が出回っている。私は最初の1台だけ公式のArduino UNOを購入し、あとは全て互換品を使っている。初めてArduinoを勉強しようとする人は、AmazonなどでArduino初心者キットを手に入れるのが良いと思う。

#### 6.1.3 Arduino言語

Arduino言語はC/C++言語をベースにしている。本稿を読みすすめるのに必要なArduinoに特有の知識を列挙する。Arduino言語についての詳細は、本稿以外で勉強してほしい。

- Arduinoにおけるソースコードは「スケッチ」と呼ばれる。

- Arduino言語に`main( )`関数は無い。その代わり、Arduinoが起動したときに1度だけ呼ばれる`setup( )`関数と、起動している限り無限ループをする`loop( )`関数で構成されている。

- Arduinoボードには入出力用ピンが複数存在し、`setup( )`の中でそれらのピンを入力で使うのか、出力で使うのかを宣言する。

#### 6.1.4 Arduino始めの一歩　Lチカ

流石に外部サイトに投げっぱなしでは読者が興味を持たないと思ったので、本稿でも簡単に解説をする。Arduinoの雰囲気を感じ取ってもらいたい。

次はArduino言語におけるHello World的なスケッチであり、Blinkと呼ばれる。日本では「Lチカ」（LEDチカチカの略？）と呼ばれる。Arduino IDEのSample Sketchから見ることができる。

**ソース3: Lチカ**

```
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```

1行目から3行目までが`setup( )`関数であり、`LED_BUILTIN`[^97]というピンを`OUTPUT`で使う、と初期化している。これにより、`LED_BUILTIN`に対し電圧（オン、オフ）を出力できるようになった[^98]。

5行目から最後までが`loop( )`関数であり、`digitalWrite( )`関数と`delay( )`関数が並んでいる。`digitalWrite( )`関数は、出力に設定されているピンに対してHIGHまたはLOWの電圧をかける関数である。HIGHにした6行目でLEDが点灯し、LOWにした8行目でLEDが消灯する。`delay( )`関数は、引数（単位はミリ秒）の間待機するという関数である。今回は1000ミリ秒(\(=\)<!-- -->1秒)待機する。よって、このスケッチを実行すると、LEDが1秒おきに点灯と消灯を繰り返すことになる。

#### 6.1.5 Arduinoとシリアル通信

**シリアル通信**とは、HIGHまたはLOWの電圧レベルを時間的に連続に変化させることで、情報を送受信する通信である。MIDIがシリアル通信による送受信であるため、ここで簡単に説明する。

Arduino UNOはボードにシリアル通信用入出力ピンを装備しており、これを使うことで他の機器と通信できる。送信用のピンソケットにはTX、受信用のピンソケットにはRXと印刷されている。これらのシリアル通信用ピンを使ってシリアル通信する時、この通信を**HardwareSerial**と呼ぶ。なお、USBケーブルでパソコンと接続している場合、TX/RXを使わなくてもUSBを介してシリアル通信を行える。

これに対して、シリアル通信用ピンが何らかの理由で使えない時、**SoftwareSerial**ライブラリをインクルードすることで、他のピンをシリアル通信のために代用できる（SoftwareSerialは明示的に宣言しないと使用されない）。しかし、SoftwareSerialはコードによって通信するため、通信が終わるまでその先の処理ができない、割り込みされるとバグる、などの不安定要素がある。MIDIの送受信においては使い物にならないため、MIDI IN/OUTを2セット以上搭載したい場合は、Arduino MEGAなどのボードや、別なマイコンを検討する必要がある。

次のスケッチは、Arduino IDEのSample SketchのGraphである。

**ソース4: Graph**

```
void setup() {
  Serial.begin(9600);
}

void loop() {
  Serial.println(analogRead(A0));
  delay(2);
}
```

Arduino IDEには「シリアルモニタ」「シリアルプロッタ」という、Arduinoから送信されたシリアル通信のデータを表示する機能がある。このスケッチはそれらを用いてA0ピンの電位を表示する、というチュートリアルになっている。

シリアル通信をする時は、2行目のように`setup( )`内で`Serial.begin( )`する必要がある。`Serial.begin( )`の引数は通信速度であり、bpsで指定する。ただし、Arduino MIDI Library（後述）を使ってMIDIとしてシリアル通信する場合は、`Serial.begin( )`してはいけない。

`loop( )`内ではA0ピンの電位を`analogRead( )`関数で読んでいる[^99]。`analogRead( )`関数は、アナログ入力ピンへの入力電圧を、5V\(=\)<!-- -->1023、GND\(=\)<!-- -->0として、整数で返す関数である。これを、`Serial.println( )`に渡すことで、シリアル通信でその整数値（改行コードつき）を送信している。`delay(2)`は`analogRead( )`がデジタル値に変換するのにかかる時間を考慮して、安定化のために書いてある。

### 6.2 MIDI ソフトウェア設計 (Arduino MIDI Library)

MIDIの通信は、前述のシリアル通信で行われる。ArduinoでMIDIを簡単に送受信するためのライブラリがArduino MIDI Libraryである。インストールから基本的な使い方まで、Arduino MIDI Library の使い方で丁寧に解説されているため、それを熟読してほしい。

非常に簡単に解説すると、MIDIメッセージを読む機械を作りたければ、次のようにすれば良い。「おまじない」を唱えたあと、`setup( )`でハンドラを用意して、`loop( )`で`MIDI.read( )`すれば、用意したハンドラが勝手に呼び出されて、メッセージに対して応答できる。

### 6.3 MIDI ハードウェア設計

MIDIデータに関する処理はArduino MIDI Libraryでできるようになった。次にMIDIのハードウェアのことを考える。

Arduino UNOの場合、[MIDIシールド](https://www.switch-science.com/catalog/2492/)[^100]というものがあり、これをUNOの上に重ねるだけでMIDIを送受信できるようになる。ただ、MIDIシールドは値段が高いうえに大きいので、MIDIインターフェースを備えたデバイスを自分で設計できるようになっておくことは有用である。MIDIの規格書に設計は書いてあるが、本稿でも説明しておく。ただし、簡単にしか説明しないため、実際にハードを作るなら必ず規格を参照すること。

MIDI端子には5ピンのDIN（180\(^\circ\)）を用いる。送受信ともソケット（メス端子）を用い、送信側には「MIDI OUT」、受信側には「MIDI IN」と表記しなければならない。また、MIDIの送信側と受信側とでは回路が電気的に絶縁されており、信号はフォトカプラ（別名オプトアイソレーター）というものでやり取りされている。これはLEDと感光素子がセットになっているものであり、送信側の回路は受信側のLEDを駆動し、受信側の回路はLEDの光を信号として得る。

#### 6.3.1 MIDI OUT

<a id="figMIDIOUTstd"></a>
<figure markdown>
![MIDI OUTの規格。](images/MIDIOUTstd.png)
<figcaption>図29: MIDI OUTの規格<span class="citation" data-cites="規格"></span>。</figcaption>
</figure>

図<a href="#figMIDIOUTstd">29</a>は規格のオプションを取り外した最小構成の回路図である。送信側の電圧が3.3Vの場合と5Vの場合が規格として定められており、どちらを採用するかはArduinoボードの電圧による。Arduino UNOの場合は5Vなので、抵抗\(R_{\mathrm{A}}\)と\(R_{\mathrm{C}}\)はどちらも220\(\Omega\)を使う。3.3Vボードの場合は、\(R_{\mathrm{A}}=33\Omega\)、\(R_{\mathrm{C}}=10\Omega\)とする。

<a id="figMIDIOUT"></a>
<figure markdown>
![ボードが5Vの場合のMIDI OUT回路を真上から見た場合の実体配線図。なお、ボードが3.3Vのときは、3.3V側の抵抗を\(33\Omega\)にし、TX側の抵抗を\(10\Omega\)にする。実体配線図はPasSで描いた。](images/MIDIOUTshrink-min.png)
<figcaption>図30: ボードが5Vの場合のMIDI OUT回路を真上から見た場合の実体配線図。なお、ボードが3.3Vのときは、3.3V側の抵抗を\(33\Omega\)にし、TX側の抵抗を\(10\Omega\)にする。実体配線図はPasSで描いた。</figcaption>
</figure>

<a id="figMIDIOUTreal"></a>
<figure markdown>
![実際のMIDI OUT回路。Arduinoとはジャンパワイヤで接続する。3.3Vボードのため、抵抗は\(33\Omega\)と\(10\Omega\)である。](images/MIDIOUTreal.jpg)
<figcaption>図31: 実際のMIDI OUT回路。Arduinoとはジャンパワイヤで接続する。3.3Vボードのため、抵抗は\(33\Omega\)と\(10\Omega\)である。</figcaption>
</figure>

また、図<a href="#figMIDIOUT">30</a>はその実体配線図であり、図<a href="#figMIDIOUTreal">31</a>はそれを実際にはんだ付けしたものである。必要なものは2個の抵抗だけであり、非常に簡単な回路であるということがわかると思う。

#### 6.3.2 MIDI IN

<a id="figMIDIINstd"></a>
<figure markdown>
![MIDI INの規格。](images/MIDIINstd.png)
<figcaption>図32: MIDI INの規格<span class="citation" data-cites="規格"></span>。</figcaption>
</figure>

図<a href="#figMIDIINstd">32</a>はMIDI INの規格である[^101]。プルアップ抵抗\(R_{\mathrm{D}}\)とバイパスコンデンサ\(C_{\mathrm{A}}\)は採用するフォトカプラに依存する。

フォトカプラは5 mA以下で駆動でき、2 \(\mu\)s以下の立ち上がり・立ち下がり時間でなくてはならない。また、MIDI規格書に適合するフォトカプラの例が載っており、NJL-5127D、TLP513、PC-900V、PC-410(K)、PC-910(K)、HCPL-260L、HCPL-261A、HCPL-M600、QCPL-M605#500とされている。

ここでは、電子工作を始める人のために、フォトカプラを使った実際の回路を設計していく際の流れを確認していく。まずは、選択したフォトカプラのデータシートを見よう。例として、ここではTLP552を採用したことにする。「TLP552 データシート」などでデータシートを閲覧できる。

まずは最も重要な**絶対最大定格**から説明する。これは、このICを使う上で**最悪のケースでも絶対に一瞬も超過してはいけない値のこと**で、絶対最大定格の外側ではデバイスに損傷が出る。かならず絶対最大定格を守るように、余裕を持って設計する。

さて、設計のために1ページ目の内容を見ると、\(V_{\mathrm{CC}}\)\(=\)<!-- -->5 Vと書いてある。**つまりこのフォトカプラは5 Vで動作する**。また、内部回路図の注に、「8ピンと5ピンの間に、バイパス用のコンデンサ0.1 \(\mu\)Fをつける必要があります。」とある。このようなコンデンサを**パスコン**といい、ノイズ対策などのために付けることがある。なるべくICの電源に近いところに、高周波の性能が良いセラミックコンデンサをつける。

<a id="fig552"></a>
<figure markdown>
![TLP552のピン配線図。](images/TLP552_assign.png)
<figcaption>図33: TLP552のピン配線図。</figcaption>
</figure>

新しくICを導入する際は必ず**ピン接続図（ピンアサイン）**を確認しよう[^102]。データシートの1ページ目の図（右図<a href="#fig552">33</a>）を見ると、TLP552のそれぞれの足に異なる機能がついていることがわかる。また、MIDI INの回路図（図<a href="#figMIDIINstd">32</a>）と見比べると、TLP552の2、3ピンをMIDI信号入力のLEDとして使うべきであるということもわかる。よって、**TLP552の2ピンをMIDI INの4ピンに、TLP552の3ピンをMIDI INの5ピンにつなぐように配線すれば良い**。また出力側も、**6ピンが出力なので、これをArduinoのRXにつなげば良い**。7[^103]、8ピンは5 Vにつないで、5ピンはGNDにつなぐので、あとはプルアップ抵抗\(R_{\mathrm{D}}\)の値を決めれば、MIDI INは実装できる。

**プルアップ抵抗**とは、入力が「浮く」のを防ぐために、スイッチが切られている状態の入力を高電圧に保つための抵抗である。インターネットで調べればいくらでも解説は出てくるのでここでの解説は省略するが、適切なプルアップ抵抗の決め方だけ簡単に解説しておく。

プルアップ抵抗の値が低すぎると、スイッチが閉じられている時に流れる電流が増える。そうすると、トランジスタで発生する電圧降下が大きくなってしまって、スイッチが閉じられているのにArduinoが「LOW」だと判定できなくなってしまう。

逆にプルアップ抵抗が大きすぎると、Arduinoのインピーダンス（大きい）を無視できなくなってしまって、スイッチが開いていても、入力端子での分圧が低すぎて「HIGH」だと判定されなくなってしまう。

したがって、プルアップ抵抗は適切な値を決める必要がある。TLP552のデータシートではプルアップ抵抗は\(R_{\mathrm{L}}\)という記号で表されているので、それに注意してデータシートのグラフ\(V_{\mathrm{O}}-I_{\mathrm{F}}\)を読むと、**入力電流が十分に小さいところでも俊敏に応答する1 k\(\Omega\)から4 k\(\Omega\)の抵抗値が良い**ことがわかる。

<a id="figMIDIIN"></a>
<figure markdown>
![MIDI INの実体配線図。ICは高価で熱に弱いものが多い。そのため、ICは回路に直接はんだ付けせずに、ソケットだけを付ける。実体配線図においてはICがそのまま回路に乗っているが、実際にはんだ付けするのはソケットである。](images/MIDIINshrink-min.png)
<figcaption>図34: MIDI INの実体配線図。ICは高価で熱に弱いものが多い。そのため、ICは回路に直接はんだ付けせずに、ソケットだけを付ける。実体配線図においてはICがそのまま回路に乗っているが、実際にはんだ付けするのはソケットである。</figcaption>
</figure>

以上の内容を踏まえて、図<a href="#figMIDIIN">34</a>でTLP552をフォトカプラとして採用したMIDI INの回路の実体配線図の例を示す。他のフォトカプラを使う場合、ピンアサインが異なったり、推奨されるパスコンの値やプルアップ抵抗の値が異なることがある。また、Arduinoによってはフォトカプラを3.3Vで動かす必要も出てくる。必ずデータシートを確認して、適切な設計をしよう。

### 6.4 電子電気回路部品の紹介

MIDIデバイスを作る上で便利な電子回路部品のうち、特に使用頻度が高いものについて、ごく簡単に解説する。

**抵抗**  
 

多くの用途があるが、例えば、流れる電流に応じて電圧降下を生んだり、電流を減らしたりするのに使う。発熱するため、種類によって決まる抵抗の容量（ワット数）を超えないように気をつける。

**可変抵抗**  
 

抵抗の一種で、抵抗値が範囲内で自由に設定できる。Arduinoでは`analogRead( )`すれば電圧を細かく読めるため、可変抵抗で分圧することで連続値を得られる。ボリュームノブや、フェーダーなどに使うことができるほか、圧力センサも可変抵抗であるため、ブレスコントローラも作ることができる。また、エクスプレッションペダルも可変抵抗である。

**ダイオード**  
 

主に、電流の流れる方向を1方向に制限するのに使う。順方向電圧ぶん電圧降下することに注意。

**LED**  
 

電流が流れると光る。ダイオードなので、向きがある。およそ2V程度の電圧降下が生じる。電流制限のための抵抗を直列に接続して、電流と光り方を制御する。

**タクトスイッチ**  
 

押している間、電流が流れる。プルアップ抵抗と組み合わせて`digitalRead( )`をすれば、押されているかどうかをArduinoで検知できる。Arduinoで使う場合、`pinMode( )`で`INPUT_PULLUP`とすることで、プルアップ抵抗を自分で用意しなくとも、Arduinoのマイコン内部のものを利用できて便利である。チャタリング[^104]が起きたときに誤作動しないように、シュミットトリガ回路などを組むか、スケッチの側で調整する必要がある。チャタリング防止について、例えばなどが参考になる。

**LCDモジュール**  
 

いわゆる1602系などの液晶ディスプレイ。ArduinoのLiquidCrystalライブラリを使えば、非常に簡単に文字などを出力できる。

**トランジスタ**  
 

微弱な電流を流すことで、大きな電流を制御できる。`digitalWrite(HIGH)`で流せる電流値はごくごくわずかなので、大きな電流が必要なときはトランジスタを利用する。

**リレー**  
 

電流を流すことで、別な回路のスイッチを入れたり切ったりできる。Arduinoでは大きすぎて出力できないような電力の制御や、回路を能動的に「切る」必要があるとき[^105]などに用いる。ただし、リレーの動作にもそこそこの電流が必要なため、**リレードライブ回路**というものを組む必要がある。また、リレー動作にはコイルが用いられているため、大きな逆起電力が生じる。これを吸収するためのダイオードを入れることに注意する。

### 6.5 フォン端子とその他のインターフェース

#### 6.5.1 フォン端子

<a id="figPhone"></a>
<figure markdown>
![TSフォンとTRSフォンの概略図。](images/phone.png)
<figcaption>図35: TSフォンとTRSフォンの概略図。</figcaption>
</figure>

MIDIデバイスのインターフェースとして電子楽器用のコントローラを使うことが多いため、ここでフォン端子を紹介する。**フォン端子**は主にアナログオーディオの伝送に使われるが、電子楽器の拡張インターフェースの端子としても使われる。図<a href="#figPhone">35</a>にフォン端子の概略図を示す。

フォン端子には絶縁体に区切られているいくつかの領域が存在している。この領域が2つのときは、それぞれチップ、スリーブと呼んで、端子を**TSフォン**と呼ぶ。領域が3つあるときは、真ん中の領域をリングと呼んで、端子を**TRSフォン**と呼ぶ。TSフォンを2極、TRSフォンを3極ということもある。イヤホンなどでオーディオを（アンバランスに）接続する場合、モノラルのものは2極、ステレオのものは3極になっていることが多い。ちなみに、マイク付きステレオイヤホンなど、コントローラーを拡張すると4極以上になることもある。

#### 6.5.2 その他のインターフェース

ここでは、電子楽器用のインターフェースを紹介する。

**フットスイッチ**  
 

足で操作するスイッチで、ヤマハFC5やFC4Aなどがある。2極のものは回路的にはただのスイッチであるため、通常のタクトスイッチと同様に回路を設計すれば良い。ただし、メーカーによって極性[^106]が異なるため、事前に調べておくか、メーカーを固定してしまうのが良い。フットスイッチによっては踏む強さを感知できるものもある[^107]。その場合は3極になり、ただのスイッチではなく可変抵抗になる。

**エクスプレッションペダル**  
 

エレクトーンのものと同じように、足で操作する。普通は音量操作で用いるが、エフェクターの値をダイナミックに変更するために使うこともある。プラグは3極で、回路は可変抵抗。



99 ヤマハ ELS-02C 仕様[^108]<https://jp.yamaha.com/products/musical_instruments/keyboards/electone/els-02c/specs.html#product-tabs> MIDI 入門<https://jp.yamaha.com/files/download/other_assets/6/315426/midi_basics_ja_v10a.pdf> MIDI1.0 規格書 <http://amei.or.jp/midistandardcommittee/MIDIspcj.html> ELS-02/ELS-02C/ELS-02X MIDIリファレンス <https://jp.yamaha.com/files/download/other_assets/7/331457/els02_ja_mr_a0.pdf> 藤本健の “DTMステーション” 94年にヤマハが宣戦布告。XG規格とMU80でDTM全面戦争勃発 <https://www.dtmstation.com/archives/51957752.html> ASCII.jp ローランドとヤマハ、MIDIデータの互換性向上で相互協力 <https://ascii.jp/elem/000/000/319/319916/> General MIDI -Wikipedia <https://ja.wikipedia.org/wiki/General_MIDI> 偏ったDTM用語辞典 General MIDIとは<https://www.g200kg.com/jp/docs/dic/generalmidi.html> コントロールチェンジ一覧表 <http://quelque.sakura.ne.jp/midi_cc.html> わくわくのわくみん <https://wakmin.blog.fc2.com/blog-entry-11.html> XG仕様書 <https://jp.yamaha.com/files/download/other_assets/0/321740/xg_v135_j.pdf> Dr.青山のXG解体新書 <https://jp.yamaha.com/files/download/other_assets/9/321739/read_aoyama.pdf> XG楽曲データ製作の指針 <https://jp.yamaha.com/files/download/other_assets/6/321756/xgsongdata.pdf> CSP-170/CSP-150 データリスト <https://jp.yamaha.com/files/download/other_assets/3/1101213/csp170_ja_dl_a0.pdf> スタイル入門講座 <http://els01stylefile.music.coocan.jp/> Peter Wierzba Style Files – Description <http://www.wierzba.homepage.t-online.de/stylefiles.htm> YAMAHA Keyboard – style CASM Format <http://www.jososoft.dk/yamaha/articles/style2_2.htm> ELA-1 Data List <https://my.yamaha.com/files/download/other_assets/8/1590748/ela1_en_zh_dl_a0.pdf> ヤマハ PSR-SX600 Refernce Manual <https://jp.yamaha.com/files/download/other_assets/0/1346910/psrsx600_ja_rm_b0.pdf> All that I know about Electone files <http://serge45.free.fr/electone/texte.htm#b00evt> ヤマハ クラビノーバ CVP-109/107/105 取扱説明書 <https://jp.yamaha.com/files/download/other_assets/4/314934/CVP109J1.PDF> ELECTONE STAGEA ELS-02 ELS-02C ELS-02X 取扱説明書 <https://jp.yamaha.com/files/download/other_assets/0/803680/els02_ja_om_g0.pdf> 初心者になるための耳コピMIDI講座 <http://mimikopi.nomaki.jp/> STAGEAとPC編曲の連携 <https://kodack64.github.io/sound/manual/index.html> Arduinoのすすめ <https://n.mtng.org/ele/arduino/> Arduino 日本語リファレンス <http://www.musashinodenpa.com/arduino/ref/> Arduino MIDI Libraryの使い方 <https://qiita.com/yudai220/items/3bde9461f282d56d1ac2> Electone \(\times\) MIDI \(\times\) Arduino <https://qiita.com/yudai220/items/b0b3dc6a8293780d5be2> MIDI 1.0 電気的仕様改訂 <http://amei.or.jp/midistandardcommittee/Recommended_Practice/ca33-j.pdf> TLP552 データシート <https://toshiba.semicon-storage.com/jp/semiconductor/product/isolators-solid-state-relays/detail.TLP552.html> jumbleat Arduinoのスケッチだけでスイッチのチャタリングを回避する <https://jumbleat.com/2016/08/19/switch_without_chatter/> USB MIDI Breath Controller – Hackaday.io <https://hackaday.io/project/161678-usb-midi-breath-controller>

[^96]: <https://www.arduino.cc/en/software>

[^97]: Arduinoボードには始めからLEDがインストールされていることが多い。UNOの場合は13番ピンについている。よってUNOにおいて`LED_BUILTIN`は13番ピンのことである。

[^98]: なお、初期化しなかった他のピンはデフォルトでINPUTとして扱われる。

[^99]: `setup( )`内でA0ピンを`pinMode(A0, INPUT)`しなくても良いのは、pinModeを指定しない場合のデフォルトがINPUTだからである。

[^100]: <https://www.switch-science.com/catalog/2492/>

[^101]: 元の規格ではフォトカプラ側のパスコンが省略されていたため、図<a href="#figMIDIINstd">32</a>では省略せずに描いた。

[^102]: TLP552のようなICパッケージのピンは、丸印があるところを1番ピンとして、そこから反時計回りに順番に2番、3番……とピンを識別する。ICによっては、丸印ではなく、ICの上方向（12時の方向）に切り欠きがあって、そこから反時計回りに1番、2番……とすることもある。

[^103]: TLP552の7ピンは**イネーブル**で、ここにイネーブル電圧より高い電圧を印加しないと、このICは動かない。

[^104]: チャタリングとは、物理的な衝撃によってオンとオフを高速で行き来してしまう現象のことである。

[^105]: 回路を切ることに直接の意味があるのは、たとえば、Arduinoでフットスイッチの動作を模倣するとき。フットスイッチはただのスイッチなので、「踏む・踏まない」を回路が繋がっているか、切れているかで判断している。

[^106]: 踏んでいないときにONなのか、OFFなのか、という違い。ノーマルオープン、ノーマルクローズ、と呼ばれる。製品によっては極性切り替えスイッチがついていることもある。

[^107]: ハーフペダル対応、と書いてあるフットスイッチ・フットペダルがそれである。

[^108]: ヤマハホームページや、取扱説明書のリンクは度々切れることがある。万が一リンク切れを起こしている場合は、自分で検索をかけてアクセスすること。

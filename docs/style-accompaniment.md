# スタイルファイルの作り方（アカンパニメント）

## 目次

- [5 スタイルファイルの作り方（アカンパニメント）*](#5)
  - [5.1 CasmEditの導入](#51-casmedit)
  - [5.2 Ctabで設定できるパラメータ](#52-ctab)
    - [5.2.1 入力チャンネル・出力チャンネル](#521)
    - [5.2.2 Source Chord Root / Type (C.R. / C.T.)](#522-source-chord-root-type-cr-ct)
    - [5.2.3 NTR](#523-ntr)
    - [5.2.4 NTT](#524-ntt)
    - [5.2.5 Highest Key (H.K.)](#525-highest-key-hk)
    - [5.2.6 Low Limit / High Limit (L.L. / H.L.)](#526-low-limit-high-limit-ll-hl)
    - [5.2.7 RTR](#527-rtr)
    - [5.2.8 Auto Start](#528-auto-start)
    - [5.2.9 Note Mute (NMute) / Chord Mute (CMute)](#529-note-mute-nmute-chord-mute-cmute)
    - [5.2.10 Editable Bit](#5210-editable-bit)
  - [5.3 アカンパニメントを含むスタイルファイルの作り方](#53)
    - [5.3.1 アカンパニメントパートのMIDIセクションの打ち込み](#531-midi)
    - [5.3.2 CASMセクションの作成と編集](#532-casm)
    - [5.3.3 CASMセクションの保存とバックアップ](#533-casm)
- [参考文献](#_3)

---

## 5 スタイルファイルの作り方（アカンパニメント）*

前の章では、メイン・アドドラムをDominoで打ち込む方法を解説しました。多くのアレンジでは、前の章の内容で十分だと考えています。更に「強い」アレンジを志す人は、自分でアカンパニメントを編集したいと考えたことがあるでしょう。そこでこの章では、アカンパニメントをスタイルファイルに入れる方法を解説します。アカンパニメントとは、「プレイヤーが演奏しているコードを検出して、伴奏パターンを変更する」機能です[^80][^81][^82]。

アカンパニメントでは、演奏されているコードに対応して、打ち込んでおいたMIDIの発音内容が変わります。この「MIDIのリアルタイム読み替え」にはルールがあります。そのルールを記述したものが、**Channel Table(Ctab)**です。また、Ctabが書かれているスタイルファイルの部分を**CASMセクション**と呼びます。図<a href="#figcasmoverall">23</a>は、MIDIセクションとCASMセクションがどのように関わっているかを示した概念図です。スタイルでは、打ち込んだMIDIがそのまま再生されるわけではありません。必ずCASMセクションのCtabを通り、その命令と演奏内容に従って音が読み替えられて再生されます。

<a id="figcasmoverall"></a>
<figure markdown>
![CtabとCASMセクションの理解のための概念図。この図のCtabに書かれている様々なルールは一例である。](images/CASM_overall.png)
<figcaption>図23: CtabとCASMセクションの理解のための概念図。この図のCtabに書かれている様々なルールは一例である。</figcaption>
</figure>

実は、前の章で解説したメイン・アドドラムも例外ではありません。Ch.9とCh.10に打ち込まれたドラムは、メイン・アドドラムとして読み込まれて再生されます。その際に使われるのが、デフォルトのCASMセクションです。このCASMセクションは、エレクトーンが自動で補完します。中には「Ch.9, 10は音高の読み替えをしない」というCtabが書かれています。スタイルのMIDIセクションは、CASMセクションなしに再生することはできません。

さて、メイン・アドドラムは、打ち込んだ内容がそのまま再生されれば十分でした。そのため、デフォルトのCASMセクションで十分でした。しかし、音高の読み替えが必要なパートを入れるには、自分でCASMセクションを書く必要があります。そこで**この章では、読者がアカンパニメントによる自動伴奏を実現できるようになることを目標にします**。**そのために、Ctabの理解と、CASMセクションを自分で記述する方法を解説します**[^83]。なお、メイン・アドドラムの編集方法は、前の章まででほとんど解説し終えています。そのため、この章ではアカンパニメントを主に取り扱います。

### 5.1 CasmEditの導入

CASMセクションを編集するソフトウェアは、複数存在するようです。本稿では、エレクトーンのスタイルファイルを取り扱える**CasmEdit**を使用します。[CasmEditの公式サイト](https://www.mnppsaturn.ru/osenenko/Main_eng.htm)[^84]からダウンロードできます[^85]。具体的な使い方は、後に解説します。

### 5.2 Ctabで設定できるパラメータ

Ctabの音高変換の仕組みを理解せずに、正しく再生できるアカンパニメントを作るのは難しいです。そのため、アカンパニメントのMIDIセクションを打ち込む前に、まずはCtabの命令を説明します。この節の解説を終えた後、具体的なスタイルファイルの作成方法の解説を行います。**初めてアカンパニメントの自作に挑戦する人には、難しいかもしれません。その場合はこの節を一旦飛ばして、次の「作り方」から読むと良いです。必要になったら、適宜この節に戻ってくれば良いです**。なお、スタイルクリエーター搭載楽器の取扱説明書には、公式のCtabの解説があります。そちらも合わせて参照すると良いです。Ctabの各パラメータには、様々な呼び方があります。本稿では、見出し語としてCasmEditの呼称を採用します。

#### 5.2.1 入力チャンネル・出力チャンネル

<a id="styleoutch"></a>

**表6: 出力チャンネル一覧。**

| チャンネル |    パート    |
|:----------:|:------------:|
|    Ch.9    |  アドドラム  |
|   Ch.10    | メインドラム |
|   Ch.11    |    ベース    |
|   Ch.12    |   コード1    |
|   Ch.13    |   コード2    |
|   Ch.14    |    パッド    |
|   Ch.15    |  フレーズ1   |
|   Ch.16    |  フレーズ2   |


エレクトーンのスタイルで使用できるセクションパートは、全部で8つです。メインドラム、アドドラム、ベース、コード1/2、パッド、フレーズ1/2です。しかし、MIDIセクションで取り扱えるチャンネルは8つではなく、最大16まで使用できます[【17-6】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1706a.htm)。スタイルは、**最大16チャンネル分のMIDIデータを8パートに合流させて再生しています**。MIDIセクションで記述する最大16のチャンネルを、**入力チャンネル**と呼びます。スタイルの再生に使う8つのチャンネルを、**出力チャンネル**と呼びます。出力チャンネルの8つと、それぞれで再生されるセクションパートを表<a href="#styleoutch">6</a>に示します。

この仕様により、特定のコードのときだけ違うパターンを再生できます。パターンは、違う楽器にすることもできます[^86]。ピアノの左手相当と右手相当のノートを別チャンネルで編集し、1パートで再生することもできます。入力チャンネルが複雑な具体例として、エレクトーンの内蔵スタイルである「アンプラグド1」などがあります。コード1の1出力に13チャンネル分のデータが入力されています[【17-8】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1708a.htm)。

ちなみに、コード1/2、パッド、フレーズ1/2は、名前は違うものの機能は同じだと思われます[^87]。この5つのパートは、どれを使っても同じ効果が得られます。自分のアレンジに最も適した名前のパートを使っても良いです。雑にコード1から順番にアカンパニメントを埋めていっても良いです。ただし、「ベース」のCh.11は、ELボイスである足鍵盤ボイスで発音されるため、注意してください。

CasmEditでは、入力チャンネルは「Tr」と書かれています。出力チャンネルは「Ch」や「MIDI Chan」と書かれています。

#### 5.2.2 Source Chord Root / Type (C.R. / C.T.)

MIDIセクションで記述したパターンの基準となるコードを指定します[【16-23】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1623.htm)。Chord Root(C.R.)でコードのルートを指定します。Chord Type(C.T.)でタイプを指定します。デフォルトのCASMセクションの場合は［C.R.\(=\)C］、［C.T.\(=\)Maj7］となっています。すなわち、デフォルトでは基準のコードが\(\textrm{C}_{\textrm{M7}}\)と指定されています。

ほとんどの場合、C.R. / C.T.はデフォルトの\(\textrm{C}_{\textrm{M7}}\)で事足ります。**C.R. / C.T.は変更せず、フレーズは\(\textrm{C}_{\textrm{M7}}\)のときに正しく鳴るように打ち込む**と良いでしょう。もちろん、C.R. / C.T.を変更し、フレーズをそのコード基準に書いても構いません。

指定できるコードタイプと、推奨ノートの一覧を図<a href="#figChordtype">24</a>に示します。

<a id="figChordtype"></a>
<figure markdown>
![C.R.=Cのときのコードタイプと推奨ノート一覧。](images/ChordType.png)
<figcaption>図24: C.R.<span class="math inline">=</span>Cのときのコードタイプと推奨ノート一覧<span class="citation" data-cites="PSR"></span>。</figcaption>
</figure>

#### 5.2.3 NTR

**NTR**とは<u>N</u>ote <u>T</u>ransposition <u>R</u>uleのことです。音高変換の際に、転回形を用いるかどうかを指定します。Root TransとRoot Fixedから選びます。

**Root Trans**  
 

図<a href="#figRTRF">25</a>左のように、音高変換の際に転回しないで、元のパターンの音程を保とうとします。普通、メロディラインがあるパートにRoot Transを設定します。

**Root Fixed**  
 

図<a href="#figRTRF">25</a>右のように、音高変換の際にできるだけ元の音域から離れないように、転回形を用います。普通、コードパートにRoot Fixedを設定します。また、ドラムパートもRoot Fixedを設定します。

<a id="figRTRF"></a>
<figure markdown>
![Root TransとRoot Fixedの違い。より引用。](images/RTRF.png)
<figcaption>図25: Root TransとRoot Fixedの違い。<span class="citation" data-cites="PSR"></span>より引用。</figcaption>
</figure>

#### 5.2.4 NTT

**NTT**とは<u>N</u>ote <u>T</u>ransposition <u>T</u>ableのことです。検出したコードタイプに応じて、MIDIセクションのデータをどのように音高変換するかを指定します[【16-26】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1626.htm)。**CasmEditの「NTT」または「Cntt」という欄で指定します**[^88][^89]。通常のパートであれば、「NTT」欄で指定できます。特殊なスケールに沿った音高変換やベースオンコード的な音高変換には、「Cntt」欄で指定します[^90][【15-31】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1531.htm)。以下にNTTとCnttのオプションを解説します。

**BYPASS**  
 

［NTR\(=\)Root Fixed］ならば、一切の音高変換を行いません。メインドラム・アドドラムなどに適しています[^91]。効果音的に使いたい楽器に対してもBypassを指定することがあります[^92]。［NTR\(=\)Root Trans］ならば、ルート音だけ音高変換を行います。

**MELODY**  
 

メロディライン向けの音高変換を行います。和音には適さないことが多いです。メロディ的なフレーズや、ベースに適しています。

**CHORD**  
 

和音向けの音高変換を行います。

**BASS**  
 

ベース向けの音高変換を行います。CnttでのBass On付きの「MELODY + Bass」と同じ[【16-26】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1626.htm)。公式では、［NTT\(=\)BASS］は使いません。［NTT\(=\)未指定］かつ［Cntt\(=\)Bass OnのMELODY + Bass］とします。

**その他のスケール**  
 

主にメジャーコード・マイナーコードの判定のみ行い、各スケールに合うように音高変換を行います。対象は、メジャーコード・マイナーコードのみが演奏されるセクションパターンです。主にイントロ・エンディングで用います。詳しくは参照してください。

#### 5.2.5 Highest Key (H.K.)

H.K.より高い音をルートに持つ和音が演奏されると、和音全てを1オクターブ下げて再生します（図<a href="#fighighkey">26</a>）。**H.K.は［NTR\(=\)Root Trans］のときのみ有効になります**。

<a id="fighighkey"></a>
<figure markdown>
![Highest Keyの機能説明。](images/highkey.png)
<figcaption>図26: Highest Keyの機能説明<span class="citation" data-cites="PSR"></span>。</figcaption>
</figure>

#### 5.2.6 Low Limit / High Limit (L.L. / H.L.)

最終的な発音に対する音高の限界を指定します。NTT、NTR、H.K.による音高変換の後のノートが対象です。Limitよりも外側の音が存在した場合、Limit以内に入るようオクターブを変えます[【16-72】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1672.htm)。

#### 5.2.7 RTR

**RTR**とは<u>R</u>e<u>T</u>rigger <u>R</u>uleのことです。再生中に判定コードが変わった場合の処理を指定します[【16-74】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1674.htm)。演奏感に直結する重要なパラメータです。次の5種類があります。

**Stop**  
 

発音中の音を止めて、次のノートオンを待ちます。

**Pitch Shift**  
 

発音中の音にピッチベンドをかけて、新しいコードにします。

**Pitch Shift To Root**  
 

発音中の音にピッチベンドをかけて、新しいコードのルート音にします。

**Retrigger**  
 

発音中の音を止めて、新しいコードの音で再発音します。

**Retrigger To Root**  
 

発音中の音を止めて、新しいコードのルート音で再発音します。

エレクトーンの場合、カスタムA.B.C.でベースを弾き直すと、最初の1音は弾いたノートが演奏されます。そのため、ベースがTo Rootかどうかは関係ありません。しかし、カスタムA.B.C.以外のオートベースコードにも対応する必要があります。そのため、ベースはRTR\(=\)Pitch Shift To Rootにするのが良いです。

#### 5.2.8 Auto Start

Auto Startが有効のパートはリズム再生と同時に自動で再生されます。エレクトーンでは、メイン・アドドラムはどのように設定してもAuto Startで再生されます。それ以外のパートにAuto Startは設定できない[^93]ため、設定の必要はありません。

#### 5.2.9 Note Mute (NMute) / Chord Mute (CMute)

Muteは、特定のコードが判定されたときにチャンネルをミュートするために用います。逆に、特定のコードのときだけ再生する場合にも用います。特定のコードタイプで音の濁りが生じるのを防ぐために使います。多くの場合は設定の必要はないでしょう。しかし、脚注[^94]で示すように、ミュートを駆使して面白いスタイルを作ることもできます。

#### 5.2.10 Editable Bit

本体で編集可能かを決めるフラグです。設定の必要はありません。

### 5.3 アカンパニメントを含むスタイルファイルの作り方

いよいよ、アカンパニメントを含むスタイルファイルを作っていきましょう。まずは、前の章と同様にMIDIセクションの記述から始めます。メイン・アドドラムは前の章で解説した方法で準備し、それ以外のセクションパートについて解説をします。

#### 5.3.1 アカンパニメントパートのMIDIセクションの打ち込み

アカンパニメントパートの作り方は、基本的にドラムパートと同じです。前の章と同じように、Dominoで新規プロジェクトを作成し、拍子の設定を行います。1小節目をセットアップ小節として使います。`Main A`マーカーをつけた2小節目から、ノートを打ち込んでいきます。`Main A`の後は、次のマーカーを挿入します。MIDIセクションの終わりであれば、End of Trackを挿入します。終わった後は、format 0のSMFを書き出して、拡張子を「.mid」から「.sty」に変更します。

ドラムパートと異なるのは、**音高変換される前提でノートを打ち込む**という点です。復習ですが、CtabのC.R.とC.T.で、MIDIセクションのキーが決まります。具体的な音高変換のルールは、NTR、NTT、H.K.、Limitで決まります。C.R.とC.T.では\(\textrm{C}_{\textrm{M7}}\)を指定することが多いです。MIDIセクションは\(\textrm{C}_{\textrm{M7}}\)の構成音で書くと良いでしょう。

##### 5.3.1.1 アカンパニメントパートのMIDIセクションの注意点

 

- ベースパートのアカンパニメントを書く際は、様々な点に注意する必要があります。まず、**エレクトーンで再生するベースパートは、足鍵盤ボイスで再生します。そのため、プログラムチェンジを使うことができません**。XGボイスのベースを使いたい場合は、他のセクションパートかXGサポートに入れます。また、**アカンパニメントのベースパートは、1オクターブ上で再生されてしまいます**。**そのため、オクターブを下げて保存する必要があります**[【16-12】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1612.htm)。ベースのフレーズを制御するのも、簡単なことではありません。特にカスタムA.B.C.は、L.K.とセットでコードを判定します。そのため、意図したフレーズにならないことが多いです。そのため、ベースパートのノートは、ルートと5度ぐらいにとどめておきます。アカンパニメントでは発音と休符の補助をさせます。フレーズは、自分の足で演奏することをおすすめします。

- XGボイスにバリエーションエフェクトを指定したい場合は、次のようになります。**スタイルのバリエーションエフェクトは、システムエフェクトで固定されています。****そのため、図<a href="../midi-and-xg/#figvariation">11</a>の(a)のようにかけます**。リズムでエフェクトを使用しているなら、それと同じエフェクトしかアカンパニメントにかけられません。

- セクションパターンのイントロとエンディングの再生中は、下鍵盤ボイスの発音が禁止されます。また、鍵盤で押さえているコードは、イントロ・エンディングの再生中は変更されない前提で作ります。イントロ・エンディングを作ろうと思っている方は、覚えておくと良いでしょう。

#### 5.3.2 CASMセクションの作成と編集

<a id="figCasmCreate"></a>
<figure markdown>
![CasmEditの最初のウィンドウ。スタイルファイルを開いた後の画面。メニューバーの「Create CASM Section」でCASMセクションを作ることができる。CASMセクションがある場合は、右上の「CASM」ボタンで次のウィンドウに遷移できる。](images/CasmCreate.png)
<figcaption>図27: CasmEditの最初のウィンドウ。スタイルファイルを開いた後の画面。メニューバーの「Create CASM Section」でCASMセクションを作ることができる。CASMセクションがある場合は、右上の「CASM」ボタンで次のウィンドウに遷移できる。</figcaption>
</figure>

いよいよCASMセクションの具体的な編集方法の解説に移ります。まず、Dominoで書き出したSMF（拡張子は「.sty」）をCasmEditで開きます。ドラッグアンドドロップで構いません。そうすると、そのSMFのMIDIイベントのリストが表示されます。ちなみに、この画面では、Dominoのイベントリストと同じようにMIDIデータの直打ちができます。ヤマハのスタイル楽器に特化したエディットが可能です。ですが、本稿ではこのエディタは使用せず、CASMセクションの編集のみを行います。

CASMセクションの編集を行うには、当然ながら、ファイルにCASMセクションが存在しないといけません。しかし、Dominoで作成されたSMFには、CASMセクションがありません。まず、CasmEditでデフォルトのCASMセクションをファイルに結合する必要があります。メニューバーの「Create」\(\rightarrow\)「Create CASM Section F4」を選択します。新しく現れたウィンドウの「Create CASM」ボタンを押すと、CASMセクションが作られます。同時に、CASM編集のウィンドウ「CASM Editor...」が現れます。なお、このウィンドウを誤って消してしまった場合でも、呼び出し直すことができます。最初のウィンドウ上部にある「CASM」ボタンを押してください（図<a href="#figCasmCreate">27</a>）。

さて、CASMセクション編集ウィンドウの解説をします。CASMセクション編集ウィンドウでは、Ctabを編集できます。ウィンドウ下半分のリストで、「Section」はセクションパターンを示します。「Tr」は入力チャンネルを示しています。「Name」は英字8文字まででつけることができますが、編集しないほうが無難です。「Section」「Tr」「Name」の3つを見て、編集すべきCtabを特定します。そのCtabをクリックすれば、編集を開始できます。

編集すべきCtabをクリックして選択状態にすれば、ウィンドウ上半分でパラメータを編集できます。また、ウィンドウ下半分のリストの該当する部分をダブルクリックすることでも編集可能です。特にCnttの設定では、番号で指定するのは実質的に不可能です[^95]。リストのCntt欄をダブルクリックして指定します（図<a href="#figCasmEdit">28</a>）。

<a id="figCasmEdit"></a>
<figure markdown>
![CASMセクション編集ウィンドウ。Ctabを選択してから、図の点線囲み部分でパラメータを指定します。または、Ctabのリストの該当部分を直接ダブルクリックしても編集できます。](images/CasmEdit.png)
<figcaption>図28: CASMセクション編集ウィンドウ。Ctabを選択してから、図の点線囲み部分でパラメータを指定します。または、Ctabのリストの該当部分を直接ダブルクリックしても編集できます。</figcaption>
</figure>

#### 5.3.3 CASMセクションの保存とバックアップ

全てのCtabについて適切な編集が終わったら、CASMセクションを保存しましょう。「CASM Editor...」のメニューバーを開きます。「File」\(\rightarrow\)「Save (F2)」\(\rightarrow\)「OK」を選択します。これで、**このCASMセクションが編集中のスタイルファイルに保存されます**。まだこの段階では**スタイルファイル自体の保存はされていないということに十分注意してください**。CASMセクションの保存が終わったら、「CASM Editor...」のウィンドウを閉じます。MIDIイベントが並んだ最初のウィンドウで、**もう一度**メニューバーを開きます。「File」\(\rightarrow\)「Save as ...(F2)」\(\rightarrow\)「Yamaha styles(\*.sty)で保存」を選択します。これで、ようやくスタイルファイルが保存されます。後は、前の章と同様にエレクトーンで読み込んで、ユーザーリズムとして保存します。

ちなみに、CasmEditは、CASMセクションをスタイルファイルから切り出して保存できます。DominoなどでMIDIセクションを編集すると、CASMセクションは捨てられてしまいます。その場合でも、バックアップしておいた編集前のCASMセクションを結合すれば、Ctabを復元できます。

CASMセクションをバックアップするには、編集ウィンドウのメニューバーを開きます。「File」\(\rightarrow\)「Save as ...(F2)」\(\rightarrow\)「保存」を選択します。次のウィンドウで「OK」を押せば良いです。

バックアップしたCASMセクションを結合するには、編集ウィンドウで「File」を開きます。「Open...(F3)」\(\rightarrow\)（csmファイルの選択）\(\rightarrow\)「開く」\(\rightarrow\)「Yes２回」で読み込むことができます。



[^80]: 「アカンパニメント」という用語は混乱しています。本来的には、「コード1/2」「パッド」「フレーズ1/2」の5つを指す用語です。しかし、プレイヤーの多くは、ベースの自動伴奏（オートベース）も「アカンパニメント」と理解しています。そのため、本稿では**ベースの自動演奏も、アカンパニメントと呼ぶことにします**。

[^81]: なお、オートベースコード（A.B.C.）は、コード判定方式とオートベースの有無を指定するモードです。全部で4種類あります。 **シングルフィンガー**は、下鍵盤を1-3音押さえるだけでコードを判定します。ベースの自動演奏をします。 **フィンガードコード**は、下鍵盤のみでコードの判定を行います。ベースの自動演奏をします。 **カスタムA.B.C.**は、下鍵盤と足鍵盤の両方でコードを判定します。ベースの自動演奏をします。 **A.B.C.なし**は、下鍵盤のみでコードの判定を行います。ベースの自動演奏をしません。

[^82]: 取扱説明書によると、**ロワーリズミック**もアカンパニメントの一種です。しかし、ロワーリズミックは**スタイルファイルフォーマットではありません**。そのため、Ctabによる指定ができない上に、コードの判定もしません。そのため、本稿では踏み入った解説を行いません。ちなみに、DominoなどのMIDIシーケンサーでロワーリズミックパターンを作りたい場合を考えます。コードパートに、ドなどの単音をロワーリズミックの音価で打ち込んでおきます。それをエレクトーンに読み込んでしまえば良いです。ただしこのとき、打ち込んだ単音は、スタイルとしてのコードで打ち込まれています。そのため、エレクトーンでどのように演奏しても、単音としてしか鳴りません。これをロワーリズミックにするため、リズムパターンプログラム上でコードパートを少しだけ編集します。たとえば、あるノートの音価を1 Tickだけ縮めます。そうしてから保存すれば、ロワーリズミックとして保存されます[【19-9】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1909.htm)。

[^83]: 公式の資料を読めばわかることです。実は、この章で説明することのほとんどは、公式の資料に解説があります。この章は、スタイルファイルの作り方の解説をしている章です。しかし実際のところは、「スタイル」の解説をしているに過ぎません。

[^84]: <https://www.mnppsaturn.ru/osenenko/Main_eng.htm>

[^85]: CasmEditのホームページは、以前はもっと内容があったと記憶しています。しかし、2023年現在はソフトウェアが置かれているだけです。無くなってしまわないか不安です。

[^86]: 1つのパートで同時に鳴らせる楽器（プログラムチェンジコマンド）は、当然1種類だけです。例えば、コード1でピアノとストリングスとブラスを同時に鳴らすことはできません[【17-9】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1709a.htm)。1つの出力チャンネルで、同時に2以上の楽器を鳴らすことはできません。同時でなければ、複数の楽器を1つの出力チャンネルに通すことができます。

[^87]: 公式では、それぞれのパートは次のように説明されている。コード1/2：「コード伴奏を担当する、ピアノやギターなどの演奏を再生する」。パッド：「ストリングスやオルガンなどの演奏を再生する」。フレーズ1/2：「アルペジオや、パンチの効いたブラスフレーズなどを再生する。アカンパニメントの中でひときわ華やかなパート」

[^88]: エレクトーンを含む新しい電子楽器では、CtabのほかにCnttが追加されました。これにより、Ctab内のNTTよりも多彩なオプションを選べるように拡張されました。なお、Cnttに対応している楽器ではNTTの命令をCnttで上書きします。

[^89]: なお、エレクトーン内蔵のスタイルでは、次のいずれかであるらしいです。「NTT\(=\)未指定」かつ「Cntt\(=\)指定」、または「NTT\(=\)指定」かつ「Cntt\(=\)未指定」です。

[^90]: ベースパートには、Bass On付きのものを選びます。オンコードとは、ベースが和音のルートを演奏しないようなコードのことです。Bass On付きを選ぶと、オンコードで演奏した場合にも、意図したベースを演奏するようになっています。例えば、判定コードが\(\textrm{C}^{\textrm{on E}}\)のとき、On Bassが有効なパートではEに集中して音高変換をします。

[^91]: エレクトーンでは、メインドラム・アドドラムは音高変換をスルーします[【7-1】](http://els01stylefile.music.coocan.jp/Stagea_Style/Stagea_Style_P0701.htm)。NTR/NTTの設定には関わりません。

[^92]: 例えば、メガボイスの効果音のレイヤーだけを使いたい場合です。効果音のレイヤーは、範囲が狭いものです。普通の楽器のように安易に音高変換されると、意図した効果を出せない場合があります。

[^93]: もし他のパートもAuto Startにできたら、ドラムを3以上編成できることになります。しかし、私が実験した限りでは、残念ながらAuto Startは無視されます。

[^94]: 複数の入力チャンネルで、1つの出力チャンネルを指定します。入力チャンネルごとに異なるミュート設定にすれば、判定コードに合わせた複雑な分岐パートを作れます[【11-20】](http://els01stylefile.music.coocan.jp/Stagea_Style/Stagea_Style_P1120a.htm)。特定のコードのときだけ、アカンパニメントをまるっきり変更することもできます。プログラムチェンジを含めた、積極的な使い方です[【17-3】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1703.htm)。

[^95]: もちろん、番号はその通りに振られているので、覚えていれば番号での指定でも構いません。

---

## 参考文献

ヤマハ ELS-02C 仕様[^108]<https://jp.yamaha.com/products/musical_instruments/keyboards/electone/els-02c/specs.html#product-tabs> MIDI 入門<https://jp.yamaha.com/files/download/other_assets/6/315426/midi_basics_ja_v10a.pdf> MIDI1.0 規格書 <http://amei.or.jp/midistandardcommittee/MIDIspcj.html> ELS-02/ELS-02C/ELS-02X MIDIリファレンス <https://jp.yamaha.com/files/download/other_assets/7/331457/els02_ja_mr_a0.pdf> 藤本健の “DTMステーション” 94年にヤマハが宣戦布告。XG規格とMU80でDTM全面戦争勃発 <https://www.dtmstation.com/archives/51957752.html> ASCII.jp ローランドとヤマハ、MIDIデータの互換性向上で相互協力 <https://ascii.jp/elem/000/000/319/319916/> General MIDI -Wikipedia <https://ja.wikipedia.org/wiki/General_MIDI> 偏ったDTM用語辞典 General MIDIとは<https://www.g200kg.com/jp/docs/dic/generalmidi.html> コントロールチェンジ一覧表 <http://quelque.sakura.ne.jp/midi_cc.html> わくわくのわくみん <https://wakmin.blog.fc2.com/blog-entry-11.html> XG仕様書 <https://jp.yamaha.com/files/download/other_assets/0/321740/xg_v135_j.pdf> Dr.青山のXG解体新書 <https://jp.yamaha.com/files/download/other_assets/9/321739/read_aoyama.pdf> XG楽曲データ製作の指針 <https://jp.yamaha.com/files/download/other_assets/6/321756/xgsongdata.pdf> CSP-170/CSP-150 データリスト <https://jp.yamaha.com/files/download/other_assets/3/1101213/csp170_ja_dl_a0.pdf> スタイル入門講座 <http://els01stylefile.music.coocan.jp/> Peter Wierzba Style Files – Description <http://www.wierzba.homepage.t-online.de/stylefiles.htm> YAMAHA Keyboard – style CASM Format <http://www.jososoft.dk/yamaha/articles/style2_2.htm> ELA-1 Data List <https://my.yamaha.com/files/download/other_assets/8/1590748/ela1_en_zh_dl_a0.pdf> ヤマハ PSR-SX600 Refernce Manual <https://jp.yamaha.com/files/download/other_assets/0/1346910/psrsx600_ja_rm_b0.pdf> All that I know about Electone files <http://serge45.free.fr/electone/texte.htm#b00evt> ヤマハ クラビノーバ CVP-109/107/105 取扱説明書 <https://jp.yamaha.com/files/download/other_assets/4/314934/CVP109J1.PDF> ELECTONE STAGEA ELS-02 ELS-02C ELS-02X 取扱説明書 <https://jp.yamaha.com/files/download/other_assets/0/803680/els02_ja_om_g0.pdf> 初心者になるための耳コピMIDI講座 <http://mimikopi.nomaki.jp/> STAGEAとPC編曲の連携 <https://kodack64.github.io/sound/manual/index.html> MIDI 1.0 電気的仕様改訂 <http://amei.or.jp/midistandardcommittee/Recommended_Practice/ca33-j.pdf> TLP552 データシート <https://toshiba.semicon-storage.com/jp/semiconductor/product/isolators-solid-state-relays/detail.TLP552.html> USB MIDI Breath Controller – Hackaday.io <https://hackaday.io/project/161678-usb-midi-breath-controller>

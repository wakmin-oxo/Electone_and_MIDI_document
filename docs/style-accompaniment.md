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
- [参考文献](#_2)

---

## 5 スタイルファイルの作り方（アカンパニメント）*

前の章では、メイン・アドドラムをDominoで打ち込む方法を解説しました。多くのアレンジでは前の章の内容で十分であると考えていますが、更に「強い」アレンジを志す人は、アカンパニメントを自分で編集したいと考えたことがあるでしょう。そこでこの章では「プレイヤーが演奏しているコードを検出して、伴奏パターンを変更する」機能であるアカンパニメント[^80][^81][^82]をスタイルファイルに入れる方法について解説します。

アカンパニメントでは、演奏されているコードに対応して、打ち込んでおいたMIDIの発音内容が変わります。この「MIDIのリアルタイム読み替え」をするためのルールが記述されているのが**Channel Table(Ctab)**です。また、Ctabが書かれているスタイルファイルの部分を**CASMセクション**と呼びます。図<a href="#figcasmoverall">23</a>は、MIDIセクションとCASMセクションがどのように関わっているかを示した概念図です。スタイルにおいて、打ち込んだMIDIはそのまま再生されるわけではなく、必ずCASMセクションのCtabを通り、Ctabの命令と演奏内容に従って、音の読み替えが行われて再生されます。

<a id="figcasmoverall"></a>
<figure markdown>
![CtabとCASMセクションの理解のための概念図。この図のCtabに書かれている様々なルールは一例である。](images/CASM_overall.png)
<figcaption>図23: CtabとCASMセクションの理解のための概念図。この図のCtabに書かれている様々なルールは一例である。</figcaption>
</figure>

実は、前の章で解説したメイン・アドドラムも例外ではありません。MIDIセクションのCh.9とCh.10に打ち込まれたドラムは、エレクトーンで自動で補完されたデフォルトのCASMセクション（すなわち、「Ch.9, 10は音高の読み替えをしない」というCtabが書かれたCASM）によって、メイン・アドドラムとして読み込まれて再生されています。スタイルのMIDIセクションは、CASMセクションなしに再生することはできません。

さて、メイン・アドドラムは打ち込んだ内容がそのまま再生されればよかったため、デフォルトのCASMで十分でした。しかし、それ以外の音高の読み替えを必要とするパートをスタイルに入れようとするなら、自分でCASMセクションを書かなくてはなりません。そこで**この章では、読者がアカンパニメントによる自動伴奏を実現するために、Ctabを理解し、CASMセクションを自分で記述できるようになることを目標に解説します**[^83]。なお、メイン・アドドラムの編集方法については前の章まででほとんど解説し終えているため、この章ではアカンパニメントを主に取り扱います。

### 5.1 CasmEditの導入

CASMセクションを編集するソフトウェアも複数存在するようですが、本稿ではエレクトーンのスタイルファイルを取り扱うことができる**CasmEdit**を使用します。[CasmEditの公式サイト](https://www.mnppsaturn.ru/osenenko/Main_eng.htm)[^84]からダウンロードできます[^85]。具体的な使い方は、後に解説します。

### 5.2 Ctabで設定できるパラメータ

Ctabの音高変換の仕組みを理解せずに、正しく再生できるアカンパニメントを作るのは難しいです。そのため、アカンパニメントのMIDIセクションを打ち込む前に、まずはCtabの命令を説明します。この節の解説を終えた後、具体的なスタイルファイルの作成方法の解説を行います。**初めてアカンパニメントの自作に挑戦する人には難しいかもしれないので、その場合はこの節を一旦飛ばして、次の「作り方」から読むと良いです。必要になったら適宜、この節に戻ってくれば良いです**。なお、スタイルクリエーター搭載楽器の取扱説明書には、公式のCtabの解説が存在するため、そちらも合わせて参照すると良いです。Ctabの各パラメータには様々な呼び方がありますが、基本的に本稿では見出し語としてCasmEditの呼称を採用します。

#### 5.2.1 入力チャンネル・出力チャンネル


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


エレクトーンのスタイルで使用できるセクションパートは、メインドラム、アドドラム、ベース、コード1/2、パッド、フレーズ1/2の8つです。しかし、MIDIセクションで取り扱えるチャンネルは8つではなく、最大16まで使用できます[【17-6】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1706a.htm)。スタイルは、**最大16チャンネル分のMIDIデータを8パートに合流させて再生しています**。MIDIセクションで記述する最大16のチャンネルを**入力チャンネル**と呼び、スタイルとして最終的に再生するのに使用する8つのチャンネルを**出力チャンネル**と呼びます。出力チャンネルとして使用される8つのチャンネルと、それらを使用した際に再生されるセクションパートを表<a href="#styleoutch">6</a>に示します。

この仕様により、特定のコードの時に違うパターン（違う楽器にもできる[^86]）を再生したり、ピアノの左手相当のノートと右手相当のノートを別々のチャンネルで編集し、再生を1パートでするといったことが可能になります。入力チャンネルが複雑な具体例として、エレクトーンの内蔵スタイルである「アンプラグド1」などがあります。コード1の1出力に13チャンネル分のデータが入力されています[【17-8】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1708a.htm)。

ちなみに、コード1/2、パッド、フレーズ1/2のそれぞれは、名前は違うものの、機能としては同じであると思われます[^87]。この5つのパートにおいては、どれを使っても同じ効果が得られるため、自分のアレンジに最も適した名前のパートを使っても良いですし、雑にコード1から順番にアカンパニメントを埋めて行っても良いです。ただし、「ベース」のCh.11は、ELボイスである足鍵盤ボイスで発音されるため、注意してください。

CasmEditにおいては、入力チャンネルは「Tr」、出力チャンネルは「Ch」とか「MIDI Chan」とかと書かれています。

#### 5.2.2 Source Chord Root / Type (C.R. / C.T.)

MIDIセクションで記述したパターンの基準となるコードを指定します[【16-23】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1623.htm)。Chord Root(C.R.)でコードのルートを指定し、Chord Type(C.T.)でタイプを指定します。デフォルトのCASMセクションの場合は［C.R.\(=\)C］、［C.T.\(=\)Maj7］となっています。すなわち、デフォルトでは基準のコードが\(\textrm{C}_{\textrm{M7}}\)と指定されています。

ほとんどの場合で、C.R. / C.T.はデフォルトの\(\textrm{C}_{\textrm{M7}}\)で事足りると思うので、**C.R. / C.T.は変更せずに、MIDIセクションに打ち込むフレーズは\(\textrm{C}_{\textrm{M7}}\)のときに正しく鳴るようなフレーズとする**と良いでしょう。もちろん、C.R. / C.T.を変更して、MIDIセクションのフレーズをそのコード基準に書いても構いません。

指定できるコードタイプと、推奨ノートの一覧を図<a href="#figChordtype">24</a>に示します。

<a id="figChordtype"></a>
<figure markdown>
![C.R.=Cのときのコードタイプと推奨ノート一覧。](images/ChordType.png)
<figcaption>図24: C.R.<span class="math inline">=</span>Cのときのコードタイプと推奨ノート一覧<span class="citation" data-cites="PSR"></span>。</figcaption>
</figure>

#### 5.2.3 NTR

**NTR**とは<u>N</u>ote <u>T</u>ransposition <u>R</u>uleのことで、音高変換の際に転回形を用いるかを指定します。Root TransとRoot Fixedから選びます。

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

**NTT**とは<u>N</u>ote <u>T</u>ransposition <u>T</u>ableのことで、演奏を検出したコードタイプに応じて、どのようにMIDIセクションのデータを音高変換するかを指定します[【16-26】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1626.htm)。**CasmEditの「NTT」または「Cntt」という欄で指定します**[^88][^89]。通常のパートであれば「NTT」欄で指定できますが、特殊なスケールに沿って音高変換を行いたい場合と、ベースオンコード的な音高変換を行いたい場合は「Cntt」欄で指定します[^90][【15-31】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1531.htm)。以下にNTTとCnttのオプションを解説します。

**BYPASS**  
 

［NTR\(=\)Root Fixed］ならば、一切の音高変換を行いません。メインドラム・アドドラムなどに適しています[^91]。効果音的に使いたい楽器に対してもBypassを指定することがあります[^92]。［NTR\(=\)Root Trans］ならば、ルート音だけ音高変換を行います。

**MELODY**  
 

メロディライン向けの音高変換を行います。和音には適さないことが多いです。メロディ的なフレーズや、ベースに適しています。

**CHORD**  
 

和音向けの音高変換を行います。

**BASS**  
 

ベース向けの音高変換を行います。CnttでのBass On付きの「MELODY + Bass」と同じ[【16-26】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1626.htm)。公式では［NTT\(=\)BASS］を使わずに、［NTT\(=\)未指定］かつ［Cntt\(=\)Bass OnのMELODY + Bass］とします。

**その他のスケール**  
 

主にメジャーコード・マイナーコードの判定のみ行い、各スケールに合うように音高変換を行います。メジャーコード・マイナーコードのみ演奏されるセクションパターンであるイントロ・エンディングで主に用います。詳しくは参照してください。

#### 5.2.5 Highest Key (H.K.)

H.K.で指定されたノートよりも高い音をルートに持つ和音が演奏されたとき、和音全てを1オクターブ下げて再生します（図<a href="#fighighkey">26</a>）。**H.K.は［NTR\(=\)Root Trans］のときのみ有効になります**。

<a id="fighighkey"></a>
<figure markdown>
![Highest Keyの機能説明。](images/highkey.png)
<figcaption>図26: Highest Keyの機能説明<span class="citation" data-cites="PSR"></span>。</figcaption>
</figure>

#### 5.2.6 Low Limit / High Limit (L.L. / H.L.)

最終的な発音に対する音高の限界を指定します。NTT、NTR、H.K.で音高変換された後のノートにLimitよりも外側の音が存在した場合、Limit以内に入るようオクターブを変えます[【16-72】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1672.htm)。

#### 5.2.7 RTR

**RTR**とは<u>R</u>e<u>T</u>rigger <u>R</u>uleのことで、再生中に判定コードが変わった場合の処理を指定します[【16-74】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1674.htm)。演奏感に直結する重要なパラメータです。次の5種類があります。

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

エレクトーンの場合、カスタムA.B.C.でベースを弾き直すと、最初の1音は弾いたノートが演奏されるため、ベースがTo Rootか否かは関係ありません。しかし、カスタムA.B.C.以外のオートベースコードに対応するために、ベースはRTR\(=\)Pitch Shift To Rootにするのが良いです。

#### 5.2.8 Auto Start

Auto Startが有効のパートはリズム再生と同時に自動で再生されます。エレクトーンの場合、どのように設定してもメイン・アドドラムはAuto Startで再生され、それ以外にAuto Startは設定できない[^93]ため、設定の必要はありません。

#### 5.2.9 Note Mute (NMute) / Chord Mute (CMute)

Muteは特定のコードが判定されたときにチャンネルをミュートしたり、逆に特定のコードのときだけ再生したりする場合に用います。特定のコードタイプで音の濁りが生じるのを防ぐために使います。多くの場合は設定の必要はないでしょうが、脚注[^94]で示すように、ミュートを駆使して面白いスタイルを作ることもできます。

#### 5.2.10 Editable Bit

本体で編集可能かを決めるフラグです。設定の必要はありません。

### 5.3 アカンパニメントを含むスタイルファイルの作り方

いよいよ、アカンパニメントを含むスタイルファイルを作っていきましょう。まずは、前の章と同様にMIDIセクションの記述から始めます。メイン・アドドラムは前の章で解説した方法で準備し、それ以外のセクションパートについて解説をします。

#### 5.3.1 アカンパニメントパートのMIDIセクションの打ち込み

アカンパニメントパートの作り方は、基本的にドラムパートと同じです。前の章と同じように、Dominoで新規プロジェクトを作成し、拍子の設定を行った後、1小節目をセットアップ小節として使い、`Main A`マーカーをつけた2小節目からノートを打ち込んでいきます。`Main A`の後は、次のマーカーを挿入するか、MIDIセクションの終わりであればEnd of Trackを挿入します。終わった後は、format 0のSMFを書き出して、拡張子を「.mid」から「.sty」に変更します。

ドラムパートと異なるのは、**音高変換される前提でノートを打ち込む**という点です。復習ですが、CtabのC.R.とC.T.でMIDIセクションのキーが決まり、具体的な音高変換のルールはNTR、NTT、H.K.、Limitで決まります。C.R.とC.T.では\(\textrm{C}_{\textrm{M7}}\)を指定することが多いので、MIDIセクションは\(\textrm{C}_{\textrm{M7}}\)の構成音で書くと良いでしょう。

##### 5.3.1.1 アカンパニメントパートのMIDIセクションの注意点

 

- ベースパートのアカンパニメントを書く際は、様々な点に注意する必要があります。まず、**エレクトーンで再生するベースパートは、足鍵盤ボイスで再生します。そのため、プログラムチェンジを使うことができません**。XGボイスのベースを使いたい場合は、その他のセクションパートに入れるか、XGサポートに入れることになります。また、**アカンパニメントのベースパートは1オクターブ上で再生されてしまうため、オクターブを下げて保存する必要があります**[【16-12】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1612.htm)。ベースのフレーズを制御するのも簡単なことではなく、特にカスタムA.B.C.はL.K.とセットでコードを判定するため、意図したフレーズにならないことが多いです。そのため、ベースパートのノートはルートと5度ぐらいにとどめておいて、アカンパニメントでは発音と休符の補助をさせ、フレーズは自分の足で演奏することをおすすめします。

- XGボイスにバリエーションエフェクトを指定したい場合、**スタイルのバリエーションエフェクトはシステムエフェクトで固定されているため、図<a href="../midi-and-xg/#figvariation">11</a>の(a)のようにかけます**。リズムでエフェクトを使用しているなら、それと同じエフェクトしかアカンパニメントにかけられません。

- セクションパターンのイントロとエンディングの再生中は、下鍵盤ボイスの発音が禁止されます。また、鍵盤で押さえているコードは、イントロ・エンディングの再生中は変更されない前提で作ります。イントロ・エンディングを作ろうと思っている方は、覚えておくと良いでしょう。

#### 5.3.2 CASMセクションの作成と編集

<a id="figCasmCreate"></a>
<figure markdown>
![CasmEditの最初のウィンドウ。スタイルファイルを開いた後の画面。メニューバーの「Create CASM Section」でCASMセクションを作ることができる。CASMセクションがある場合は、右上の「CASM」ボタンで次のウィンドウに遷移できる。](images/CasmCreate.png)
<figcaption>図27: CasmEditの最初のウィンドウ。スタイルファイルを開いた後の画面。メニューバーの「Create CASM Section」でCASMセクションを作ることができる。CASMセクションがある場合は、右上の「CASM」ボタンで次のウィンドウに遷移できる。</figcaption>
</figure>

いよいよCASMセクションの具体的な編集方法の解説に移ります。まず、Dominoで書き出したSMF（拡張子は「.sty」）をCasmEditで開きます（ドラッグアンドドロップで構いません）。そうすると、そのSMFのMIDIイベントのリストが表示されます。ちなみに、この画面ではDominoのイベントリストと同じように、MIDIデータの直打ちを行うことでヤマハのスタイル楽器に特化したエディットが可能です。ですが、本稿ではこのエディタは使用せず、CASMセクションの編集のみを行います。

CASMセクションの編集を行うには、当然ながら、ファイルにCASMセクションが存在しないといけません。しかし、Dominoで作成されたSMFにはCASMセクションがないため、まずCasmEditでデフォルトのCASMセクションをファイルに結合する必要があります。メニューバーの「Create」\(\rightarrow\)「Create CASM Section F4」を選択し、新しく現れたウィンドウの「Create CASM」のボタンを押すと、CASMセクションが作られ、新たにCASM編集のウィンドウ「CASM Editor...」が現れます。なお、この新しく現れたウィンドウを誤って消してしまった場合、最初のウィンドウの上部にある「CASM」ボタンを押すことでも呼び出すことができます（図<a href="#figCasmCreate">27</a>）。

さて、CASMセクション編集ウィンドウの解説をします。CASMセクション編集ウィンドウでは、Ctabを編集できます。ウィンドウ下半分にあるリストの「Section」はセクションパターンのことで、「Tr」は入力チャンネルを示しています。「Name」は英字8文字まででつけることができますが、編集しないほうが無難です。「Section」「Tr」「Name」の3つを見て編集すべきCtabを特定したら、そのCtabをクリックして編集を開始できます。

編集すべきCtabをクリックして選択状態にすれば、ウィンドウ上半分の編集部分でパラメータの編集ができます。また、ウィンドウ下半分のリストの該当する部分をダブルクリックすることでも編集可能です。特にCnttの設定においては、番号で指定するのは実質的に不可能なので[^95]、リストのCntt欄をダブルクリックして指定します（図<a href="#figCasmEdit">28</a>）。

<a id="figCasmEdit"></a>
<figure markdown>
![CASMセクション編集ウィンドウ。Ctabを選択してから図の点線囲み部分でパラメータを指定するか、Ctabのリストの該当部分を直接ダブルクリックすることでも編集できる。](images/CasmEdit.png)
<figcaption>図28: CASMセクション編集ウィンドウ。Ctabを選択してから図の点線囲み部分でパラメータを指定するか、Ctabのリストの該当部分を直接ダブルクリックすることでも編集できる。</figcaption>
</figure>

#### 5.3.3 CASMセクションの保存とバックアップ

全てのCtabについて適切な編集が終わったら、CASMセクションを保存しましょう。CASM編集ウィンドウである「CASM Editor...」のメニューバーの「File」\(\rightarrow\)「Save (F2)」\(\rightarrow\)「OK」で**このCASMセクションが編集中のスタイルファイルに保存されます**。まだこの段階では**スタイルファイル自体の保存はされていないということに十分注意してください**。CASMセクションの保存が終わったら、「CASM Editor...」のウィンドウを閉じて、MIDIイベントが並んだ最初のウィンドウで**もう一度**、メニューバーから「File」\(\rightarrow\)「Save as ...(F2)」\(\rightarrow\)「Yamaha styles(\*.sty)で保存」で、ようやくスタイルファイルが保存されます。後は、前の章と同様にエレクトーンで読み込んで、ユーザーリズムとして保存します。

ちなみに、CasmEditは、CASMセクションをスタイルファイルから切り出して保存できます。これにより、DominoなどでMIDIセクションを編集した後（ここでCASMセクションは捨てられます）、バックアップしておいた編集前のCASMセクションを結合することで、Ctabを復元できます。

CASMセクションをバックアップするには、CASMセクションを編集するウィンドウのメニューバーから「File」\(\rightarrow\)「Save as ...(F2)」\(\rightarrow\)「保存」して、次のウィンドウで「OK」を押せば良いです。

バックアップしておいたCASMセクションを結合するには、CASMセクション編集のウィンドウで「File」\(\rightarrow\)「Open...(F3)」\(\rightarrow\)（csmファイルの選択）\(\rightarrow\)「開く」\(\rightarrow\)「Yes２回」で読み込むことができます。



[^80]: 「アカンパニメント」という用語は混乱しており、本来的には、「コード1/2」、「パッド」、「フレーズ1/2」の5つを指す用語です。しかし、プレイヤーの中ではベースの自動伴奏（オートベース）もいわゆる「アカンパニメント」として理解されていることが多いです。そのため、本稿では**ベースの自動演奏も、アカンパニメントと呼ぶことにします**。

[^81]: なお、オートベースコード（A.B.C.）はアカンパニメントにおけるコードの判定方式とオートベースの有無を指定するモードの名前で、 **シングルフィンガー**（下鍵盤を1-3音押さえるだけでコードを判定します。ベースの自動演奏をします）、 **フィンガードコード**（下鍵盤のみでコードの判定を行います。ベースの自動演奏をします）、 **カスタムA.B.C.**（下鍵盤と足鍵盤の両方でコードを判定します。ベースの自動演奏をします）、 **A.B.C.なし**（下鍵盤のみでコードの判定を行います。ベースの自動演奏をしません） の4種類があります。

[^82]: 取扱説明書によると、**ロワーリズミック**もアカンパニメントの一種です。しかし、ロワーリズミックは**スタイルファイルフォーマットではない**ため、Ctabによる指定ができない上に、コードの判定もしません。そのため、本稿では踏み入った解説を行いません。ちなみに、DominoなどのMIDIシーケンサーを使ってロワーリズミックパターンを作りたい場合、コードパートにドなどの単音をロワーリズミックの音価で打ち込んでおいて、エレクトーンに読み込んでしまえば良いです。ただしこのとき、打ち込んだ単音はスタイルとしてのコードで打ち込まれているため、エレクトーンでどのように演奏しても単音としてしか鳴りません。これをロワーリズミックにするため、エレクトーンのリズムパターンプログラム上でコードパートを少しだけ編集します（たとえば、あるノートの音価を1 Tickだけ縮めます）。そうしてから保存すれば、ロワーリズミックとして保存されます[【19-9】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1909.htm)。

[^83]: を読めばわかることですが、実はこの章で説明することのほとんどは公式の資料に解説があります。スタイルファイルの作り方の解説をしている章ではありますが、実際のところは「スタイル」の解説をしているに過ぎません。

[^84]: <https://www.mnppsaturn.ru/osenenko/Main_eng.htm>

[^85]: CasmEditのホームページは以前はもっと内容があったと記憶しているのですが、2023年現在はソフトウェアが置かれているだけです。無くなってしまわないか不安です。

[^86]: 1つのパートで同時に鳴らすことができる楽器（プログラムチェンジコマンド）は、当然1種類だけであるため、例えばコード1でピアノとストリングスとブラスを同時に鳴らす、ということはできません[【17-9】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1709a.htm)。１つの出力チャンネルで同時に2以上の楽器を鳴らすことはできませんが、同時でなければ複数の楽器を1つの出力チャンネルに通すことができます。

[^87]: 公式では、それぞれのパートは次のように説明されている。コード1/2：「コード伴奏を担当する、ピアノやギターなどの演奏を再生する」、パッド：「ストリングスやオルガンなどの演奏を再生する」、フレーズ1/2：「アルペジオや、パンチの効いたブラスフレーズなどを再生する。アカンパニメントの中でひときわ華やかなパート」

[^88]: エレクトーンを含む新しい電子楽器では、CASMセクション内のCtab以外にCnttというセクションが追加され、Ctab内のNTTよりも多彩なオプションを選ぶことができるように拡張されました。なお、Cnttに対応している楽器ではNTTの命令をCnttで上書きします。

[^89]: なお、エレクトーン内蔵のスタイルでは「NTT\(=\)未指定」かつ「Cntt\(=\)指定」または「NTT\(=\)指定」かつ「Cntt\(=\)未指定」のいずれかであるらしいです。

[^90]: ベースパートには、Bass On付きのものを選びます。Bass On付きの物を選ぶと、オンコード（ベースが和音のルートを演奏しないようなコード）で演奏した場合にも、意図したベースを演奏するようになっています。例えば判定コードが\(\textrm{C}^{\textrm{on E}}\)のとき、On Bassが有効になっているパートではEに集中して音高変換をします。

[^91]: エレクトーンではメインドラム・アドドラムはNTR/NTTの設定に関わらず音高変換をスルーします[【7-1】](http://els01stylefile.music.coocan.jp/Stagea_Style/Stagea_Style_P0701.htm)。

[^92]: 例えば、メガボイスの効果音のレイヤーだけを使いたい場合です。効果音のレイヤーは範囲が狭いため、普通の楽器のように安易に音高変換されると意図した効果を出せない場合があります。

[^93]: もし他のパートもAuto Startにすることができたら、ドラムを3以上編成できることになりますが、私が実験した限りでは残念ながらAuto Startは無視されます。

[^94]: 複数の入力チャンネルで1つの出力チャンネルを指定し、それぞれの入力チャンネルで異なるミュート設定にすれば、判定コードに合わせて複雑な分岐をするパートを作ることができます[【11-20】](http://els01stylefile.music.coocan.jp/Stagea_Style/Stagea_Style_P1120a.htm)。特定のコードの時だけアカンパニメントをプログラムチェンジを含めてまるっきり変更するといった積極的な使い方もできます[【17-3】](http://els01stylefile.music.coocan.jp/Stagea_Style/P1703.htm)。

[^95]: もちろん、番号はその通りに振られているので、覚えていれば番号での指定でも構いません。

---

## 参考文献

ヤマハ ELS-02C 仕様[^108]<https://jp.yamaha.com/products/musical_instruments/keyboards/electone/els-02c/specs.html#product-tabs> MIDI 入門<https://jp.yamaha.com/files/download/other_assets/6/315426/midi_basics_ja_v10a.pdf> MIDI1.0 規格書 <http://amei.or.jp/midistandardcommittee/MIDIspcj.html> ELS-02/ELS-02C/ELS-02X MIDIリファレンス <https://jp.yamaha.com/files/download/other_assets/7/331457/els02_ja_mr_a0.pdf> 藤本健の “DTMステーション” 94年にヤマハが宣戦布告。XG規格とMU80でDTM全面戦争勃発 <https://www.dtmstation.com/archives/51957752.html> ASCII.jp ローランドとヤマハ、MIDIデータの互換性向上で相互協力 <https://ascii.jp/elem/000/000/319/319916/> General MIDI -Wikipedia <https://ja.wikipedia.org/wiki/General_MIDI> 偏ったDTM用語辞典 General MIDIとは<https://www.g200kg.com/jp/docs/dic/generalmidi.html> コントロールチェンジ一覧表 <http://quelque.sakura.ne.jp/midi_cc.html> わくわくのわくみん <https://wakmin.blog.fc2.com/blog-entry-11.html> XG仕様書 <https://jp.yamaha.com/files/download/other_assets/0/321740/xg_v135_j.pdf> Dr.青山のXG解体新書 <https://jp.yamaha.com/files/download/other_assets/9/321739/read_aoyama.pdf> XG楽曲データ製作の指針 <https://jp.yamaha.com/files/download/other_assets/6/321756/xgsongdata.pdf> CSP-170/CSP-150 データリスト <https://jp.yamaha.com/files/download/other_assets/3/1101213/csp170_ja_dl_a0.pdf> スタイル入門講座 <http://els01stylefile.music.coocan.jp/> Peter Wierzba Style Files – Description <http://www.wierzba.homepage.t-online.de/stylefiles.htm> YAMAHA Keyboard – style CASM Format <http://www.jososoft.dk/yamaha/articles/style2_2.htm> ELA-1 Data List <https://my.yamaha.com/files/download/other_assets/8/1590748/ela1_en_zh_dl_a0.pdf> ヤマハ PSR-SX600 Refernce Manual <https://jp.yamaha.com/files/download/other_assets/0/1346910/psrsx600_ja_rm_b0.pdf> All that I know about Electone files <http://serge45.free.fr/electone/texte.htm#b00evt> ヤマハ クラビノーバ CVP-109/107/105 取扱説明書 <https://jp.yamaha.com/files/download/other_assets/4/314934/CVP109J1.PDF> ELECTONE STAGEA ELS-02 ELS-02C ELS-02X 取扱説明書 <https://jp.yamaha.com/files/download/other_assets/0/803680/els02_ja_om_g0.pdf> 初心者になるための耳コピMIDI講座 <http://mimikopi.nomaki.jp/> STAGEAとPC編曲の連携 <https://kodack64.github.io/sound/manual/index.html> MIDI 1.0 電気的仕様改訂 <http://amei.or.jp/midistandardcommittee/Recommended_Practice/ca33-j.pdf> TLP552 データシート <https://toshiba.semicon-storage.com/jp/semiconductor/product/isolators-solid-state-relays/detail.TLP552.html> USB MIDI Breath Controller – Hackaday.io <https://hackaday.io/project/161678-usb-midi-breath-controller>

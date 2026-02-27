# Linux, macOS環境でのBMS制作

## 概要

これはWindows以外のシステム上でBMS(Be-Music Source)制作を行いたいクリエイターのためのツール導入ガイドです。  
BMSEがWineを利用して動くことが確認できたため、その手順を説明します。

```
このフォーマットは一般ユーザー権限でのコマンド実行を意味します。右端のアイコンをクリックすると内容をコピーできます。ターミナルアプリに貼り付けて実行してください。
```

> [!note]
> 説明はすべて新規インストールされた初期化されているシステムを想定しています。  
> そのため、各自のシステムの状況によっては不必要な操作が含まれている場合があります。  
> なんらかの理由で既に行っている操作があれば、読み飛ばしてください。

> [!note]
> OSやディストリビューションごとに分けている部分は間違って操作しないよう伏せています。  
> 各自の環境に合わせて"詳細"をクリックして読んでください。

## インストールのための準備

### Debian, Ubuntu, Fedora, ArchLinux

標準的に備わっているため操作は必要ありません。




### ChromeOS バージョン 144 (Intel CPUs)

<details>
<summary>詳細</summary>

設定から"ChromeOSについて" - "デベロッパー" - "Linux 開発環境" の設定ボタンをクリックします。  
<img width="989" height="834" alt="ChromeOSのLinux開発環境の設定" src="https://github.com/user-attachments/assets/793c9b36-4250-4bb5-bdfd-430f88a07dce" />

Linux開発環境をセットアップするというウィンドウが表示されるので設定します。  
<img width="782" height="664" alt="Screenshot 2026-02-04 18 28 54" src="https://github.com/user-attachments/assets/474407ec-c5fd-4f17-a829-66c2454f7f20" />

ターミナルが表示されるので必要なコマンドを入力していきます。  
<img width="652" height="484" alt="Screenshot 2026-02-04 19 52 24" src="https://github.com/user-attachments/assets/368eb91f-4b29-40c2-8799-1d9fd94cd69a" />

一度閉じた後は、ターミナルアプリをクリックした後、  
<img width="74" height="77" alt="Screenshot 2026-02-04 19 53 46" src="https://github.com/user-attachments/assets/f7a5030a-fede-4bed-9770-9ec63506e002" />  
"penguin"をクリックして起動します。  
<img width="652" height="484" alt="Screenshot 2026-02-04 19 54 15" src="https://github.com/user-attachments/assets/2bc82af6-ed3d-43e5-959c-5a580f403fe2" />

次の`add-apt-repository`コマンドのためのパッケージをインストールします。
```
sudo apt install -y software-properties-common
```

`winetricks`のために`contrib`レポジトリを有効にします。
```
sudo add-apt-repository contrib
```

以降の操作は`Debian12 (bookworm)`と同等です。

</details>





### macOS

<details>
<summary>詳細</summary>

macOSの場合のみ、パッケージマネージャーそのもののインストールが必要です。  
macOSのパッケージマネージャーはほかにMacPortsもありますが、ここでは[Homebrew](https://brew.sh/ja/)を使用します。  
インストールのためのコマンドは以下。

```Shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

<details>
<summary>Apple Silicon Macの場合</summary>

CPUがApple Silicon（m1,m2,...）のMacの場合、WineとWinetricksを使用するために別途 Rosetta 2 が必要ですので、ここでインストールします。

```Shell
softwareupdate --install-rosetta
```

> I have read and agree to the terms of the software license agreement. A list of A pple SLAs may be found here: https://www.apple.com/legal/sla/  
> Type A and press return to agree:

という表示が出るので、`A`と入力してRETURNキーを押すとインストールされます。

インストールしたら`wine`や`winetricks`コマンドを実行してエラーが出ないことを確かめてください。  
インストールされていない場合、`Bad CPU type in executable.`というウィンドウが表示されます。  
<details>
<summary>ウィンドウの図</summary>

<img width="420" height="140" alt="Bad_CPU_type" src="https://github.com/user-attachments/assets/24dfce9b-1263-4d26-935c-01dcd6a3db01" />

</details>

</details>

## WineとWinetricksのインストール

### Debian/Ubuntu/ChromeOS

<details>
<summary>詳細</summary>

WineHQのレポジトリを追加するためにレポジトリのキーをインポートします。

```Shell
sudo mkdir -pm755 /etc/apt/keyrings
wget -O - https://dl.winehq.org/wine-builds/winehq.key | sudo gpg --dearmor -o /etc/apt/keyrings/winehq-archive.key -
```

次に [システムに応じたWineレポジトリを追加します。](https://gitlab.winehq.org/wine/wine/-/wikis/Download).  
コマンドは以下のような形式になります； `(Distribution_Name)` and `(CodeName)` は各自のシステムの名称： 
```Shell
sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/(Distribution_Name)/dists/(CodeName)/winehq-(CodeName).sources
```

32bitレポジトリを有効にします。  
（注）Debian 14(Forky), Ubuntu 25.10以降このコマンドは必要ありません。

```Shell
sudo dpkg --add-architecture i386
```

レポジトリのパッケージ情報を取得・更新。
```Shell
sudo apt update
```

Wineと同時に、支援ツールであるWinetricksをまとめてインストールします。  
必要なライブラリも自動的にインストールされます。
```Shell
sudo apt install -y --install-recommends winehq-stable winetricks zenity
```

以降の操作は他の環境と共通します。[次の操作](#必要なコンポーネントのインストール)

</details>





### Fedora

<details>
<summary>詳細</summary>

WineHQレポジトリを追加します。`(Release)`を各システムに応じた数字に書き換えてください。

```Shell
sudo dnf config-manager addrepo --from-repofile=https://dl.winehq.org/wine-builds/fedora/(Release)/winehq.repo
```

以下のコマンドでWineと同時に、支援ツールであるWinetricksをまとめてインストールします。  
必要なライブラリも自動的にインストールされます。
```Shell
sudo dnf install winehq-stable winetricks zenity
```

以降の操作は他の環境と共通します。[次の操作](#必要なコンポーネントのインストール)

</details>





### ArchLinux

<details>
<summary>詳細</summary>

ArchLinuxの場合は公式のレポジトリから最新版Wineが取得できるため、レポジトリの追加は必要ありません。  
インストールのコマンド1つ実行するのみです。

```Shell
sudo pacman -S wine winetricks zenity
```

以降の操作は他の環境と共通します。[次の操作](#必要なコンポーネントのインストール)

</details>





### macOS

<details>
<summary>詳細</summary>

Homebrewを使用してWineとWinetricksをインストールします。  
このとき必要なライブラリも同時にインストールされます。

> Press RETURN/ENTER to continue or any other key to abort:

と表示が出たら入力待ちになります。Return/Enterキーを押すと処理が続行します。

```Shell
brew install --no-quarantine wine-stable winetricks zenity
```

以降の操作は他の環境と共通します。[次の操作](#必要なコンポーネントのインストール)

</details>



***

</details>




## 必要なコンポーネントのインストール

まずWinetricksを最新版にアップデートします。
```
sudo winetricks --self-update
```

Tofu文字"□"を解消するために`cjkfonts`をインストールします。  
フォントとランタイムを別々にインストールする場合は以下のコマンドを実行します。まとめたい場合は後述Tip。
```Shell
winetricks cjkfonts
```

次にランタイムである`dotnet48`をインストールします。  
この過程で自動的に`dotnet40`もインストールされます。

何もしないでも処理は進みますが、その際に膨大な量のログが流れ、完了まで長い時間（10分程度）かかります。  
その間に各種ツールをダウンロードしに行きましょう。
```Shell
winetricks -q dotnet48
```

> [!tip]
> あるいはフォントとランタイムをまとめてインストールしても構いません。その場合のコマンドは以下。
> ```Shell
> winetricks -q cjkfonts dotnet48
> ```

> [!tip]
> GUIを好むならば以下のコマンドでインストーラーのウィンドウを表示させることができます。ただしユーザーによる操作が要求されます。  
> インストーラーは`dotnet40`と`dotnet48`の2回表示されます。
> ```Shell
> winetricks cjkfonts dotnet48
> ```

## BMSツールのダウンロードと展開

### BMSE

[Releasesページ](https://github.com/Nekokan/BMSE/releases)からファイルをダウンロードし、任意の場所に展開してください。  

> [!note]
> ZIPファイルを展開するためのツールは標準でインストールされています。

### mBMplay

編集中の譜面のテスト再生のため、高機能ビューワーとその設定ツールである[mBMplayとmBMconfig](https://mistyblue.info/mbmplay.html)もインストールすることをおすすめします。  
Linux向けバイナリも公開されていますが、ここでは**Windows 64bit版をダウンロードします。**  

BMSEから呼び出したmBMplayもまたWineで実行が試みられ、曲再生が可能です。  
上記一連の操作以外何もせずとも起動します。ライブラリが標準で備わっているため`d3dx9`すらインストールする必要はありません。

> [!important]
> mBMplay のフルパスにはANSIエンコーディング（例えば日本語ならShift-JIS）に割り当てられていない文字を含めることができません。

> [!warning]
> mBMplay v3.24.0824.1において、動画BGAを使用した曲をシークするとクラッシュします。Wineで実行した場合のみ起こるようです。

</details>

### その他のツール

<details>
<summary>BMSEと関係しないため伏せ</summary>

上記Wine環境にてほかに以下のWindows版BMSツールが起動することを確認しました。（あくまで起動までです。）  
これらのツールによってさらに快適なBMS制作環境が構築できることでしょう。  
ただしWine上での動作はサポート外のため、（そして多くの場合むしろWine側のIssueであるため）、不具合が生じても各開発者にIssueを出してはなりません。

#### 正常に起動するもの

* BMHelper (https://excln.github.io/bmhelper.html)
* BMX2WAV (https://childs.squares.net/program/bmx2wav/)
* Mid2BMS (https://mid2bms.net/)
* WoslicerIII (https://cerebralmuddystream.nekokan.dyndns.info/)
* プナイプナイえんそう (https://docs.google.com/spreadsheets/d/1F5-xosqAK8QbAQJtKRAyE_u1g-Adn7uf693MuO0DKFc/edit?gid=0#gid=0)
  * ファイル名の文字化け -> `unzip -O sjis file.zip`コマンドで展開
  * 不十分なウィンドウサイズで右端コンテンツが隠れる。 -> [フォントの変更](#補足フォントの変更)で解決する。

</details>

## Wineを指定して起動

> [!note]
> 2回目以降はこの操作のみ行います。

環境によって細かい点が異なるため、分けて書きます。

### Ubuntu

<details>
<summary>詳細</summary>

BMSE.exeを右クリックし、"アプリを指定して開く"をクリック、

<img width="325" height="111" alt="UbuntuでBMSE.exeを右クリック" src="https://github.com/user-attachments/assets/6a183c65-291a-48ed-905c-1f85a5b5d9ac" /> 

"Wine Windowsプログラムローダー"を選択し"開く"をクリックします。  
"常にこのファイルの種類を使用する"をオンにするとBMSE.exeをダブルクリックで起動できます。

<img width="432" height="558" alt="UbuntuでWine Windowsプログラムローダーを指定して開く" src="https://github.com/user-attachments/assets/db3dea74-4859-4967-87e9-cdec9f743358" />

あるいはコマンドラインが好きな方は以下を実行します：

```bash
cd (BMSE_DIRECTORY)
wine BMSE.exe
```

成功！ よい創作ライフを。

<img width="1360" height="768" alt="UbuntuでBMSEとmBMplayの実行画面" src="https://github.com/user-attachments/assets/5a1d110e-6979-44c0-be62-a4d1b837f21d" />

***

</details>


### ChromeOS

<details>
<summary>詳細</summary>

使用したいBMSツールを"Linuxファイル"に移動させます。  
ここでは`BMS-Tool`というフォルダを作成して格納させました。  
（注）移動させなければ起動できません。

<img width="789" height="537" alt="ChromeOSでLinuxファイルに移動" src="https://github.com/user-attachments/assets/ff995e35-6683-45e5-be2d-acf5aa41680c" />

移動先でBMSE.exeを右クリックし、"Wine Windowsプログラムローダー"を選択し"開く"をクリックします。  
<img width="789" height="537" alt="ChromeOSでBMSEを右クリック" src="https://github.com/user-attachments/assets/0b934ec3-173a-4e57-a1ef-e7c35be0d1ab" />


あるいはコマンドラインが好きな方は以下を実行します：

```bash
cd (BMSE_DIRECTORY)
wine BMSE.exe
```

<img width="960" height="540" alt="ChromeOSでBMSEとmBMplayが起動している様子" src="https://github.com/user-attachments/assets/e5468705-7ee1-4d50-af16-73d26b2190eb" />

成功！ ファンタスティック！



***

</details>




### macOS

<details>
<summary>詳細</summary>

Finderを使用してBMSE.exeを右クリックし、"このアプリケーションで開く"ののち、"その他"をクリック、
 
<img width="409" height="121" alt="MacOSでBMSE.exeを右クリック" src="https://github.com/user-attachments/assets/974824b8-1e82-4d7a-a179-e86984f263a4" />

"Wine Stable"を選択。  
"常にこのアプリケーションで開く"をオンにするとBMSE.exeをダブルクリックで起動できます。

<img width="619" height="447" alt="MacOSでWine Stableで開く" src="https://github.com/user-attachments/assets/25aa557d-e710-437c-873b-04f3ce313429" />

あるいはコマンドラインが好きな方は以下を実行します：

```Shell
cd (BMSE_DIRECTORY)
wine BMSE.exe
```

<img width="960" height="540" alt="スクリーンショット 2026-01-22 22 18 57" src="https://github.com/user-attachments/assets/122e58a4-0ff0-48e9-9cb8-b43420c2dbc8" />

成功！ あなたが一番。

***

</details>

***

## 補足：フォントの変更

上記まで行って起動したBMSEはフォントがギザついていて少々汚いです。  
またフォントサイズが大き過ぎて下部が切れてしまっています。  
そこでフォントの変更を行います。

変更後のフォント、梅UIゴシックと梅ゴシックをダウンロードします。

<details>
<summary>Debian/Ubuntu/ChromeOSの場合</summary>

```Shell
sudo apt update
sudo apt install fonts-horai-umefont
```

</details>

<details>
<summary>Fedoraの場合</summary>

```Shell
sudo dnf install horai-ume-uigothic-fonts horai-ume-gothic-fonts 
```

</details>

<details>
<summary>ArchLinuxの場合</summary>

`yay-bin`をインストールするために必要なものをインストールします。

```Shell
sudo pacman -S --needed git base-devel
```

[AUR](https://aur.archlinux.org/)にあるフォントをインストールするために`yay-bin`をインストールします。

```Shell
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si
```

`yay`コマンドを使って`ttf-ume`フォントをインストールします。
```Shell
yay -S ttf-ume
```

</details>

<details>
<summary>macOSの場合</summary>

公式ページがなくなっているため、ライセンスに従いミラーリングしました。

* [umeulgothic.zip](https://github.com/user-attachments/files/24832166/umeulgothic.zip)
* [umegothic.zip](https://github.com/user-attachments/files/24832167/umegothic.zip)

上記ZIPファイルを展開して中のフォントをシステム自体にインストールしてください。ここはGUIで行います。

***
</details>

次にWineのレジストリ変更を行います。  
具体的にはClearTypeとフォント置換を設定します。

変更のためのregファイルを作成します。内容は以下の通りです。

```FontSetting.reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Wine\Fonts\Replacements]
"MS UI Gothic"="梅UIゴシック"
"ＭＳ ゴシック"="梅ゴシック"

[HKEY_CURRENT_USER\Control Panel\Desktop]
"FontSmoothingType"=dword:00000002
```

あらかじめファイルを作成しました。

* [FontSetting.txt](https://github.com/user-attachments/files/24955120/FontSetting.txt)

以下のコマンドで、ファイルをダウンロードして内容を適用します。
```Shell
URL="https://github.com/user-attachments/files/24955120/FontSetting.txt"
command -v wget >/dev/null 2>&1 && wget "$URL" || curl -OL "$URL"
wine regedit FontSetting.txt
rm FontSetting.txt
```

[変更前](https://github.com/user-attachments/assets/72d1f18f-2077-4a85-a372-44569172bd12)

[変更後](https://github.com/user-attachments/assets/cc6a17d3-bd0f-4e77-82ff-aca0dfdfd4b5)  
文字が滑らかになっただけでなく、OBJのラベルの縦ズレや右側パネル部の文字下部の途切れも直っています。

## 補足：コーデックについて

キー音のプレビューやビューワーの再生で、一部の音声や動画が再生されない場合があります。  
その場合はシステムそのものにコーデックをインストールします。  
以下はディストリビューションごとの、問題解決になるであろうパッケージとそのインストールコマンドです。

> [!tip]
> 余分なパッケージはインストールしないことが好ましいです。  
> 再生できない場合のみ一つずつインストールして、その都度再生を試みる方が好ましいでしょう。）

### Ubuntu

<details>
<summary>詳細</summary>

```Shell
sudo apt install ubuntu-restricted-extras
```
```Shell
sudo apt install gstreamer1.0-plugins-base
```
```Shell
sudo apt install gstreamer1.0-plugins-good
```
```Shell
sudo apt install gstreamer1.0-plugins-ugly
```
```Shell
sudo apt install gstreamer1.0-plugins-bad
```
</details>

### Debian/ChromeOS

<details>
<summary>詳細</summary>

```Shell
sudo apt install gstreamer1.0-libav
```
```Shell
sudo apt install gstreamer1.0-plugins-base
```
```Shell
sudo apt install gstreamer1.0-plugins-good
```
```Shell
sudo apt install gstreamer1.0-plugins-ugly
```
```Shell
sudo apt install gstreamer1.0-plugins-bad
```
</details>

### Fedora

<details>
<summary>詳細</summary>

```Shell
sudo dnf install gstreamer1-libav
```
```Shell
sudo dnf install gstreamer1-plugins-base
```
```Shell
sudo dnf install gstreamer1-plugins-good
```
```Shell
sudo dnf install gstreamer1-plugins-ugly-free
```
```Shell
sudo dnf install gstreamer1-plugins-bad-free
```
</details>

### ArchLinux

<details>
<summary>詳細</summary>

```Shell
sudo pacman -S gst-libav
```
```Shell
sudo pacman -S gst-plugins-base
```
```Shell
sudo pacman -S gst-plugins-good
```
```Shell
sudo pacman -S gst-plugins-ugly
```
```Shell
sudo pacman -S gst-plugins-bad
```
</details>

### macOS

OggVorbis、FLAC、MP4等、多くの場合正常に再生されます。  
再生されない場合はQuickTimeのコーデックをインストールしてみてください。（未検証）

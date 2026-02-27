# BMS Creation on Linux and macOS

## Overview

This document is an installation guide for creators who want to create a BMS on non-Windows systems.  
I have confirmed that BMSE works using Wine, and will describe the procedure.

```
This format means to run the command as a general user.
You can copy the contents to the clipboard by clicking on the icon on the far right.  
Then paste it into the terminal app to run it.
```

> [!note]
> The guide assumes clean-installed and initialized systems.  
> Therefore, depending on the state of your system, it may include unnecessary operation.  
> Skip the section if you have already done for some reason.

> [!note]
> The sections separated by OS and distribution are hidden to prevent accidental operation.  
> Please click “Details” to read according to your own system.  

## Preparation for Installation

### Debian, Ubuntu, Fedora, ArchLinux

You don't need any operation because it is installed by default.


### ChromeOS version 144 (Intel CPUs)

<details>
<summary>Details</summary>

In the Setting app, Click on "About ChromeOS" - "Developer" - "Linux Development Environment" "Setting" button。  
<img width="989" height="834" alt="ChromeOSのLinux開発環境の設定" src="https://github.com/user-attachments/assets/793c9b36-4250-4bb5-bdfd-430f88a07dce" />

A window "Setup the Linux Development Environment" appears and you need to set.  
<img width="782" height="664" alt="Screenshot 2026-02-04 18 28 54" src="https://github.com/user-attachments/assets/474407ec-c5fd-4f17-a829-66c2454f7f20" />

The terminal appears and you can run the installation commands.  
<img width="652" height="484" alt="Screenshot 2026-02-04 19 52 24" src="https://github.com/user-attachments/assets/368eb91f-4b29-40c2-8799-1d9fd94cd69a" />

If you have closed the app, you can start the app by clicking on the `Terminal` icon and  
<img width="74" height="77" alt="Screenshot 2026-02-04 19 53 46" src="https://github.com/user-attachments/assets/f7a5030a-fede-4bed-9770-9ec63506e002" />  
clicking on the `penguin`.  
<img width="652" height="484" alt="Screenshot 2026-02-04 19 54 15" src="https://github.com/user-attachments/assets/2bc82af6-ed3d-43e5-959c-5a580f403fe2" />

Install the package for the command, `add-apt-repository`, which is used in the next step.
```
sudo apt install -y software-properties-common
```

Enable the `contrib` repository for installing `winetricks`.
```
sudo add-apt-repository contrib
```

The steps from here onward are the same as for `Debian 12 (bookworm)`.

</details>


### macOS

<details>
<summary>Details</summary>

If you use macOS, you need to install the package manager itself.    
There is another one, MacPorts, but we use [Homebrew](https://brew.sh/) here.  
The installation command is as follows:

```Shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

</details>

## Installation of Wine and Winetricks

### Debian/Ubuntu/ChromeOS

<details>
<summary>Details</summary>

Import the key for adding the WineHQ repository.

```Shell
sudo mkdir -pm755 /etc/apt/keyrings
wget -O - https://dl.winehq.org/wine-builds/winehq.key | sudo gpg --dearmor -o /etc/apt/keyrings/winehq-archive.key -
```

Then, [add the Wine repository corresponding to your system.](https://gitlab.winehq.org/wine/wine/-/wikis/Download)  
The command format is as follows: `(Distribution_Name)` and `(CodeName)` are the name of your system: 
```Shell
sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/(Distribution_Name)/dists/(CodeName)/winehq-(CodeName).sources
```

Enable the 32-bit repository.  
（Note）This operation is not required for Debian 14(Forky), Ubuntu 25.10, and later.

```Shell
sudo dpkg --add-architecture i386
```

Get and update the package list.
```Shell
sudo apt update
```

Install Wine and Winetricks together.  
The required libraries will also be installed.
```Shell
sudo apt install -y --install-recommends winehq-stable winetricks zenity
```

The subsequent operations are the same as other systems. [Next Section](#installation-of-the-required-components)

</details>





### Fedora

<details>
<summary>Details</summary>

Add the WineHQ repository. Rewrite `(Release)` according to your system version.

```Shell
sudo dnf config-manager addrepo --from-repofile=https://dl.winehq.org/wine-builds/fedora/(Release)/winehq.repo
```

Install Wine and Winetricks together by following command.  
The required libraries will also be installed.
```Shell
sudo dnf install winehq-stable winetricks zenity
```

The subsequent operations are the same as other systems. [Next Section](#installation-of-the-required-components)

</details>





### ArchLinux
<details>
<summary>Details</summary>

If you are using the ArchLinux, you don't need to add a repository because you can get the latest Wine from the default repository.  
The only thing you should do is run the following command:

```Shell
sudo pacman -S wine winetricks zenity
```

The subsequent operations are the same as other systems. [Next Section](#installation-of-the-required-components)

</details>

### macOS

<details>
<summary>Details</summary>

Install Wine and Winetricks using Homebrew.  
The necessary libraries will also be installed at this time.  

> Press RETURN/ENTER to continue or any other key to abort:

When this message appears, the system is waiting for input.  
Press RETURN/ENTER key to resume the process.

```Shell
brew install --no-quarantine wine-stable winetricks zenity
```

<details>
<summary>Apple Silicon Macの場合</summary>

If your mac's CPU is Apple Silicon (m1, m2, etc), you need Rosetta 2 to use `wine` and `winetricks` commands.  
Install it using following command:

```Shell
softwareupdate --install-rosetta
```

> I have read and agree to the terms of the software license agreement. A list of Apple SLAs may be found here: https://www.apple.com/legal/sla/  
> Type A and press return to agree:

When this message appears, type `A` and press the Return key to continue the installation process.

After the installation, make sure that `wine` and `winetricks` commands are available.  
If Rosetta 2 isn't installed, a window which says like `Bad CPU type in executable.` will pop up.

<details>
<summary>Picture of the window</summary>

<img width="420" height="140" alt="Bad_CPU_type" src="https://github.com/user-attachments/assets/24dfce9b-1263-4d26-935c-01dcd6a3db01" />

</details>

</details>

The subsequent operations are the same as other systems. [Next Section](#installation-of-the-required-components)

***

</details>




## Installation of the required components.

Update the Winetricks to the latest version.
```Shell
winetricks --self-update
```

Install `cjkfonts` to resolve tofu characters, "□".   
To install the font and runtime separately, run the following command.  
If you want both together, see the tip below.
```Shell
winetricks cjkfonts
```

Next, install the runtime, `dotnet48`.  
`dotnet40` will also be automatically installed during this process.  

The process will proceed without doing anything, but it will generate a massive amount of logs and take a long time (about 10 minutes) to complete.  
In the meantime, download the various tools.
```Shell
winetricks -q dotnet48
```

> [!tip]
> Alternatively you can install fonts and runtime together. The command for that is as follows.
> ```Shell
> winetricks -q cjkfonts dotnet48
> ```

> [!tip]
> You can use GUI with following command if you prefer it.  
> But Your action is required.  
> Two installer windows, `dotnet40` and `dotnet48`, will appear.
> ```Shell
> winetricks cjkfonts dotnet48
> ```

## Download and extract various BMS tools

### BMSE

Download BMSE from the [Releases page](https://github.com/Nekokan/BMSE/releases) and extract it to your preferred location.  

> [!note]
> The tool for extracting ZIP files is installed by default.

### mBMplay

I also recommend to install the powerful viewer and its configuration tool, [mBMplay and mBMconfig](https://mistyblue.info/mbmplay.html), to test-playback of a chart you're editing.  
Although Linux binaries are available, we will download the **Windows 64-bit version** here.

When launched from BMSE with Wine, mBMplay also attempts to run with Wine, and song playback is possible.  
It will Work without your action other than the above set of operations.  
You don't need to install even `d3dx9` because the libraries are bundled by default.

> [!important]
> The full path for mBMplay cannot contain characters not included in ANSI encoding, such as Shift-JIS for Japanese system.

> [!warning]
> In mBMplay v3.24.0824.1, seeking through a song with a movie BGA causes the application to crash.  
> This issue occurs only when running the application via Wine.

</details>

### Other tools

<details>
<summary>Hidden because unrelated to BMSE</summary>

In the Wine environment described above, I have also confirmed that the following Windows-based BMS tools launch. (Confirmed only launch.)   
These tools should help to build an even more comfortable BMS production environment.  
However, since running them on Wine is not officially supported (and in many cases the issues are actually on Wine's side), you must not report them to the respective developers.

#### Correctly launch

* BMHelper (https://excln.github.io/bmhelper.html)
* BMX2WAV (https://childs.squares.net/program/bmx2wav/)
* Mid2BMS (https://mid2bms.net/)
* WoslicerIII (https://cerebralmuddystream.nekokan.dyndns.info/)
* プナイプナイえんそう (https://docs.google.com/spreadsheets/d/1F5-xosqAK8QbAQJtKRAyE_u1g-Adn7uf693MuO0DKFc/edit?gid=0#gid=0)
  * garbled characters on the file name -> Run `unzip -O sjis file.zip` to extract.
  * The window size is insufficient, so the contents on the right side are cut off. -> [Changing the fonts](#optionalchanging-the-fonts) will resolve.

</details>

## Run with Wine

> [!note]
> After above setup, only this operation is required.

Since the details differ depending on the system, I will write them separately.

### Ubuntu

<details>
<summary>Details</summary>

Right click on the BMSE.exe, and click on "Open with..."

<img width="377" height="103" alt="UbuntuRightClick(en)" src="https://github.com/user-attachments/assets/53ec3ddd-18eb-418e-99a8-f193b9a9efcd" />

Select "Wine Windows Program Loader" and click on "Open".  
You can turn on "Always use for this file type" if you prefer to run .exe by double-clicking.

<img width="435" height="563" alt="UbuntuOpenWith(En)" src="https://github.com/user-attachments/assets/a6d9827f-eecb-4591-8585-4b02d36fae10" />

Or if you prefer commands, use the following：

```bash
cd (BMSE_DIRECTORY)
wine BMSE.exe
```

SUCCESS! Have a superb creation life!
<img width="1360" height="768" alt="BMSE and mBMplay are running on Ubuntu" src="https://github.com/user-attachments/assets/3fa99e7b-91ff-4718-ada7-e5104fbb44c2" />

***

</details>



### ChromeOS

<details>
<summary>詳細</summary>

Move the BMS tools you want to use into the "Linux Files" folder.  
This time, I created a folder called "BMS-Tool" and moved the tools into it.  
(Note) The tools cannot start unless it is moved.

<img width="789" height="537" alt="ChromeOSでLinuxファイルに移動" src="https://github.com/user-attachments/assets/ff995e35-6683-45e5-be2d-acf5aa41680c" />

Right-click on BMSE.exe at the destination, and click on the "Wine Windows Program Loader".  
<img width="789" height="537" alt="ChromeOSでBMSEを右クリック" src="https://github.com/user-attachments/assets/0b934ec3-173a-4e57-a1ef-e7c35be0d1ab" />

Or if you prefer commands, use the following：

```bash
cd (BMSE_DIRECTORY)
wine BMSE.exe
```

<img width="960" height="540" alt="ChromeOSでBMSEとmBMplayが起動している様子" src="https://github.com/user-attachments/assets/e5468705-7ee1-4d50-af16-73d26b2190eb" />

SUCCESS! Fantastic!



***

</details>





### macOS

<details>
<summary>Details</summary>

Right click on the BMSE.exe using "Finder", select "Open With", and Click "Other...".
 
<img width="409" height="121" alt="MacOSでBMSE.exeを右クリック" src="https://github.com/user-attachments/assets/974824b8-1e82-4d7a-a179-e86984f263a4" />

Select "Wine Stable" and click "Open".  
You can check "Always Open With" if you prefer to run .exe by double-clicking.

<img width="619" height="447" alt="MacOSでWine Stableで開く" src="https://github.com/user-attachments/assets/25aa557d-e710-437c-873b-04f3ce313429" />

Or if you prefer commands, use the following:

```Shell
cd (BMSE_DIRECTORY)
wine BMSE.exe
```

<img width="960" height="540" alt="スクリーンショット 2026-01-22 22 18 57" src="https://github.com/user-attachments/assets/122e58a4-0ff0-48e9-9cb8-b43420c2dbc8" />

SUCCESS！ You are the BEST!

***

</details>

***

## Optional:Changing the fonts

The BMSE launched up to this point has jagged fonts that look a bit messy.  
Also, the font size is too large, causing the bottom to be cut off.  
Therefore, we will change the fonts.

Download the new fonts: “Ume UI Gothic” and “Ume Gothic”.

<details>
<summary>Debian/Ubuntu/ChromeOS</summary>

```
sudo apt update
sudo apt install fonts-horai-umefont
```
</details>

<details>
<summary>Fedora</summary>

```Shell
sudo dnf install horai-ume-uigothic-fonts horai-ume-gothic-fonts
```
</details>

<details>
<summary>ArchLinux</summary>

Install requirements to install `yay-bin`.

```Shell
sudo pacman -S --needed git base-devel
```

Install `yay-bin` to install the fonts on the [AUR](https://aur.archlinux.org/).

```Shell
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si
```

Install the new fonts `ttf-ume` using `yay` command.
```Shell
yay -S ttf-ume
```

</details>

<details>
<summary>macOS</summary>

I mirrored them under the license because the official page is not available.

* [umeulgothic.zip](https://github.com/user-attachments/files/24832166/umeulgothic.zip)
* [umegothic.zip](https://github.com/user-attachments/files/24832167/umegothic.zip)

Download and extract above ZIP files and install the fonts with GUI.

***
</details>

Next, we will edit the Wine registry.  
Specifically, we will configure ClearType and font replacement.  

Create a registry file for the changes. Its contents are as follows:

```FontSetting.reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Wine\Fonts\Replacements]
"MS UI Gothic"="梅UIゴシック"
"ＭＳ ゴシック"="梅ゴシック"

[HKEY_CURRENT_USER\Control Panel\Desktop]
"FontSmoothingType"=dword:00000002
```

I have prepared the file in advance.

* [FontSetting.txt](https://github.com/user-attachments/files/24955120/FontSetting.txt)

Run the following commands to download the file and apply its contents.
```Shell
URL="https://github.com/user-attachments/files/24955120/FontSetting.txt"
command -v wget >/dev/null 2>&1 && wget "$URL" || curl -OL "$URL"
wine regedit FontSetting.txt
rm FontSetting.txt
```

Before

<img width="1271" height="629" alt="レジストリ変更前のBMSE画面" src="https://github.com/user-attachments/assets/72d1f18f-2077-4a85-a372-44569172bd12" />

After

<img width="1271" height="629" alt="レジストリ変更後のBMSE画面" src="https://github.com/user-attachments/assets/cc6a17d3-bd0f-4e77-82ff-aca0dfdfd4b5" />

Not only the characters are smoother, and the vertical offset on the OBJ label and text breakage at the bottom of the right panel section have been fixed.

## Optional:Codecs

When previewing key sounds or playing back in the viewer, some audio or video files may not play.  
In such cases, install the codecs directly on the system itself.

The following packages and installation commands are likely to resolve the issue for each system. 

> [!tip]
> It is better not to install unnecessary packages.  
> Only If playback fails, it is better to install the packages one by one and test playback each time.

### Ubuntu

<details>
<summary>Details</summary>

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
<summary>Details</summary>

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
<summary>Details</summary>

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
<summary>Details</summary>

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

In most cases, Ogg Vorbis, FLAC, MP4, and other formats will play correctly.  
If playback fails, try installing the QuickTime codec. (Not confirmed.)

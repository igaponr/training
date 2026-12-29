# training

<!-- # Short Description -->

各種トレーニング

<!-- # Badges -->

[![Github issues](https://img.shields.io/github/issues/igapon50/training)](https://github.com/igapon50/training/issues)
[![Github forks](https://img.shields.io/github/forks/igapon50/training)](https://github.com/igapon50/training/network/members)
[![Github stars](https://img.shields.io/github/stars/igapon50/training)](https://github.com/igapon50/training/stargazers)
[![Github top language](https://img.shields.io/github/languages/top/igapon50/training)](https://github.com/igapon50/training/)
[![Github license](https://img.shields.io/github/license/igapon50/training)](https://github.com/igapon50/training/)

# Contributors

- [igaponr](https://github.com/igaponr)

<!-- CREATED_BY_LEADYOU_README_GENERATOR -->

# 開発環境
## Python
- Pythonの3.9系を使用する
- 対象のPythonインストーラーをダウンロードしてインストールする
- PycharmにPythonインタープリターで3.9.12を設定する
  - 以下のパッケージを入れた
  - selenium
  - webdriver-manager
  - webdrivermanager
  - pyperclip

### 参考
- [Python Windows環境でseleniumを動かすまで](https://qiita.com/yoshi-kin/items/e0a7336a288188913097)
- [Pythonで動作させるSelenium初期設定時の詰まりポイント](https://regardie.dev/post-3034)
- [webdriver_managerで自動的にSeleniumとChromeバージョンを一致させる](https://scr.marketing-wizard.biz/dev/webdriver-manager-selenium-chrome)
- [pip installでエラーになりインストールできない場合（Windows）](https://gammasoft.jp/support/pip-install-error/)
- [「WARNING: Failed to write executable ? trying to use .deleteme logic」という警告が発生しインストールに失敗する](https://yusu79.com/pip-install-failure-fix/)
- [【streamlit】windowsマシン上でpip install streamlit時、subprocess-exited-with-error発生時の対応方法](https://technoxs-stacker.hatenablog.com/entry/2023/04/28/000000)
- [pip listのWARNINGを消す](https://qiita.com/ti104110/items/c6e344df3f2d8285646c)

## Chocolaty

- Windowsキーを押す
- 検索ボックスに「cmd」と入力
- Ctrl + Shift + Enterを押す(管理者として実行)
- 以下のコマンドを実行する

```commandline:cmd.exe（管理者として実行）
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```


### 参考

- [chocolatey基本情報まとめ](https://qiita.com/NaoyaOura/items/1081884068fe3ea79570)


## PyCharm(統合開発環境)

- Windowsキーを押す
- 検索ボックスに「cmd」と入力
- Ctrl + Shift + Enterを押す(管理者として実行)
- 以下のコマンドを実行する

```commandline:cmd.exe（管理者として実行）
choco install pycharm-community
```

- 途中選択肢が出る場合は、すべてy + Enterする。
- 日本語化のために[Pleiadesプラグインをダウンロード](http://mergedoc.osdn.jp/)
- zipを解凍してsetup.exeを起動
- 日本語化するアプリケーションとして"C:\Program Files (x86)\JetBrains\PyCharm Community Edition 2020.3.3\bin\pycharm64.exe"を選択


### 参考

- [PyCharmインストール（Windows編）](https://startappdevfrom35.com/pycharminstallforwindows/)
- [pycharmの日本語化](https://qiita.com/y-sato19/items/46bc0f8c8f91f51564e0)
- [Git リポジトリをセットアップする](https://pleiades.io/help/pycharm/set-up-a-git-repository.html)


## Doxygen(Doxygen形式)

- Windowsキーを押す
- 検索ボックスに「cmd」と入力
- Ctrl + Shift + Enterを押す(管理者として実行)
- 以下のコマンドを実行する

```commandline:cmd.exe（管理者として実行）
choco install doxygen.install
```

- 途中選択肢が出る場合は、すべてy + Enterする。


### 参考

- [Doxygen.jp](http://www.doxygen.jp/)
- [Doxygen リファレンスメモ](https://cercopes-z.com/Doxygen/)


## PlantUML(java除く)

- Windowsキーを押す
- 検索ボックスに「cmd」と入力
- Ctrl + Shift + Enterを押す(管理者として実行)
- 以下のコマンドを実行する

```commandline:cmd.exe（管理者として実行）
choco install plantuml
choco install graphviz
```

- 途中選択肢が出る場合は、すべてy + Enterする。
- 以下のBATファイルで、拡張子puのファイルからUML図を作成する

```commandline:
@echo off
if "%1"=="" (
java -jar C:\ProgramData\chocolatey\lib\plantuml\tools\plantuml.jar C:\ProgramData\chocolatey\bin\dot.exe *.pu
) else (
java -jar C:\ProgramData\chocolatey\lib\plantuml\tools\plantuml.jar C:\ProgramData\chocolatey\bin\dot.exe %1
)
```

### 参考

- [PlantUML使い方メモ](https://qiita.com/opengl-8080/items/98c510b8ca060bdd2ea3)


## Selenium

- Windowsキーを押す
- 検索ボックスに「cmd」と入力
- Ctrl + Shift + Enterを押す(管理者として実行)
- 以下のコマンドを実行する

```commandline:cmd.exe（管理者として実行）
pip install chromedriver-binary
pip install selenium
pip install webdriver-manager
```


### 参考

- [【Selenium】ChromeDriverを自動更新するPythonライブラリが便利](https://yuki.world/python-selenium-chromedriver-auto-update/)
- [【Python/Selenium】ChromeDriverバージョンエラー対処法](https://yuki.world/python-chrome-driver-version-error/)


## python/AWS_S3
別リポジトリへ移行しました：
- [igaponr/aws-tools](https://github.com/igaponr/aws-tools)


## Python/Movie
別リポジトリへ移行しました：
- [igaponr/movie-tools](https://github.com/igaponr/movie-tools)


# python/Web_scraping
別リポジトリへ移行しました：
- [igaponr/web-scraping](https://github.com/igaponr/web-scraping)


# python/AWS_S3
別リポジトリへ移行しました：
- [igaponr/aws-tools](https://github.com/igaponr/aws-tools)


# python/Movie
別リポジトリへ移行しました：
- [igaponr/movie-tools](https://github.com/igaponr/movie-tools)

# XamDateTimeEditor でスピンの増減量を調整する

XamDateTimeEditor のスピンボタンの増減量を、30 分単位に変えるサンプルです。
`SpinIncrement` プロパティに `30m` を指定し、`SpinButtonDisplayMode` を `Always` にしてスピンボタンを常に表示します。

詳しい解説は、KB 記事「[XamDateTimeEditor でスピンの増減量を調整する](https://kb.jp.infragistics.com/?p=7273)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDateTimeEditor_Spin_CS/MainWindow.xaml): `Mask="hh:mm"` の XamDateTimeEditor に `SpinIncrement="30m"` を指定しています。

## 実行方法

Visual Studio でソリューション `XamDateTimeEditor_Spin_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 21.1 のアセンブリ (`InfragisticsWPF4.Editors.v21.1`) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

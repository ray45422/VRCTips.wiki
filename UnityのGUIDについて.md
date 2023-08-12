# GUIDとは

GUIDとはなにか、UnityでGUIDがどのように使用されているか書く

親のフォルダのパスも影響するっぽい。この先の内容は同じ階層にインポートした場合限定の話

# なぜGUIDがかぶるか

どういったことをするとGUIDがかぶって破滅を招くのかを書く

# UnityPackageをインポートしたときの処理

- A  
同じパスにファイルが存在している場合に真

- B  
同じGUIDのファイルが存在している場合に真

|A＼B|0|1
|-|-|-|
|0|パターン00|パターン01|
|1|パターン10|パターン11|

[検証に使ったファイル](https://github.com/ray45422/VRCTips/tree/main/UnityPackage)を置いておく
検証に使用したのはUnity 2019.4.31f

## パターン00

同じパスのファイルも、同じGUIDのファイルも存在しないパターン  
UnityPackageで指定されたファイルパスとGUIDでファイルが作成される  
![Pattern00](https://github.com/ray45422/VRCTips/assets/8531031/1e6503a4-29a5-4018-bb28-29152f6c4010)


## パターン01

同じパスにファイルは存在しないが、同じGUIDのファイルが存在するパターン  
特にインポート画面で警告などは出ないが新規GUIDが生成されてインポートされる  
![Pattern01](https://github.com/ray45422/VRCTips/assets/8531031/9f6cbb8e-79be-4a8b-a58c-a13e7fcc3960)  
インポートするとコンソールに以下のようなメッセージが出る  
```
GUID [c02b394947adec04abf83a61d94cd6bd] for asset 'Assets/Material1.mat' conflicts with:
  'Assets/Material.mat' (current owner)
Assigning a new guid.
```
`Material1.mat`を参照することを期待していた場合`Material.mat`を参照することになる

## パターン10

同じパスにファイルが存在しているが、異なるGUIDであるパターン  
以下のようなメッセージと画面が表示される  
```
Warning: File exists in project, but with different GUID. Will override existing asset which may be undesired.
```
```
This file is new or has changed.
```
![Pattern10](https://github.com/ray45422/VRCTips/assets/8531031/0057b9fe-d9b7-4a3e-8a9a-cff8229a0432)  
このままインポートした場合UnityPackage内に存在していたGUIDとファイル内容に置き換わる  
今まで`Material.mat`を参照していたファイルはその参照先を失う

## パターン11

同じパスにファイルが存在していて、同じGUIDであるパターン  
![Pattern11](https://github.com/ray45422/VRCTips/assets/8531031/73590e8f-69c0-48e6-ac4e-79f1e7228d09)  
ファイル内容が更新され、GUIDはそのまま


GUIDはファイルの参照として重要であるが、インポート時にはパスを優先して解決されるため参照が破壊されやすいので気を付けよう
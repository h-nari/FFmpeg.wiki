# 使用例

ffmpegで 動画ファイルをHLMファイル（LEDマトリックスモジュール用の動画ファイル）に変換する
コマンドの例を説明します。

## 標準的な例

    ffmpeg -i source.avi -vf lutyuv="y=gammaval(3)" -pix_fmt rgba -s 64x32 -y output.hlm

### -i source.avi

-i オプションで、入力の動画ファイルを指定します。    
ffmpegは動画ファイルの拡張子でフォーマットを決めます。    
.aviの他に .wmv .mp4 などのファイルも使用可能です。    

### -vf lutyuv="y=gammaval(3)"

ガンマ補正の指定です。コントラストが強調されます。
お好みで 2~3程度の値を指定してください。
`y=gammaval(1)`とすると、補正しないのと同じになります。

### -pix_fmt rbga

エンコーダに渡されるピクセルのフォーマットを指定します。
hlmフォーマットに出力する場合には、必ず付けてください。

### -s 64x32

出力する動画のサイズを指定します。
LEDモジュールのサイズに合わせてください。

### -y

出力する動画ファイルの同名のファイルが既に有っても、
確認せずに上書きします。

### output.hlm

出力する動画ファイルの指定です。
名前は自由ですが、拡張子を .hlm にすると
hlm形式のファイルが書かれます。

## RGBのビット配置を変更する例

LEDモジュールで、コネクタのRGBの信号がずれている場合があります。
例えば 
[LSLM-6432P4B](http://www.humblesoft.com/products/HSES-LMC/led_module.html)では、
本来RBGとならぶところ、BGRという配置になっています。　　　　

この場合 `-hlm_bits 2,0,1,5,3,4` というオプションを追加してやると、
この配置用のファイルが出力され、正しい色で表示されます。　　　
コマンド全体は、例えば次のようになります。

    ffmpeg -i source.avi -vf lutyuv="y=gammaval(3)" -pix_fmt rgba -s 64x32 -hlm_bits 2,0,1,5,3,4　-y output.hlm







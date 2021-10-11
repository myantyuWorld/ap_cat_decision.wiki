# 概要

毎朝、本社にはヤクルトさんが来られて、ヤクルトを売ってくれています。  
購入頻度の高い管理部が本社奥側にいて、気づくことができず、毎回声掛けしに行っています。
毎回面倒ですし、この問題をITっぽく解決してみよう、ということで以下のシステム構成で解決してみます。

今回は、環境構築・関連処理の実装編です。

<<TBD 今回の全体図>>

# 1. raspberrypi設定

まずは、raspberrypiをインストールします。詳細は割愛。   
その後、"motion"(*)をインストールします。motionは動体検知で写真撮影ができるモジュールですが、設定で検知した際、リクエストする  
curlを設定できます。この設定に、サーバー側PGを指定します(flaskのURL)  

(*) : [Motion](https://motion-project.github.io/index.html)

## motion設定

動体検知し、写真撮影した際にHTTPリクエストする設定を記述します  
以下のファイルに記述すると、動体検知のタイミングで設定したURLに画像つきでHTTPリクエストするようになります。  
/etc/motion/motion.conf   
```
on_picture_save curl -X POST -H -F "imageFile=@%f" http://hogehoge
```

# 2. server側設定

## 写真保存処理
次は、raspberrypiから送信された写真をサーバーに保存する処理を記述します。  
詳細は[Python と Flask で RESTful API を開発する](https://auth0.com/blog/jp-developing-restful-apis-with-python-and-flask/)などを参考に
写真を保存する処理を実装します。

## Yolov5プログラム起動処理

次は、"写真保存処理"を行った後、その画像を使用して、物体検出モデルであるYolov5を用いた解析処理を記述します。  
今回は、Flaskで実装したAPIがリクエストされたらその処理中にサブプロセスとして、Yolov5解析処理を動かすよう実装しました。  
※ 実装のやり方次第なので、ご自由に。  
詳細は、[Python subprocess](https://docs.python.org/ja/3/library/subprocess.html)  

## YoloV5解析処理

最後に、実際に画像を引数にして、YoloV5分析処理(*)を実行します。  
Yolov5についての詳細は「[yolov5](https://github.com/ultralytics/yolov5)」を参照（ダニエル・グレイグカッコいい）
[実行できるサンプルはこちら](https://ultralytics.com/yolov5)

(*) : すでに学習済みのモデルがあるので、今回はこちらを使用して実行してみます。
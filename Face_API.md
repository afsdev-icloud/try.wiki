# Face API （Mobile Vision API）

## 顔検出
* 顔検出は以前の Android FaceDetector.Face API を改良したもの。
* 画像やビデオにおける人間の顔の検出を向上させ、容易に編集できるように設計されている。　
* 異なる方向でも顔を検出できるため、対象の頭が横を向いていても検出できる。

* これは顔認識 APIではない。単純に人間の顔の領域を検出するだけの新しいAPIです。　
* 顔が一度視野から外れ再び戻ってきた場合、以前に検出された顔とは認識されない。

## 顔の検出
APIで人間の顔を検出した場合、顔オブジェクトが返される。
* getPosition() - 顔が検出された領域の左上の座標を返す
* getWidth() - 顔が検出された領域の幅を返す
* getHeight() - 顔が検出された領域の高さを返す
* getId() - 検出された顔に関連付けられた ID を返す

## 顔の状態検出
対象物の検出に加えて、この API ではさまざまな顔の状態を検出できる。
* getIsLeftEyeOpenProbability() - 左眼が開いている可能性を示す値(0/1)が返される
* getIsRighteyeOpenProbability() - 右眼が開いている可能性を示す値(0/1)が返される
* getIsSmilingProbability() - 笑顔である可能性を示す値(0/1)が返される

## 使い方
### ライブラリ導入
* build.gradleに次のコードを追加する  
```
    dependencies {
        compile 'com.google.android.gms:play-services-vision:7.8.0'
    }
```

### FaceDetectorクラスの生成
* 画像から顔を検出するためのオブジェクトを生成する
```
　　　　FaceDetector FaceDetector = new FaceDetector.Builder(this)
                                            .setTrackingEnabled(false) // 顔検出するだけなので無効にしておく
                                            .setLandmarkType(FaceDetector.ALL_LANDMARKS)
                                            .setMode(FaceDetector.ACCURATE_MODE)
                                            .build();
```
* setLandmarkType(int)  
  デフォルト：NO_LANDMARKS， ALL_LANDMARKSを設定することで検出精度が向上する
* setMode(int)  
  デフォルト：FAST_MODE， ACCURATE_MODEに設定することでより多くの顔を検出できる

### 顔検出の実行
```
    Bitmap bitmap = ... // 検出対象の画像を準備

    Frame frame = new Frame.Builder().setBitmap(bitmap).build();
    SparseArray<Face> faces = detector.detect(frame);

    for (int i = 0, size = face.size(); i < size; i++) {
        // 検出時の処理
    }
```



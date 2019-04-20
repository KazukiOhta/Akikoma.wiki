Welcome to the Akikoma wiki!

とりあえず参考にしたページのリンクを貼りまくります。
- [StackOverFlow 1画面に複数のUICollectionViewの実装方法](https://ja.stackoverflow.com/questions/22628/1%E7%94%BB%E9%9D%A2%E3%81%AB%E8%A4%87%E6%95%B0%E3%81%AEuicollectionview%E3%81%AE%E5%AE%9F%E8%A3%85%E6%96%B9%E6%B3%95)
- [[iPhone] UICollectionView で マス目表示
](https://i-app-tec.com/ios/collectionview.html)
- [Qiita 【Swift】コードを使った二つの画面遷移の方法](https://qiita.com/zlia_7/items/e99b77372d8c0f38d98b)
- [Xcode で Storyboard を使っていたら出てきた Auto Layout 警告の直し方](http://neos21.hatenablog.com/entry/2019/01/07/080000)
- [【Swift4】UIColorを#ffffffなどの16進数の文字列（Hex）で指定する方法](http://program-life.com/493)
- [2.25.1. ビット演算子 | 高度な演算子 | Swift](http://www.studiogalago.com/the-swift-programming-language/language-guide/advanced-operators/bitwise-operators/)
- [SetTitle とSetTitleColor](https://swift.tecc0.com/?p=677)
- [Qiita UIButtonのスタイルの変更方法まとめ](https://qiita.com/ryotakodaira/items/44e8f589172be4a4f3d1)
- [Qiita 【Swift】テキストフィールドをアラートに乗せる](https://qiita.com/wai21/items/8e0627e6b6c581fd714f)
- [Qiita Alertの基本](https://qiita.com/kitanoow/items/fbf58a943fb2cd1c2127)





よくあるエラー
```
2019-04-20 15:34:25.170770+0900 Akikoma[11818:706671] -[Akikoma.AkikomaEditViewController collectionView:numberOfItemsInSection:]: unrecognized selector sent to instance 0x7fb7a7d0b8c0
2019-04-20 15:34:25.174000+0900 Akikoma[11818:706671] *** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[Akikoma.AkikomaEditViewController collectionView:numberOfItemsInSection:]: unrecognized selector sent to instance 0x7fb7a7d0b8c0'
```
- ここで継承してなかったみたい。`class AkikomaEditViewController: UIViewController, UICollectionViewDataSource, UICollectionViewDelegate, UICollectionViewDelegateFlowLayout {
`

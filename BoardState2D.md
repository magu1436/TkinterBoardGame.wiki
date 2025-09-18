# BoardState2D
`BoardState2D` は主にボード上のオブジェクトの配置状況を管理するクラスです。  
内部は2次元配列のような構造を持っており、 `numpy.ndarray` のように要素にアクセスすることが可能です。  
座標の指定を前提として直感的に扱える多次元配列オブジェクトを目指して開発されました。  

# 要素の取得
基本的にこのモジュールの使用者が `BoardState2D` オブジェクトを作成することはありません。  
しかし、 `Board` オブジェクトが持つ `pieces` や `tiles` 属性は `BoardState2D` オブジェクトなので、 `BoardState2D` オブジェクトを操作する可能性があります。  
ここでは、 `BoardState2D` オブジェクトから要素を取得する方法について記載します。  
  
ボード上の `(2, 3)` の要素を取得したい場合は次のように記述します。  
```python
piece = board.pieces[2, 3]
```
`Coordinate` やタプルを用いて取得することもできます。
```python
coor = (2, 3)
piece = board.pieces[coor]

coor = Coordinate(2, 3)
piece = board.pieces[coor]
```
また、スライスの指定を用いて、特定の要素を取り出すこともできます。
```python
pieces = board.tiles[1:3, :2:2]
```

# イテレータ
`BoardState2D` オブジェクトはイテラブルなオブジェクトです。  
イテレートされた際は、オブジェクトが保持する全ての要素を一つずつ取り出して渡します。  
```python
for piece in board.pieces
    print(piece)
```
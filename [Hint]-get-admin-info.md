[SQL]
```
SELECT * FROM admin WHERE user_id = "?" and password = "?"
```


[PHP]
```
// SQLの準備＆実行
$sql = 'SELECT * FROM survey WHERE code = :code';
// 準備
$stmt = $dbh->prepare($sql);
$stmt->bindParam(':code', $code, PDO::PARAM_INT);
// 実行
$stmt->execute();
```
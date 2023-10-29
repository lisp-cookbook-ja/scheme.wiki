<!-- (ctime 1227425943 cuser nil mtime 1227425944 muser nil) -->
[[文字列]] [[R6RS]]

# 文字と Unicode スカラー値を相互変換する


```scheme
(import (rnrs))

(char->integer (string-ref "a" 0)) ; => 97
(string (integer->char 97)) ; => "a"
```


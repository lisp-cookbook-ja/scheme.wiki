<!-- (ctime 1227883231 cuser nil mtime 1228348833 muser nil) -->
[[ライブラリ]] [[R6RS]]

特定の識別子だけを [[$$r6rs import]] するには import の only 節に所望の名前を列挙する。


```scheme
(import (only (srfi :13) string-trim))
```

特定の識別子だけを import 対象から除外したい場合には except 節を使う。


```scheme
(import (except (rnrs) equal?)
	(srfi :47))
```


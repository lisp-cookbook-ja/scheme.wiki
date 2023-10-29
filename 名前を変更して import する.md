<!-- (ctime 1227883697 cuser nil mtime 1228348785 muser nil) -->
[[ライブラリ]] [[R6RS]]

名前を変更して [import](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-10.html#node_idx_268) するには rename 節を使う。


```scheme
(import (rnrs)
	(rename (srfi :61)
		(cond general-cond)))
```

単純に識別子に接頭辞をつけたい場合には prefix 節が使える。


```scheme
(import (rnrs)
	(prefix (srfi :71) srfi-71:))
```


<!-- (ctime 1227884232 cuser nil mtime 1228348740 muser nil) -->
[[ライブラリ]] [[R6RS]]

名前を変更して [export](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-10.html#node_idx_270) するには[[名前を変更して import する]]場合と同様に rename 節を使うことができる。


```scheme
(library (my-lib)
  (export (rename srfi-61:cond cond)
	  (rename srfi-87:case case)
	  ...)
  (import (rnrs)
	  (prefix (srfi :61) srfi-61:)
	  (prefix (srfi :87) srfi-87:))
  )
```

prefix 節を使うことはできない。


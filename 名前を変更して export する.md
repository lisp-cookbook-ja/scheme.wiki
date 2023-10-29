<!-- (ctime 1227884232 cuser nil mtime 1228348740 muser nil) -->
[[ライブラリ]] [[R6RS]]

名前を変更して [[$$r6rs export]] するには[[名前を変更して import する]]場合と同様に rename 節を使うことができる。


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


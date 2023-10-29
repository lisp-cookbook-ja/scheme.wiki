<!-- (ctime 1229999208 cuser nil mtime 1230013773 muser nil) -->
[[プラットフォーム固有の情報]]

(rnrs bytevectors) の[[$$r6rs native-endianness]]によりbig endianかlittle endianかを知ることができる。


```scheme
(import (rnrs bytevectors))

(native-endianness)
;=> おそらくbigかlittle
```

ただし、big, little以外の値が返らないことが保証されているわけではない。
(例えばARMはモードによってdoubleをbig endianでもlittle endiandでもない
形式で格納することがあるが、そういう場合にnative-endiannessがどういう
シンボルを返すべきかは規定されていない。 Cf. [R6RS Formal comment #58](http://www.r6rs.org/formal-comments/comment-58.txt))

より正確にメモリ上の表現を知りたい場合は、
[[$$r6rs bytevector-u32-native-ref]]や
[[$$r6rs bytevector-ieee-double-native-ref]]などを使って
バイトベクタによるネイティブ表現を直接読み書きすれば良い。


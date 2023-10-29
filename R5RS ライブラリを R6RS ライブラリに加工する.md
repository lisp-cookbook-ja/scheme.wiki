<!-- (ctime 1227885126 cuser nil mtime 1228348606 muser nil) -->
[[ライブラリ]] [[マクロ]] [[R6RS]]

R5RS ライブラリを R6RS ライブラリとして利用する場合、多くは、もとのソースコードに対して


```scheme
(library (htmlprag)
  (export ...)
  (import (rnrs) ...)

  ;; copy the original source code here
  ...
  )
```

のように適切な [library](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-10.html#node_idx_266) / [import](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-10.html#node_idx_268) / [export](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-10.html#node_idx_270) を指定してやればよい。

何らかの理由でもとのソースコードには手をつけず外部の別ファイルとして置いておきたい場合には


```scheme
(library (util include)
  (export include)
  (import (rnrs))

  (define-syntax include
    (lambda (x)
      (define (%include ctxt filename)
	(call-with-input-file filename
	  (lambda (p)
	    (let loop ((exp (read p))
		       (rs '()))
	      (if (eof-object? exp)
		  (reverse rs)
		  (loop (read p) (cons (datum->syntax ctxt exp) rs)))))))
      (syntax-case x ()
	((ctxt filename)
	 #`(begin #,@(%include #'ctxt (syntax->datum #'filename)))))))
  )
```

のようなライブラリを用意しておき、


```scheme
(library (htmlprag)
  (export ...)
  (import (rnrs) (util include) ...)

  (include "/path/to/original/htmlprag")
  )
```

のようにするとよい。


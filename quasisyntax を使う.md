<!-- (ctime 1228352468 cuser nil mtime 1228352468 muser nil) -->
[[R6RS]] [[マクロ]]

[quasisyntax](http://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-13.html#node_idx_1154)（#`）を使うと[[構文キーワード]]で例に挙げた case/pred を補助マクロを使わずに定義できる。 quasisyntax は [quote](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_idx_362) に対する [quasiquote](http://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_idx_768) のようなもので [unsyntax](http://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-13.html#node_idx_1156) （#,)、 [unsyntax-splicing](http://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-13.html#node_idx_1158) （#,@）を使ってテンプレート中に式を埋め込むことができる。


```scheme
(define-syntax case/pred
  (lambda (x)
    (syntax-case x ()
      ((_ x c cs ...)
       #`(let ((v x))
	   #,(let loop ((c #'c) (cs #'(cs ...)))
	       (if (null? cs)
		   (syntax-case c (else)
		     (((p1 p2 ...) expr ...)
		      #'(if (or (p1 v) (p2 v) ...)
			    (begin #t expr ...)))
		     ((else expr ...)
		      #'(begin (if #f #f) expr ...)))
		   (syntax-case c ()
		     (((p1 p2 ...) expr ...)
		      #`(if (or (p1 v) (p2 v) ...)
			    (begin #t expr ...)
			    #,(loop (car cs) (cdr cs))))))))))))
```

また、この定義では else 節のない場合に余計な (if #f #f) が生成されないようになっている。

同様のことは [with-syntax](http://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-13.html#node_idx_1152) を使っても可能である（R6RS Standard Libraries 参照）。


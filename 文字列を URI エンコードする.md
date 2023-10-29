<!-- (ctime 1228696992 cuser nil mtime 1230361031 muser nil) -->
[[R6RS]] [[文字列]] [[Web]]

[string->utf8](http://www.r6rs.org/final/html/r6rs-lib/r6rs-lib-Z-H-3.html#node_idx_184) で文字列を一旦 UTF-8 バイト列に変換したうえで処理を行えばよい。


```scheme
(import (rnrs))

(define uri-unreserved-char-sv?
  (let ((unreserved-char-svs (map char->integer
				  (string->list
				   "abcdefghijklmnopqrstuvwxyz¥
                                    ABCDEFGHIJKLMNOPQRSTUVWXYZ¥
                                    0123456789-._‾"))))
    (lambda (sv)
      (and (memv sv unreserved-char-svs) #t))))

(define (uri-encode str)
  (let ((svs (bytevector->u8-list (string->utf8 str))))
    (call-with-string-output-port
     (lambda (p)
       (for-each
	(lambda (sv)
	  (cond ((uri-unreserved-char-sv? sv)
		 (display (integer->char sv) p))
		(else
		 (display "%" p)
		 (display (number->string sv 16) p))))
	svs)))))

(uri-encode "逆引き Scheme") ; => "%e9%80%86%e5%bc%95%e3%81%8d%20Scheme"
```

----

# デコード


```scheme
(import (rnrs base)
        (rnrs control)
        (rnrs io ports)
        (rnrs io simple)
        (rnrs bytevectors))

(define (uri-decode str)
  (define digit->integer
    (lambda (c)
      (cond
        ((char<=? #\0 c #\9) (- (char->integer c) (char->integer #\0)))
        ((char<=? #\a c #\f) (+ 10 (- (char->integer c) (char->integer #\a))))
        ((char<=? #\A c #\F) (+ 10 (- (char->integer c) (char->integer #\A))))
        (else #f))))
  (define percent-filter
    (lambda (in out err)
      (let loop ((c (peek-char in)))
        (and (not (eof-object? c)) (char=? c #\%)
          (let* ((cp (get-char in)) (c1 (get-char in)) (c2 (get-char in)))
            (cond
              ((eof-object? c1) (put-char err cp))
              ((eof-object? c2) (put-char err cp) (put-char err c1))
              (else
                (let ((i1 (digit->integer c1)) (i2 (digit->integer c2)))
                  (cond
                    ((and i1 i2)
                      (put-u8 out (+ (* 16 (digit->integer c1)) (digit->integer c2)))
                      (loop (peek-char in)))
                    (else
                      (put-char err cp)
                      (put-char err c1)
                      (put-char err c2)))))))))))
  (define filter
    (lambda (in out)
      (let loop ((c (peek-char in)))
        (when (not (eof-object? c))
          (if (char=? c #\%)
            (put-string out
              (bytevector->string
                (call-with-bytevector-output-port
                  (lambda (op) (percent-filter in op out)))
                (make-transcoder (utf-8-codec))))
            (let ((c (get-char in)))
              (cond
                ((char=? c #\+) (put-char out #\space))
                (else (put-char out c)))))
          (loop (peek-char in))))))
  (call-with-port (open-string-input-port str)
    (lambda (in)
      (call-with-string-output-port
        (lambda (out) (filter in out))))))

(uri-decode "%e9%80%86%e5%bc%95%e3%81%8d%20Scheme") ; => "逆引き Scheme"
```


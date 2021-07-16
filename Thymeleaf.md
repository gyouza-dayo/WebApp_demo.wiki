
## メッセージ式 #{...}  

.propertiesファイルなどの外部定義ファイルからメッセージを取り出す。  
.htmlファイルと**同じファイル名**の.propertiesファイルが参照される。

* hello.propreties  
`morning=おはようございます`  

* hello.html  
`<p th:text="#{morning}">おはようございます</p>`  

＊実践しようとして #{moening} とスペルミスをしたら画面には以下のように表示された！  
??moening_ja??

### メッセージの国際化  

クライアントからのAccept-LanguageHTTPリクエストヘッダで指定します。  
指定された言語に対応したプロパティファイルがなかった場合は、ロケールなしの「hello.properties」が使われます。  

hello_en_US.properties  
`morning=Good morning` 



***
参考：
> https://masatoshitada.hatenadiary.jp/entry/2016/12/11/100528

> https://qiita.com/sukezane/items/66b70382492d32539b3e

> https://www.fixes.pub/program/287190.html
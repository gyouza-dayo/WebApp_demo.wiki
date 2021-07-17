
***

## メッセージ式 #{...}
.propertiesファイルなどの外部定義ファイルからメッセージを取り出す。  
<br>

1. 外部定義用の.propertiesファイルを作成する
   * messages.propreties  
`morning=おはようございます`
<br>

2. application.propertiesに 1. で作成した外部定義ファイルを定義する
   * application.properties  
`spring.messages.basename=messages`  
`spring.messages.cache-duration=-1`  
`spring.messages.encoding=UTF-8`
<br>

3. Thymeleafテンプレートファイルで、メッセージ式に外部定義したkeyを指定する
   * hello.html  
`<p th:text="#{morning}">おはようございます</p>`
<br>

＊application.properties に未定義のまま実行したら画面の以下のように表示された！  
??moening_ja??
<br><br>


### メッセージの国際化  

リクエスト元の言語に対応した.propertiesファイルからメッセージを取り出す事が出来る。  

クライアントから送られた Accept-LanguageHTTPリクエストヘッダ の値に対応した「ファイル名 **_ロケール値** .properties」が読み込まれる。  
指定された言語に対応した.propertiesファイルが無かった場合は、ロケールなしの「ファイル名.properties」が読み込まれる。  

* messages_en_US.properties  
`morning=Good morning`  
<br>

***
参考：
> https://masatoshitada.hatenadiary.jp/entry/2016/12/11/100528

> https://qiita.com/sukezane/items/66b70382492d32539b3e

> https://www.fixes.pub/program/287190.html
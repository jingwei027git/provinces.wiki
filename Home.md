# Simple Countries & Provinces for TAIWAN

## Provinces data

這個州/省/縣/市 主要提供為地址選擇器使用，例如選了「美國」然後第二層就會需要去選州；或選了「台灣」第二層就需要選縣或市；或選了「中國」第二層就需要選省或直轄市等...。以下為 JSON 結構說明：

* name
  * common - 國際名稱 (英文)
  * native
    * key: lang - 所屬的語系
      * common - 該語系的名稱
* cca2 - 二碼的代碼
* translations
  * key: lang - 其它語言的語系
    * common - 其它語言的名稱

## Examples

`{`  
　`"name": {`  
　　`"common": "Guangdong Province",`  
　　`"native": {`  
　　　`"zh_CN": {`  
　　　　`"common": "广东省"`  
　　　`}`  
　　`}`  
　`},`  
　`"code": "GD",`  
　`"translations": {`  
　　`"zh_TW": {`  
　　　`"common": "廣東省"`  
　　`},`  
　　`"ja_JP": {`  
　　　`"common": "広東省"`  
　　`}`  
　`}`  
`}`
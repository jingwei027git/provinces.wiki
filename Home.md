# Provinces [US,CA,TW,CN]

## Provinces data

這個州/省/縣/市 主要提供為地址選擇器使用，例如選了「美國」然後第二層就會需要去選州；或選了「台灣」第二層就需要選縣或市；或選了「中國」第二層就需要選省或直轄市等...。

國家包含 {美國, 加拿大, 台灣, 中國}, 以下為 JSON 結構說明：

* name
  * common - 國際名稱 (英文)
  * native
    * key: lang - 所屬的語系
      * common - 該語系的名稱
* countryCca2 - 屬於那一個國家的二碼代碼
* cca2 - 二碼的代碼
* translations
  * key: lang - 其它語言的語系
    * common - 其它語言的名稱

## Examples

```
{
	"name": {
		"common": "Florida",
		"native": {
			"en_US": {
				"common": "Florida"
			}
		}
	},
	"cca2": "FL",
    "country": "US",
	"translations": {
		"zh_CN": {
			"common": "佛罗里达州"
		},
		"zh_TW": {
			"common": "佛羅里達州"
		},
		"ja_JP": {
			"common": "フロリダ州"
		}
	}
}

{
	"name": {
		"common": "New Taipei City",
		"native": {
			"zh_TW": {
				"common": "新北市"
			}
		}
	},
	"cca2": "31",
    "country": "TW",
	"translations": {
		"zh_CN": {
			"common": "新北市"
		},
		"ja_JP": {
			"common": "新北市"
		}
	}
}

{
	"name": {
		"common": "Guangdong Province",
		"native": {
			"zh_CN": {
				"common": "广东省"
			}
		}
	},
	"cca2": "GD",
    "country": "CN",
	"translations": {
		"zh_TW": {
			"common": "廣東省"
		},
		"ja_JP": {
			"common": "広東省"
		}
	}
}
```


## Java parse
1. 若需要轉成物件, 可使用 CountryData.java & ProvinceData.java
1. 轉成物件代碼, 可參考

   ```
   final InputStream jsonIs = getClass().getResourceAsStream("countries.json");
   final CountryData[] objArray = new Gson().fromJson(InputStreamUtils.getContentsAsString(jsonIs), CountryData[].class);
   Arrays.asList(objArray).forEach(obj -> {
       System.out.println(obj);
   });
   ```
1. UI參考

   ![UI](https://drive.google.com/uc?id=0BzJz_ZE1S5dodGU0US1VODBkeFk)

## Reference
1. [GitHub mledoze/countries](https://github.com/mledoze/countries)
1. [Wiki 中華人民共和国の行政区分](https://ja.wikipedia.org/wiki/%E4%B8%AD%E8%8F%AF%E4%BA%BA%E6%B0%91%E5%85%B1%E5%92%8C%E5%9B%BD%E3%81%AE%E8%A1%8C%E6%94%BF%E5%8C%BA%E5%88%86)
1. [Wiki Provinces_of_China](https://en.wikipedia.org/wiki/Provinces_of_China)
1. [中華郵政](http://www.post.gov.tw/post/internet/Postal/index.jsp?ID=208)
1. [Wiki カナダの州](https://ja.wikipedia.org/wiki/%E3%82%AB%E3%83%8A%E3%83%80%E3%81%AE%E5%B7%9E)
1. [美國州名譯名一覽表](http://catweb.ncl.edu.tw/class2007/b12_ref06.pdf)
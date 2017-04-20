# TOC
* [venraastool.goods_keywords](#venraastoolgoods_keywords)
* [venraastool.recomd](#venraastoolrecomd)

### venraastool.goods_keywords
#### Syntax 
`goods_keywords(paramJson, cbf)`
* **paramJson**  
  The object to be sent that controls response result.
  * **token**  
  The short code stands for a company.
  * **gid**  
  The target goods ID to be extracted.
* **cbf**  
  A function to be executed once the client is getting the response.
#### Example
```
var p = {};
p.token='${TOKEN}';
p.gid='5742934';

venraastool.goods_keywords(p, function(r){ console.log(r); });
``` 

### venraastool.recomd
#### Syntax
`venraastool.recomd(paramJson, cbf)`
* **paramJson**  
  The object to be sent that controls recommendation result.
  * **token**  
  The short code stands for a company.
  * **rec_type**  
  The recommendation type.
  * **rec_pos**  
  The recommendation position.
  * **uid**  
  Current user ID.
  * **gid**  
  The target goods ID to be extracted.
  * **categ_code**  
  The target goods category code.
  * **goods_keywords**  
  An array of keyword objects which increase ranking score, e.g. `[{"value":"s","score":1.0}]`
  * **[device](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-device-type)**  
  * **topk**  
* **cbf**  
  A callback function to be executed once the client gets the response.
#### Example
```
var p = {};
p.token = '${TOKEN}';
p.rec_type = 'AlsoView';
p.rec_pos = 'gop';
p.gid = '5742934';
p.categ_code= '328208';
p.goods_keywords = [{'value':'s','score':1.0}];
p.device = 'pc';
p.topk = 10;

venraastool.recomd(p, function(r){ console.log(r); });
```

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
  * **rec_pos**
  * **uid**
  * **gid**
  * **categ_code**
  * **goods_keywords**  
    `[{"value":"灰","score":1.0},{"value":"男","score":1.0}]`
  * **device** 
  * **topk**
* **cbf**  
  A function to be executed once the client is getting the response.
#### Example
```
var p = {};
p.token = '${TOKEN}';
p.rec_type = rec_type;
p.rec_pos = rec_pos;
p.uid = uid;
p.gid = gid;
p.categ_code = categ_code;
p.device = device;
p.topk = 10;	

venraastool.recomd(p, function(r){ console.log(r); });
```

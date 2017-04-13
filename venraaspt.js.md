### venraastool.goods_keywords
#### Syntax 
`goods_keywords(paramJson, cbf)`
* **paramJson**  
  The value to convert to a JSON string
* **cbf**  
  A function to be executed once the client is getting the response.
#### Example
```
var p = {};
p.token='5guOvNnKn2';
p.gid='5742934';

venraastool.goods_keywords(p, function(r){ console.log(r); });
``` 
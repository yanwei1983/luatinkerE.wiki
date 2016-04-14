`c++:`  
`int call_c_function(std::function<int(int)> func)`  
`{`  
   `return func(1);`  
`}`  
 
`lua:`  
`local function localtest(intval)`  
	`return intval;`  
`end`  

`1 == call_c_function(localtest);`  
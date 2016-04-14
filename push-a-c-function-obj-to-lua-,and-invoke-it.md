`c++:`  
`std::function<int(int)> get_c_function()`  
`{`  
	`auto func = [](int v)->int`  
	`{`  
		`return v + 1;`  
	`};`  
	`return std::function<int(int)>(func);`  
`}`  
 

`lua:`  
`local c_func = get_c_function();`  
`return c_func(1) == 2;`  
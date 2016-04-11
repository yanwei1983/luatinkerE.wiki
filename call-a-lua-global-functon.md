`int b = lua_tinker::call<int>(L, "lua_test2", 1);`

`int c = 0;`  
`double d = 0.0;`  
`char e = 0;`  
`float f = 0.0;`  
`std::string g;`  
`std::tie(c, d, e, f, g) = lua_tinker::call< std::tuple<int, double, char, float, std::string> >(L, "lua_test3");`  
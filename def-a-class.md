`//def a class, true for register shared_ptr<ff_base>  `  
`lua_tinker::class_add<ff_base>(L, "ff_base", true);  ` 

`//def a class  `  
`lua_tinker::class_add<ff>(L, "ff", true);  `

`//ff inherit ffbase  `  
`lua_tinker::class_inh<ff,ff_base>(L);  `
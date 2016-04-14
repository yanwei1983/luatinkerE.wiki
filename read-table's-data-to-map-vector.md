		`std::string luabuf =`
			`R"(`
				`g_ChargePrizeList = `
				`{`
					`[1] = {charge = 1000, itemtype=1,},`
					`[2] = {charge = 3000, itemtype=2,},`
					`[3] = {charge = 6000, itemtype=3,},`
					`[4] = {charge = 10000, itemtype=4,},`
					`[5] = {charge = 30000, itemtype=5,},`
					`[6] = {charge = 50000, itemtype=5,},`
				`};`
			`)";`
		`lua_tinker::dostring(L, luabuf.c_str());`
		`std::map<int, std::map<std::string, int> > test_map = lua_tinker::get< decltype(test_map) >(L, "g_ChargePrizeList");`

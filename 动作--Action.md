## 所有动作 \<Action\>
| 动作 | 类型 | 格式 |
| --- | --- | --- |
setvars() | 设置变量 | object{name:\<Var\>}/ array[{name:name,value:\<Var\>}] 
js() | 运行JS代码  | exp
gesture() | 单指手势  | array[<Action>]
click() | 点击 | object\<location\>
## 额外属性 
| code | 作用 | 格式 |
| --- | --- | --- |
`.d() ` | 动作执行延迟,单位ms | number / string'ms/s/m/h'
`.run` | 动作执行  | 
`.then()` | 动作结束后执行 | object<Action>
`.then_js()` | 动作结束后执行运行JS代码动作 | exp

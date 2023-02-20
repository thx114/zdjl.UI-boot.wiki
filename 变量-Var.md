## 所有变量 \<Var\>
| code | 名称 | 数据类型 | ui效果 | 基础属性 | 格式 |
| --- | --- | --- | --- | --- | --- |
| string() | 字符串 | String | 输入框<string> | value | string / exp |
| number() | 数值 | Number | 输入框<number> | number | number / exp |
| bool() | 布尔值 | Bool | 单选框<bool> | value | bool / exp |
| text() | 文本 | text() | 文本显示 | textContent | string / exp |
| button() | 按钮 | button() | 按钮 | buttonText | string / exp |
| object() | 对象 | object() | 可包含其他变量的一个区域 | objectVars | 同servar: object{name:\<Var\>} / array[{name:name,value:\<Var\>}]
| image() | 图片 | image() | 图片显示 | imageData | object{base64:<base64data>}
| color() | 颜色 | String | 颜色设置 | color | string<#000000> / exp |
| xy() | 位置 | xy() | 坐标设置 | location | object\<location\>|
| area() | 区域 | area() | 区域设置 | screen_area | [x] |
| jscode() | 函数 | jscode() | 键入函数 | js_function | [x] |
| action() | 脚本动作 | action() | 设置动作 | script | object\<Action\> |
| condition() | 运行条件 | condition() | 设置运行条件 | condition | object\<condition\>
| Switch() | 开关 | button() | on/off动效开关 | SwitchVarName, size?, AnimationTime? | string,number,number
| n() | 换行 | text() | 换行 |
| location() | 坐标 | <location> | | x,y | number / string<num%> , number / string<num%>
| Ba() | 动效按钮 | button() | 动效按钮 | idname,JS,Imgs,size?,AnimationTime? | string, exp , array[string HTML\<img\>],number,number
| textlist() | 提示列表 | object(text()) | 绿/红色的多条条件提示信息 | object | {exp 函数表达式条件: ['提示信息文本',bool] / ['满足提示文本',"不满足提示文本",0] }

## 额外属性
| code | 功能 | 格式 |
| --- | --- | --- |
| **通用** |  |  |
`.val() ` | 设置 变量本体属性 参数为空时返回初始值 | any 
`.id` | 返回 id  | string  
`.name` | 返回 变量名  | string  
`.Mother` | 返回 父变量 | object \<Var\>  
`.R` | 返回 全局变量路径  | string  
`.textT()` | 设置 上文字 | string / exp
`.textB()` | 设置 下文字 | string / exp
`.textL()` | 设置 左文字 | string / exp
`.textR()` | 设置 右文字 | string / exp
`.w()` | 设置 显示宽度 | number / exp / "auto"
`.g()` | 设置 撑满剩余空间 | number / exp
`.h()` | 设置 隐藏变量显示 | bool / exp
`.BGcolor()` | 设置 背景颜色 | string / exp
`.BGimg()` | 设置 背景图片 | object \<image\> / exp
`.xy()` | 变量依靠位置 | 'left' / 'right' / 'center' 
`.s` | 显示变量 > false 
`.m` | 变量必须输入 > true 
`.sync` | 变量改动实时设置值 > false
`.t` | 变量名或 textL 显示 > false
`.ww` | 显示宽度 > 100 
`.wa` | 显示宽度 > "auto"
`.set` | 立即设置变量 |

||
| **按钮** | 
`.C()` | 设置 按下后关闭界面 | bool
`.c` | 按下后关闭界面 > false
`.js()` | 设置 按下后运行JS代码 | exp / string
`.action()` | 设置 按下后的动作 | object <Action>
`.style()` | 设置 按钮外观 | string
||
| **键值对象** |  
`.apply` | 添加变量，与本体属性添加方法一致 | object { [name]:[object \<Var\>] }
`.push` | 添加变量，与本体属性添加方法一致 | object { [name]:[object \<Var\>] }
`.length` | 获取子变量数量 | 返回 number
||
| **字符串** | 
`.list()` | 设置 从列表选择 | array / exp
||
| **文本** | 
`.color()` | 设置 文字颜色 | string / exp
`.size()` | 设置 文字大小 | number / exp
||
| **脚本动作** | 
`.xys` | 获取坐标/坐标列表 | 
||
| **运行条件** | 
`.x` | 获取单个运行条件的x值 | 
`.y` | 获取单个运行条件的y值 | 
`.colors` | 获取所有颜色 | 返回 string[] 或 string |
`.xys` | 获取多运行条件的所有xy值 | 返回 array
`.conditions` | 获取多运行条件 | 返回 array


   

| code | 作用 | 格式 |
| --- | --- | --- |
`exp()` | 将 exp 转换成合适输入 | exp
`getid()` | 获取一个不在 all(变量id池) 中的id | 
`color()` | 在输入参数大于1时，返回condition:colorFound(color,x,y,similarPercent) | string,number/num%,number/num%,number
`form().remove()` | 从一个object\<Var\>中删除name为指定文字的子变量 | object\<Var\> , string 
`Delete()` | 返回一段markdown文本，内容为一个按钮，触发`form().remove()`动作,最后一个参数是额外js字符串 | object\<Var\> , string , string

# 简介

## 关联数组

关联数组使用字符串作为下标，而不是数字。
[数组][arrays] 概念中描述的一切同样适用于关联数组，只是有几处小差别。
一般来说，我们使用“键”这个术语，而不是“下标”：关联数组把键映射到值。

### 声明关联数组

与数组不同，关联数组**必须**先声明。
使用`declare`的`-A`选项（在函数里则是`local`）：

```bash
declare -A mymap

myfunc() {
    local -A my_local_map
    # ...
}
```

### 初始化关联数组

键值对写在括号内的列表中：

```bash
mymap=([first]=foo [second]=bar [third]=baz)
declare -p mymap
```

它会输出：

```
declare -A mymap=([second]="bar" [first]="foo" [third]="baz")
```

~~~~exercism/note
请注意，关联数组是**无序的**。
~~~~

声明和初始化可以在同一行完成。

```bash
declare -A mymap=([first]=foo [second]=bar [third]=baz)
```

在较新的 Bash 版本中，初始化可以使用`(key value key value ...)`列表。

```bash
declare -A mymap=(first foo second bar third baz)
```

~~~~exercism/caution
这种`(key value ...)`语法要求复合赋值中的各个词彼此分开，因此直接展开另一个数组在 Bash 5.3+ 中**不会**按预期工作：

```bash
kv=(first foo second bar)
declare -A m=("${kv[@]}")
declare -p m
# => declare -A m=(["first foo second bar"]="")
```

Bash 没有把`"${kv[@]}"`拆成交替的键和值，而是把整个展开当作一个键，其值为空（如果`kv`为空，还会因`bad array subscript`而失败）。
要从索引数组填充关联数组，可以每次取两个下标来遍历它，并显式赋值每一对。
~~~~

### 访问值

访问元素使用与数字索引数组相同的语法：`${mymap[$key]}`。

关联数组的键不会在算术上下文中求值。
需要使用通常的参数展开语法（即`$`）。

### 检查键是否存在

使用`-v`测试，类似于[数字索引数组][arrays]：

```bash
if [[ -v mymap[$key] ]]; then
    echo "$key is in the map"
fi
```

这能区分不存在的键和值为空字符串的键。

### 给关联数组赋值

赋值使用与数字索引数组相同的语法：

```bash
mymap[$key]="$value"
```

### 删除键

使用`unset`命令，正如你在[数组][arrays]概念中看到的那样。

```bash
unset 'mymap[$key]'
```

~~~~exercism/note
单引号会阻止 _shell_ 展开`$key`，因此`unset`接收到的是字面文本`mymap[$key]`。
然后`unset`命令自己在确定要删除哪个元素时会展开`$key`。
这样也能让包含空格或通配符字符的键保持完整。
~~~~

### 统计键的数量

键值对的数量可以通过与数组长度相同的语法得到：

```bash
echo "${#mymap[@]}"
```

### 遍历

你可以使用`for value in "${mymap[@]}"`循环来遍历。
不过，通常你还会希望同时拿到与值对应的键。

使用我们在[数组][arrays]概念中见过的`"${!mymap[@]}"`语法。

```bash
for key in "${!mymap[@]}"; do
    echo "$key -> ${mymap[$key]}"
done
```

它会输出

```
second -> bar
first -> foo
third -> baz
```

记住，键是没有顺序的。

[arrays]: https://exercism.org/tracks/bash/concepts/arrays

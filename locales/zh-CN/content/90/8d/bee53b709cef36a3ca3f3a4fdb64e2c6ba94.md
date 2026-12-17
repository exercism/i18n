# 提示

## 通用

- 每个过程都返回一个过程，所以它的函数体就是一个`lambda`。
- `lambda`可以使用外层过程的形参：正是这一点让它成为闭包。
- 变换会把新坐标作为一个数组返回，所以用`car`取出第一个，用`cdr`的`car`取出第二个。
  [数组概念][concept-lists]的`about.md`里介绍了`cadr`，它是这一步的快捷写法。
- [R6RS 中关于过程的一节][ref-r6rs-lambda]介绍了`lambda`。

## 1. 平移坐标

- `lambda`接收点的坐标，而平移的距离来自`translate2d`自己的形参。

## 2. 缩放坐标

- 这一题和任务 1 的形式一样，只是计算方式不同。

## 3. 组合两个变换

- `f`和`g`都是过程，所以`lambda`可以调用它们。
- `g`接收两个数字，而`f`返回的是一个含两个数字的数组。
- 可以用`let`给`f`的结果起个名字，这样就能从中取出坐标。

## 4. 让图形留在画布上

- 用`let*`可以依次给`f`的结果、再给它的每个坐标命名。
- 像`<=`这样的比较可以接受两个以上的实参，所以范围检查可以写得很简短。
- 两个坐标都必须落在画布上，所以用`and`把两项检查组合起来。

[ref-r6rs-lambda]: https://www.r6rs.org/final/html/r6rs/r6rs-Z-H-14.html#node_sec_11.4.2
[concept-lists]: https://exercism.org/tracks/scheme/concepts/lists

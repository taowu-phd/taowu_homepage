---
level: "undergrad"
course: "面向对象程序设计（OOP）"
title: "第八次随堂练习"
deadline: "2026-12-10 23:59:59"
submit_link: "https://pan.hunnu.edu.cn/u/d/a75758895c5a4554af8f/"
---

## Exercise Requirements

#### 提交格式：

```
学号_姓名_第8次随堂练习/
  |- C++代码
    |- SafeArray.h
    |- SafeArray.cpp
    |- ...
  |- Java代码
    |- Human.java
    |- AgeIllegalException.java
    |- ...

例：2025xxxx_张三_第8次随堂练习/
  |- C++代码
    |- SafeArray.h
    |- SafeArray.cpp
    |- ...
  |- Java代码
    |- Human.java
    |- AgeIllegalException.java
    |- ...
```

### 随堂练习一：用C++代码实现自定义安全数组访问

**保存代码运行结果，并在关键代码处完成手动注释**

#### 一、基础任务

##### 详细要求

1. 自定义一个安全数组类，把“越界崩溃”改造成“可解释异常”；
2. 实现函数getItem() ，传入数组对象与索引，返回对应的元素；
3. 当索引非法(越界)时抛出std::out_of_range，并给出包含问题索引在内的详细异常描述信息。

##### 关键代码与验证

1. getItem(const … data, int index)；
2. 分别测试：合法索引、负索引、过大索引；
3. catch 使用 const std::exception& 捕获异常后，程序继续正常运行；
4. 三组测试均有明确输出，如有异常，异常信息可定位具体问题。

#### 二、进阶思考

- 为什么不建议直接 throw -1 或者 throw “error”？
- 如何处理访问数组中的空值异常？

### 随堂练习二：用Java代码实现Human类年龄的校验

**保存代码运行结果，并在关键代码处完成手动注释**

#### 一、基础任务

##### 详细要求

1. 定义Human类，针对年龄与出生年月等信息建立完整的异常处理链；
2. 定义AgeIllegalException，支持message构造；
3. 当Human类对象的age不在（0,190）之间，或者age与birthday有冲突时抛出自定义异常。

##### 关键代码与验证

1. AgeIllegalException extends Exception；
2. Human.setAge()与Human.setBirthday()；
3. 测试多组不同的数据组合（包括非法年龄）；
4. Catch捕捉到异常信息之后，使用finally输出“结束本次校验”。

#### 二、进阶思考

- 如果把异常改成RuntimeException，调用时会发生什么变化？
- 年龄与出生年月不一致的情况要在什么阶段检测？

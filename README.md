# Scala3 Hello World

## 简介

这是最基础的 Scala 3 程序，展示如何打印 "Hello, World!"。

## 基本原理

Scala 3 使用 `@main` 注解来定义程序入口点，取代了 Scala 2 中 object 继承 App 的方式。

### Scala 2 vs Scala 3 入口点

**Scala 2 写法：**
```scala
object Main extends App {
  println("Hello, World!")
}
```

**Scala 3 写法：**
```scala
@main
def main(): Unit =
  println("Hello, World!")
```

Scala 3 的 `@main` 注解更加简洁，且支持多参数、自动类型转换等功能。

## 启动和使用

### 环境要求

- Scala 3.x
- 推荐安装方式：
  - [sdkman](https://sdkman.io/)：运行 `sdk install scala`
  - [scala-cli](https://scala-cli.virtuslab.org/)（推荐）
  - sbt

### 安装和运行

#### 方式一：使用 scala-cli（推荐，最简单）

```bash
# 安装 scala-cli（如果没有）
# macOS
brew installVirtuslab/scala-cli/scala-cli

# 或使用安装脚本
curl -sSLf https://scala-cli.virtuslab.org/get | sh

# 运行
scala-cli run .
```

#### 方式二：使用 sbt

```bash
# 运行
sbt run
```

#### 方式三：直接编译运行

```bash
# 编译
scalac main.scala

# 运行
scala Main
```

#### 方式四：在线运行

如果本地没有环境，可以访问以下在线编辑器：
- [Scala Fiddle](https://scalafiddle.io/)
- [Scastie](https://scastie.scala-lang.org/)

## 关键代码详解

```scala
@main
def main(): Unit =
  println("Hello, World!")
```

- `@main` 注解：Scala 3 引入的新特性，自动生成程序入口点
- `def main()`：方法定义
- `Unit` ：返回值类型，表示无返回值（类似 Java 的 void）
- `println()`：打印并换行

## 注意事项

1. Scala 3 要求 `main` 方法必须使用 `def` 而不是 `val`
2. 方法体不需要大括号，使用缩进表示代码块
3. 这是 Scala 3 最基础的语法展示，后续会有更复杂的示例

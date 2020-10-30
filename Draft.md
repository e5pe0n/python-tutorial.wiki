# はじめに

- 対象
  - プログラミング初学者，Python初級者
- 目的
  - Pythonの基本的な言語仕様を理解し，初等的なPythonでのプログラミングの感じを知ってもらう，体験してもらう．
  - 何を勉強すればPythonでコードが書けるかわからない状態から，Pythonの全体像を何となく知ってもらうことで自分でも勉強や調べ物ができるようになる
- コンセプト
  - 概念的な説明はせず，具体例，練習重視
  - 何で便利か，どこが便利かを具体例を用いて説明する
  - まずは難しいことを考えずに慣れる
- まずはrarecandy.pyを見てもらい，Pythonのどんな言語仕様がどんな風に使用されているかざっくり見てみる

# Rare Candy

- 学習用アプリ
  - CLI
  - 外部ライブラリは一切使用していない = 素のPythonで書ける
  - 使用している言語仕様
    - 関数，クラス，Enum, ファイルI/O，Std I/O, 文字列(str)，数値(int, float)，List, try-exception, if, for, while, Object指向
- ふしぎなアメ = Rare Candy
  - 学習装置 = EXP.Share が微妙だった
- このチュートリアルでこのアプリが書けるようになる = このアプリがこのチュートリアルで学習することの具体例
  - いきなり基本データ型としてintやfloatがありますとか基本データ構造としてListやDictionaryがありますとか言われてもピンとこない
  - なんでこういったものが言語に用意されているかというとプログラムを書くのに必要だから -> このプログラムを実際に見てみると実際に使われている = ね，必要でしょ？


# 基本データ型

- print
- type

<br>

- 数値
  - types
    - int
      - 桁に制限なし
    - float
      - float('inf') = inf, float('-inf') = -inf
    - complex
  - operators
- 文字列: str
  - operators
- bool
  - operators
- None

<br>

- 変換
  - int()
  - float()
  - str()

# 基本構文

- リテラル
  - class: camer case, otherwise: snake case

<br>

- if
  - Pythonにcase文はない
- for
  - range
  - increment
  - decrement
- while

<br>

- Scope of variable

# 基本データ構造

- List
  - mutable
  - len
  - slice
- Tuple
  - immutable
  - len
  - slice
- Dictionary
  - get
  - update
  - set_default
  - len

<br>

- Unpack
  - swap
- Comprehension
  - List
  - Generator
  - Dictionary

<br>

- MappingProxyType
- Set
- Stack
- Queue, Deque
- Heap Queue
- Counter
- NamedTupleo

<br>

- String is not a List

# 関数

- function is an object
- arguments
  - positional
  - keyword
  - default
  - unpack
- return
  - can return multiple value (as Tuple)
- lambda
- closure
  - vs lambda
    - 複数行の関数の場合lambdaでは書けない
    - 保守性の点で有利

# 組込み関数 (Built-in関数)

- abs
- all
- any
- min
- max
- sum

<br>

- filter
- map
- sorted
- reversed
- zip

# I/O

- Std I/O
  - input
  - print
- File I/O
  - with
  - Functions
    - open
    - write
    - read
    - readlines
  - File
    - txt
    - json
    - csv

# System

- os
  - env
    - environ()
    - getenv()
  - file/dir
    - mkdir()
    - makedirs()
    - remove()
      - delete a file
    - rmdir()
    - removedirs()
    - renamne()
  - path
    - join()
    - getcwd()
    - isdir()
    - isfile()
    - exist()
    - abspath()
    - pardir()
    - dirname()
    - basename()
    - splitext()
    - scandir()
      - DirEntry
    - walk()
      - file names
- Path
  - Path()
    - pathsep is modified automatically
  - parts
  - parents
  - parent
  - name
    - last path component
  - suffix
    - extension of the last path component
  - suffixes
    - extensions of the last path component
  - stem
    - last path component without the extension
  - match()
  - with_name()
  - with_suffix()
  - iterdir()
  - glob()
  - operator `/`
  - exists()
  - is_file()
  - is_dir()
  - resolve()
  - mkdir(parents=False, exist_ok=False)
  - rmdir()
    - must be empty
  - rename()
  - open()
  - read_text()
  - write_text()
- glob
- shutil
  - copy()
  - copy2()
  - copytree()
  - rmtree()
  - move()

<br>

- module
  - `__name__`
  - import
    - the order to import
    - a module has both a main function and a utility function
      - 勤怠管理ツール
      - ToDo List
      - 健康管理ツール
      - 収支管理
      - 
- sys
  - argv
  - exit
  - pardir

- datetime
  - datetime
  - time
  - timedelta
- time


# クラス

- What is Class ?
  - constructor
  - instance
  - method
    - class method
    - instance method
    - special methods (dunder methods)
  - accessivility
    - public
    - private
- Object Orientation
- inherit
  - UserList
  - UserDict

<br>

- Enum


# Exception

- try-except-finally

# 正規表現

# Generator

# Context Manager

# Appendix

- Python Awesome
- Science
  - Pandas
  - Numpy
  - SciPy
- CLI
  - Click
  - Cleo
- Web App
  - Django
  - Bottle
  - Flask
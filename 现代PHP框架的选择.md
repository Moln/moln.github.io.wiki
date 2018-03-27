个人对现框架的看法与讨论，

PHP 框架很多，本次先拿非编译的框架对比:

- zend-mvc: v3
- zend-expressive: v3
- slim v3
- symfony v4 / silex
- laravel v5
- Yii v2
- ThinkPHP v5
- CodeIgniter v3
- CakePHP v3
- Lumen 

主要探讨的点:

- 选择性加载
- PSR规范
- 最小化依赖
- 异步模式支持友好性

- 设计模式
  - 依赖注入
  - 事件驱动(观察者模式)


### 最小化依赖/选择性加载

指框架并未强制集成 Cache/db 等,非框架MVC/ADR 以外的组件,这样做好处:

- 减少项目目录大小. 比如你的业务不需要用到cache,就没必要下载 cache库.
- 非强制或非强引导性让你选择框架带的应用库
- 选择性加载. 可以根据项目需要，选择适合你的应用库。
  比如我的项目很小想直接用php的pdo更省事学习曲线低性能更好, 我的另一项目需要doctrine-orm 来更好的维护我的数据模型结构。

在这几点 zend v3, symfony v4, slim, 做的比较好。
其它几个框架都集成了自己库类操作。

### 异步架构支持

目前PHP通常运行的几种方式: 

- nginx+php-fpm
- Apache+php
- 基于异步:
  - swoop
  - workman
  - ReactPHP

对于异步的架构，PSR-7 和PSR-15 给予了很好地设计支持。

### 对比

|  | zend-mvc | zend-expressive | symfony | laravel | slim | yii | CakePHP | lumen | CI |
|-----|-------|-----------------|---------|---------|------|-----|---------|-------|----|
| 选择性加载 | ✓ | ✓              | ✓      |         |  ✓   |     |         |       |    |
| 最小化依赖 | ✓ | ✓              | ✓      |         | ✓    |     |         |       |    |
| 异步架构支持 |  | ✓             |         |         | ✓    |     |         |       |    |
| PSR-1/PSR-2/PSR-4 | ✓ | ✓     | ✓      | ✓       | ✓    |     |         |       |    |
| PSR-7 | ✓   | ✓               |        |         | ✓     |     |         |       |    |
| PSR-15 |    | ✓               |        |          | ⚪   |     |         |       |    |
| 容器/依赖注入 | ✓ | ✓           | ✓      | ✓       | ✓    | ✓   |         | ✓     |    |


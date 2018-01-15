# 初衷

希望更加方便和高效的构建教育前端脚手架，并且降低脚手架的管理和维护成本。

# 特点
  * 以命令行交互的形式构建脚手架，易上手、较直观。
  * 自动化安装通用工程依赖，将`bower`和`npm`都一网打尽，更专注开发本身。当然集成个性化的工程依赖也不在话下，譬如NEI的构建流程。
  * 得益于`npm`的版本管理工具，使得脚手架的搜索、安装、更新任务更加方便和快捷。
  * 基于`yeoman`的实现体系，打通了脚手架之间的信息传递，实现了脚手架之间通用部分的抽象，大大降低了管理和维护的成本。
  * 完善和修复了一些细节，譬如模块路径、文件缺失等

# 结构

* [edu-component-base](https://github.com/techbirds/generator-edu-component-base)
   * [edu-front-common-module](https://github.com/techbirds/generator-edu-front-common-module)
   * [edu-front-common-component](https://github.com/techbirds/generator-edu-front-common-component)
   * [edu-front-common-cache](https://github.com/techbirds/generator-edu-front-common-cache)
   * [edu-front-web(待完善)](https://github.com/techbirds/generator-edu-front-web)
* [edu-front-component-unit](https://github.com/techbirds/generator-edu-front-component-unit)
* [edu-front-component-unit-test](https://github.com/techbirds/generator-edu-front-component-unit-test)

# 安装

```bash
# global base
npm install -g yo
npm install -g "techbirds/nei-toolkit#edu-fmpp"
npm install -g eslint
npm install -g jsdoc

# edu generator list
npm install -g generator-edu-front-common-module
npm install -g generator-edu-front-common-component
npm install -g generator-edu-front-common-cache
npm install -g generator-edu-front-web
npm install -g generator-edu-front-component-unit
npm install -g generator-edu-front-component-unit-test
```

# 使用

## 初始化脚手架

```bash
yo edu-front-component-unit
```

> 如果觉得还是麻烦，可以选择交互式的形式进行选择初始。

### 演示
![demo](http://g.recordit.co/J9NqPEteGe.gif)

## 更新脚手架

![update](http://g.recordit.co/CSU7k3DP79.gif)

## 删除脚手架

```
npm uninstall -g generator-edu-front-component-unit
```

# 问题

* [加速npm依赖下载速度](https://npm.taobao.org/)
* [加速electron在国内的下载速度](http://blog.tomyail.com/install-electron-slow-in-china/)
* bower的依赖库部分来源于内网，所以外网不能正常安装。

# 感谢


* 教育通用化工程规范集合
   * [模块组件](https://nei.netease.com/spec/detail/?id=10088)
   * [通用模块](https://nei.netease.com/spec/detail/template/?id=10063)
   * [通用缓存](https://nei.netease.com/spec/detail/?id=10077)
   * [通用组件](https://nei.netease.com/spec/detail/?id=10060)
   * [业务组件](https://nei.netease.com/spec/detail/template/?id=10269)
* [yeoman](http://yeoman.io)
* [NEI](https://nei.netease.com)

# TODO

- [ ] 1. 增加浏览器预览功能的入口，不过仍然鼓励大家多多编写测试用例。
- [ ] 2. 优化脚手架生成器文档
- [ ] 3. `generator-edu-front-base`抽象优化
- [ ] 4. 更加智能化，譬如依赖下载源的智能切换等




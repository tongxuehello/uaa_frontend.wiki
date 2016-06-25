# es7中的修饰器及在redux中的应用

## 一、基本概念

### 1. 说明

修饰器（Decorator）是一个函数，用来修改类的行为

修饰器对类的行为的改变，是代码编译时发生的，而不是在运行时。这意味着，修饰器能在编译阶段运行代码。


**【特别注意】：**

可以通过babel来将decorator转换成浏览器支持的es5版本，但babel升级到v6.x后将该项支持去除了（见：[Implement new decorator proposal when finalized](https://phabricator.babeljs.io/T2645)）

解决方法：

```
# For ES6/ES2015 support
npm install babel-preset-es2015 --save-dev

# If you want to use JSX
npm install babel-preset-react --save-dev

# If you want to use experimental ES7 features
npm install babel-preset-stage-0  --save-dev

npm i -S babel-plugin-transform-decorators-legacy

```

.babelrc
```
{
  "presets": ["es2015", "react", "stage-1"],
  "plugins": ["transform-decorators-legacy"]
}
```
或在webpack.config中：
```
module: {
  loaders: [
    {
      test: /\.js$/,
      exclude: /node_modules\/(?!(stardust))/,
      loader: 'babel',
      query: {
        cacheDirectory: true,
        plugins: [
          'transform-runtime',
          'add-module-exports',
          'transform-decorators-legacy',
        ],
        presets: ['es2015', 'react', 'stage-1'],
      },
    }
  ]
}
```


### 2. 代码描述

```javascript
@decorator
class A {}

// 等同于

class A {}
A = decorator(A) || A;
```

### 3. 一般用法

```javascript
function testable(target) {
  target.isTestable = true;
}

@testable
class MyTestableClass {}
```

### 4. 传递参数（Thunk函数）

```javascript
function testable(isTestable) {
  return function(target) {
    target.isTestable = isTestable;
  }
}

@testable(true)
class MyTestableClass {}
MyTestableClass.isTestable // true

@testable(false)
class MyClass {}
MyClass.isTestable // false
```
## 二、在react中的使用

### 1. Without a decorator

```javascript
import React from 'react';
import * as actionCreators from './actionCreators';
import { bindActionCreators } from 'redux';
import { connect } from 'react-redux';

function mapStateToProps(state) {
  return { todos: state.todos };
}

function mapDispatchToProps(dispatch) {
  return { actions: bindActionCreators(actionCreators, dispatch) };
}

class MyApp extends React.Component {
  // ...define your main app here
}

export default connect(mapStateToProps, mapDispatchToProps)(MyApp);
```
### 2. Using a decorator

```javascript
import React from 'react';
import * as actionCreators from './actionCreators';
import { bindActionCreators } from 'redux';
import { connect } from 'react-redux';

function mapStateToProps(state) {
  return { todos: state.todos };
}

function mapDispatchToProps(dispatch) {
  return { actions: bindActionCreators(actionCreators, dispatch) };
}

@connect(mapStateToProps, mapDispatchToProps)
export default class MyApp extends React.Component {
  // ...define your main app here
}
```


## 三、更多

### 可以用来修饰**类的方法**（不能修饰函数）

第一个参数是所要修饰的**目标对象**，第二个参数是所要修饰的**属性名**，第三个参数是**该属性的描述对象**

```
class Person {
  @readonly
  name() { return `${this.first} ${this.last}` }
}
```

```
function readonly(target, name, descriptor){
  // descriptor对象原来的值如下
  // {
  //   value: specifiedFunction,
  //   enumerable: false,
  //   configurable: true,
  //   writable: true
  // };
  descriptor.writable = false;
  return descriptor;
}

readonly(Person.prototype, 'name', descriptor);
// 类似于
Object.defineProperty(Person.prototype, 'name', descriptor);
```


## React JSX
React使用jsx来替代常规的JavaScript

jsx是一个看起来很像XML的JavaScript语法扩展

我们不需要一定使用JSX，但他有一下优点

- JSX执行更快，因为它在编译为JavaScript代码后进行了优化
- 它是类型安全的，在编译过程中就能发现错误
- 使用JSX编写模板更加简单快速

## 介绍

### 使用JSX
- 需要使用一个div元素包裹，实例中的p元素添加自定义属性，需要使用data-前缀
- 独立文件
react JSX代码可以放在一个独立文件上，然后在html文件中引入该js文件
```
<body>
  <div id="example"></div>
<script type="text/babel" src="helloworld_react.js"></script>
</body>
```

- JavaScript表达式

可以在jsx中使用JavaScript表达式，表达式写在{}中

- 在JSX中不能使用if else语句，但可以使用conditional(三元运算)表达式来替代。

### 样式

react推荐内联样式。我们可以使用camelCase语法来设置内联样式，react会在指定元素数字后自动添加px

```
var myStyle = {
    fontSize: 100,
    color: '#FF0000'
};
ReactDOM.render(
    <h1 style = {myStyle}>菜鸟教程</h1>,
    document.getElementById('example')
    
```

### 注释
注释需要写在{}中

### 数组
JSX允许在模板中插入数组，数组会自动展开所有成员：
```
var arr = [
  <h1>菜鸟教程</h1>,
  <h2>学的不仅是技术，更是梦想！</h2>,
];
ReactDOM.render(
  <div>{arr}</div>,
  document.getElementById('example')
);

```

### HTML标签 和 react组件
React可以渲染HTML标签(string)或React组件(classes).

要渲染HTML标签，只需在JSX里使用小写字母的标签名

```
var myDivElement = <div className="foo" />;
ReactDOM.render(myDivElement, document.getElementById('example'));

```
要渲染React组件，只需创建一个大写字母开头的本地变量

```
var MyComponent = React.createClass({/*...*/});
var myElement = <MyComponent someProperty={true} />;
ReactDOM.render(myElement, document.getElementById('example'));

```
- React的JSX使用大、小写的约定来区分本地组件的类和HTML标签
- 
```
由于 JSX 就是 JavaScript，一些标识符像 class 和 for 不建议作为 XML 属性名。作为替代，React DOM 使用 className 和 htmlFor 来做对应的属性。
```
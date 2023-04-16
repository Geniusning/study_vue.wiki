# 理解并运用vue3的语法
## 生命周期

1.beforeCreate：在实例生成之前会自动执行的函数

2.created：在实例生成之后会自动执行的函数

3.beforeMounted：在组件内容被渲染到页面之前自动执行的代码

4.mounted：在组件被渲染到页面之后会自动执行的代码

5.beforeUpdate：当data中的数据发生变化时会自动执行的代码 

6.updated：当data中的数据发生了变化，同时页面完成更新后，会自动执行的代码  （可通过dom数据内容比较beforeUpdate的差异）

7.beforeUnmount： 当组件应用失效时自动执行的函数

8.unmounted：当组件应用失效时，且dom完全销毁时自动执行的函数

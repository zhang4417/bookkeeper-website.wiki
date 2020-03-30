# 引言
* ## 项目预览
**使用手机扫描二维码，打开效果更好!**

<div align="center">
<img src="https://github.com/zhang4417/bookkeeper-website/blob/gh-pages/erWeiMa.png" height="300px" alt="" >
</div>

  [预览地址](https://github.com/zhang4417/bookkeeper-website/) [源码预览](https://github.com/zhang4417/bookkeeper)
* ## 项目介绍
这是一款基于Vue和vue/cli的快速记账项目，包括记账页面，标签页面，统计页面，编辑标签页面，编辑账单页面。下面是每个页面的陈列。
***
# 页面布局

<div align="center">
<img src="https://i.ibb.co/c37tCZ0/image.png" alt="image" border="0"><img src="https://i.ibb.co/wQJ8dQk/image.png" alt="image" border="0"><img src="https://i.ibb.co/cDH42jR/image.png" alt="image" border="0"><img src="https://i.ibb.co/MR9b4PD/image.png" alt="image" border="0"><img src="https://i.ibb.co/L6cNR8D/image.png" alt="image" border="0"><img src="https://i.ibb.co/Sc8tQH9/image.png" alt="image" border="0">
</div>

* ## 记账页面

记账页面分为标签，备注，支出收入选择器，输入盘

<img src="https://i.ibb.co/PhJB0QB/image.png" alt="image" border="0">

而需要在该页面做出的操作是记录当前UI里面的用户输入的数据，给定初始数据如下
~~~TypeScript
  record: RecordItem = {
    tags: [],
    notes: "",
    type: "-",
    amount: 0
  };

  saveRecord() {
    if (this.record.tags.length === 0) {
      return window.alert("请选择一个标签");
    }
    this.$store.commit("addRecord", this.record);
    this.record.notes = "";
    window.alert("已保存");
  }
~~~
使用`.sycn`修饰符将用户的数据记录在record里面，当用户点击提交时，通过VueX方法存**封装对数据的操作**，调取store里的save方法将记录保存入数据库里面，这样就做到了存储数据；另外需要对numberPad里的**数据进行格式转换，输出位数限制**，支出收入选择器切换时`scss`样式也要随选择改变，选择一个标签后该标签高亮且只能选择一个标签的`TypeScript`控制。

* ## 标签页面
标签页面设计的初衷是方便用户直观的查看自己的标签并且获取管理标签的入口。

<img src="https://i.ibb.co/SsmDKcK/image.png" alt="image" border="0">

* ## 账单页面

<div align="center">
<img src="https://i.ibb.co/FBFf9yn/image.png" alt="image" border="0">
<div>

需要遍历当前用户已有的标签，引用Icon，通过`svg-loader`解析Icon里的Svg，当用户点击新增标签即通过`VueRouter`以PWA的形式跳转到新增标签页

技术难点：当用户点击某个标签时需要传入当前标签的数据（包括对应的Icon）到编辑标签页，因此需要修改Tags的存储方式，不但要存储它的内容还要存储它的Icon，最主要的是要**获取当前标签的ID**，我这里用到的方法就是`this.$route.params.id`，另外用`dayjs`系列api做到**按天、按周、按月的记录分类**。

* ## 新增标签页面
新增标签页面可从Money.vue主页或Labels.vue通过`router-link`里的新增标签按钮跳转过来，进行标签的添加。

<div align="center">
<img src="https://i.ibb.co/zxC9j8V/image.png" alt="image" border="0">
<div>

技术难点：需要获取、监听已有的Tags，避免用户添加的标签重复，并且返回时需要自动保存用户添加的标签及对应的Icon

* ## 编辑标签页面

<div align="center">
<img src="https://i.ibb.co/G9Z6z9k/image.png" alt="image" border="0">
</div>

* ## 编辑账单页面
最初，并没有设想编辑历史记录这个页面，当我自己使用时发现我如果记错了怎么办，于是有了编辑删除历史记录。

<div align="center">
<img src="https://i.ibb.co/wcWwKYJ/image.png" alt="image" border="0">
</div>

技术难点：由于历史记录是提取的recordList里面的部分数据，并且有格式上的变化，所以获取对应记录数据的过程就较复杂，于是重新设立需要拿到的数据样式表。
~~~TypeScript
currentRecord: {
    tag: string;
    iconName: string;
    amount: number;
    dateTime: string;
    note: string;
  } = {
    tag: "string",
    iconName: "",
    amount: 0,
    dateTime: "string",
    note: "string"
  };
~~~
删除该记录时就要获取该记录在数据库里的位置，从而删除记录。
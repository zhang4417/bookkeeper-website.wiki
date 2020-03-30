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
使用`.sycn`修饰符将用户的数据记录在record里面，当用户点击提交时，从store里调取save方法，将记录保存入数据库里面，这样就做到了存储数据；另外需要对numberPad里的数据进行格式转换，输出位数限制，支出收入选择器切换时样式也要随选择改变，选择一个标签后该标签高亮且只能选择一个标签的TypeScript控制。

* ## 标签页面
kkkk

<img src="https://i.ibb.co/SsmDKcK/image.png" alt="image" border="0">

* ## 账单页面

<div align="center">
<img src="https://i.ibb.co/FBFf9yn/image.png" alt="image" border="0">
<div>

* ## 新增标签页面

<div align="center">
<img src="https://i.ibb.co/zxC9j8V/image.png" alt="image" border="0">
<div>

* ## 编辑标签页面

<div align="center">
<img src="https://i.ibb.co/G9Z6z9k/image.png" alt="image" border="0">
</div>

* ## 编辑账单页面

<div align="center">
<img src="https://i.ibb.co/wcWwKYJ/image.png" alt="image" border="0">
</div>

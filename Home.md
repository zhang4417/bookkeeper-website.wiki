# 引言
* ## 项目预览
**使用手机扫描二维码，打开效果更好!**

<div align="center">
<img src="https://github.com/zhang4417/bookkeeper-website/blob/gh-pages/erWeiMa.png" height="300px" alt="使用手机扫描二维码打开效果更好" >
</div>

  [预览地址](https://github.com/zhang4417/bookkeeper-website/) [源码预览](https://github.com/zhang4417/bookkeeper)
* ## 项目介绍
这是一款基于Vue和vue/cli的快速记账项目，包括记账页面，标签页面，统计页面，编辑标签页面，编辑账单页面。下面是每个页面的陈列。
***
# 页面布局

<div align="center">
<img src="https://i.ibb.co/prZtnQM/image.png" alt="image" border="0"><img src="https://i.ibb.co/5jWkXJ5/image.png" alt="image" border="0"><img src="https://i.ibb.co/c37tCZ0/image.png" alt="image" border="0"><img src="https://i.ibb.co/cDH42jR/image.png" alt="image" border="0"><img src="https://i.ibb.co/Sc8tQH9/image.png" alt="image" border="0">
</div>

## 记账页面
记账页面分为标签，备注，输入盘
代码如下：
~~~
<template>
  <div>
    <Layout prefix="layout">
      <NumberPad :value.sync="record.amount" @saveRecord="saveRecord()" />
      <Tabs :dataSource="typeList" :value.sync="record.type" classPrefix="type" />
      <Notes fileName="备注" placeholder="请在这里输入备注" :inputValue.sync="record.notes" />
      <Tags @update:value="onchangeTags" />
    </Layout>
  </div>
</template>

<script lang="ts">
import Vue from "vue";
import NumberPad from "@/components/Money/NumberPad.vue";
import Tabs from "@/components/Tabs.vue";
import Notes from "@/components/Notes.vue";
import Tags from "@/components/Money/Tags.vue";
import { Component } from "vue-property-decorator";
@Component({
  components: { Tags, Notes, Tabs, NumberPad },
  computed: {
    recordList() {
      return this.$store.state.recordList;
    }
  }
})
export default class Money extends Vue {}
~~~
## 标_签页面_
## 账单页面
### 编辑标签页面
### 编辑账单页面

# 项目总体结构
- 首页
- 课程详情页
  - 视频页
  - 笔记页
  - 习题页
- 课程导航组件

# Markdown目录结构
首页markdown位于根目录。每个课程建立一个子文件夹，其中每个页面对应一个markdown文件。该文件夹中额外放置一个markdown记录课程导航组件。
示例目录：
* index.md
  * algebra_course
    * lecture1.md
    * nav.md

### 2021/6/24
- [x] 建立目录。
- [x] 首页模板、课程导航组件模板草稿。仅实现循环渲染文字，不需要任何格式。（见markdown规范）

### 2021/0/9
- [ ] config设计
- [ ] config生成页面

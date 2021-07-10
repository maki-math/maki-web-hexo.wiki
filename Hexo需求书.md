# 项目总体结构
## 逻辑结构
- 首页
- 课程详情页
  - 视频页
  - 笔记页
  - 习题页
- 课程导航组件
## 文件结构
```
source
├── _data
│   └── courses.yaml
├── _posts
│   └── hello-world.md
├── about
│   └── index.md
├── courses
│   ├── algebra
│   │   ├── index.md
│   │   └── lecture1.md
│   └── index.md
└── index.md
```


# Markdown目录结构
首页markdown位于根目录。每个课程建立一个子文件夹，其中每个页面对应一个markdown文件。该文件夹中额外放置一个markdown记录课程导航组件。
示例目录：
* index.md
  * algebra_course
    * lecture1.md
    * nav.md


# 术语表
- **Lecture** 指的是一节课。
- **Course** 指的是一个课程，包含多个lectures。
- **config** 指的是配置导航栏的文件。

# 设计
## 首页
首页需要包含课程卡片


# 开发日程

### 2021/6/24
- [x] 建立目录。
- [x] 首页模板、课程导航组件模板草稿。仅实现循环渲染文字，不需要任何格式。（见markdown规范）

### 2021/7/9
- [x] config设计
- [x] config生成首页
- [-] config生成课程页面

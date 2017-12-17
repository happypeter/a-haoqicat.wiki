### 固化一下写稿流程

- 自己手动开一个文字稿文件
- 里面开始写文字
- 需要用到代码了就开始写，然后做出小 commit
- 文字稿中留下 commit msg 做占位符
- 文字稿全部写完之后
- 代码中运行 git log -p --reverse >tmp.diff
- 把 tmp.diff 中的内容以文件为单位分割，加上 diff 格式包裹
- 代码和文字稿 merge 一下
- 这样，文字稿就出来了
- 录制课程的时候，不要手贱，不要碰文字稿中的任何内容
- 录制课程的时候，也不再敲代码了，每次都 merge 一下已有 commit 即可
  - git log -10 --pretty=tformat:%h
  - git merge 2342
  - 的确快呀，因为永远也不会敲错了，但是最终效果也是让用户受不了
    - 根本看不到删除了什么，只能看到添加了什么
    - 迫切需要一个 patch 打字机
      - 至少要一种以行为单位 apply patch 的机制
      - 每一行贴一行代码（或者是一个 patch , git add -p 的一个单元），讲一句，这样是一个勉强可以接收的体验
        - 现在一个笨办法是，先 merge 整个 patch 然后逐行删，然后 cmd-z
- 这样，半自动下来，效率提高一倍也没问题

### 每一部分中包含多步
- 每一步要遵循的格式是
  - 没有写代码之前，先说一句话，这句话是整个这一步的简介
  - 代码粘贴后，用 , 号隔开，会有几句话，每句话对应这步代码的一个小 patch 。
- 每一步之后没有验证步骤，一部分一个验证。

# 能否把一切都写入 Git ？
YES
- 章节标题，小节标题，部分标题都可以写成 git commit 的 short msg
- 每一部分的内容拆分成多个 commit ，每个 commit 的 short msg 是这一步的任务。
- 每个 commit 的 long msg 中写这部分的文字稿
- 每个部分的最后一个 commit 的 long msg 中给出复现成果步骤。
- 避免重复劳动
  - 讲的时候不用重复敲或者粘贴 diff 了，搞出一堆错误来！直接展示 git diff （未来是动态 diff ）然后我只负责念 commit msg
    - 重点倒不是静态还是动态，重点是用户不能只看 diff ，必须要能看到上下文的全部，
    - 所以直接给用户看 github desktop 中的 diff 文件是不行的
  - 视频文字稿，100% 由 git 仓库生成。
- 我的最大工作量最成了仔细拆分 commit 了。Cool

### 慎重思考放弃 mongodb

- https://www.youtube.com/watch?v=uWTMEDEPw8c
  - everything is in git: https://jamstack.org/resources/
  - 任意增减网站组件，项目可以托管到 github pages
    - JWT token 作为所有组成部分的通用身份识别系统
  - 所有的 smash magzine 的评论都是保存到 git 中
  - 内容保存到 git 中，可以很方便的让他人参与到内容修改中，netlifycms
  - 所有内容又都是 prebuild 然后 cdn 发布的，所以会 blazing fast
  - search 功能可以参考 gitbook 的实现，也是预编译的，所以超级快

### 全面倒向 git

- https://github.com/gatsbyjs/gatsby/blob/master/docs/docs/plugins.md
  - 项目都有 docs 文件夹，这个也算项目标配了
  - 而我的 haoqicat 课程案例也也可用 docs 文件夹
  - 每次做 commit 之前，先做一个 docs commit ，commit 后也做一个
  - 这样，我就可以用程序来生成我的全部文档了，包括源码中也保留了一份文档



### 小节的开场白

- 开场白比较长，而且往往不对应代码
- 可以在代码中加一个 doc/
- 每个小节开场，第一个 commit 就是往 doc 里添加某些信息
- 这样就有 commit 来写 msg 了，msg 中可以只写小节 id
- 比较长的开场白可以写到 doc 中
- 嗯，其实每个部分的小 commit 也一样可以不写 long msg ，只写个 id
  - 然后都到 doc 中去找详细文字介绍

### 每个 commit 的格式

- 只写 short msg ，这个就是这个 commit 的 id
  - 例如 'Git reset' ，转换为 id 的时候会变成 'Git reset'.toLowerCase().replace(' ', '-')
- 详细信息一律写到 doc/ 中
  - 写成类似 json 格式，以 id 为每个单元的 key
- 这样，每次去浏览 git commit 的时候，就同时能看到本次改版内容和解释性文字了。
  - 当然这不是主要目的
  - 主要目的还是，数据无冗余，各种格式任意转换。


### 自动播放 patch

- 现在我自己能写脚本一个个的 apply patch
- 这样我点右箭头执行下一步，用户就能看到当前文件的下一个版本了
- 我需要做的就是，让新加进来的内容高亮显示
- 另外，in-browser 的这个编辑器也不用太复杂
  - 一个文件打开，顶部显示这个文件的完整路径即可
  - 用不着有文件浏览器

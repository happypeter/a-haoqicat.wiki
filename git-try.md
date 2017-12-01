# 能否把一切都写入 Git ？
YES
- 章节标题，小节标题，部分标题都可以写成 git commit 的 short msg
- 每一部分的内容拆分成多个 commit ，每个 commit 的 short msg 是这一步的任务。
- 每个 commit 的 long msg 中写这部分的文字稿
- 每个部分的最后一个 commit 的 long msg 中给出复现成果步骤。
- 避免重复劳动
  - 讲的时候不用重复敲或者粘贴 diff 了，搞出一堆错误来！直接展示 git diff （未来是动态 diff ）然后我只负责念 commit msg
  - 视频文字稿，100% 由 git 仓库生成。
- 我的最大工作量最成了仔细拆分 commit 了。Cool


### 小节的开场白

- 开场白比较长，而且往往不对应代码
- 可以在代码中加一个 doc/
- 每个小节开场，第一个 commit 就是往 doc 里添加某些信息
- 这样就有 commit 来写 msg 了，msg 中可以只写小节 id
- 比较长的开场白可以写到 doc 中
- 嗯，其实每个部分的小 commit 也一样可以不写 long msg ，只写个 id
  - 然后都到 doc 中去找详细文字介绍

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

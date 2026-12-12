# lazyvim

这里的快捷键我只在 lazyvim 工作流里自己试过，其他的 neovim 环境你需要自己配置。

然后 lazyvim 有一个厉害的就是，回到 normal 模式一般来说要按 `<Esc>` 或者 `<C-[>`，但他可以直接 `<C-s>` 就直接保存加切回普通模式了，其实挺有用的。左右手协调变成左手单独完成了。

## 退出 lazyvim

- `:qa`

## restore session

- `<leader>qs`: 恢复最新的那个 session
- `<leader>qS`: 选择一个 session 进行恢复

## 删除 session

- lazyvim 的 session 默认保存在 ~/.local/state/nvim/sessions，直接去删就行了。lazyvim 不会自动删除这些 session。

## 快速浏览

- `w`: 下一个单词
- `b`: 上一个单词
- `[count]j`: 往下移动 count 行
- `[count]k`: 往上移动 count 行

## 快速删除

- `i_<C-[>` -> `x`: 删除当前光标下的文字，可以多次按 x 删除更多文字。或者按 `X` 删除光标前面的文字，同样可以多按
- `i_<C-[>` -> `v_d`: 删除当前行

## 快速插入一行

- `<C-j>`: 解放你的右手手腕，不用走一大段路去碰右边的回车，让你的右手手腕少痛几年

## 从行中快速去到行尾

- `i_<C-o>` -> `<S-a>`: 去到行尾并留在 insert 模式。写字符串之类夹在中间的东西，或者写 markdown 的时候很常用，解放你的右手去按那该死的右箭头，现在天天写 .md 多按几次感觉我右手都要没了
- `i_<C-[>` -> `<S-a>`: 去到行尾并回到 normal 模式。

## 保存并回到 normal 模式

- `<C-s>`: 这应该是 lazyvim 的工作流专用的，当然你也可以自己设置

## 打开 termial

- `<C-/>`: 打开 lazyvim 内置的 terminal，省去很多麻烦
- `[count]<C-/>`: 打开指定编号的 termial。需要打开多个 terminal 时用，count 是数字，比如 2。

## 使用面板操控 git

需要使用 lazyvim 的同时安装 lazygit

- `<leader>gg`: 打开 lazygit 面板

### lazygit

- `q`: 从 lazygit 的面板中退出
- `N`: 通过数字切换 lazygit 的面板

其他的看面板里的提示就知道了


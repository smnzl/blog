**推广**

**[特别推荐 · Roogoo 注册入口](https://bit.ly/bewildcard)**

---

# Cursor 怎么读懂陌生项目？沿着一个按钮找到相关代码

[阅读博客版](https://smnzl.github.io/posts/15/)

你刚接手一个项目，分到的第一个任务只有一句话。“改完昵称，右上角还是原来的名字，帮忙看一下。”

在自己的开发环境里试了一遍，果然如此。把“小林”改成“林夏”，点“保存资料”，输入框下面出现“已保存”，右上角依然写着“小林”。有意思的是，刷新页面之后，两处名字又一致了。

这条线索能帮你省下不少时间。假如让 Cursor 从头介绍项目，你可能先读到一大段目录说明。现在你有了一个具体的问题可以问它。**点完保存，页面上这两个名字分别从哪里来？**

## 搜到了三个“保存资料”，该打开哪一个？

用一个虚构的小项目来走一遍。个人设置页的地址是 `/settings/profile`，昵称框旁边还有一项“个人简介”。在 Cursor 里全局搜索“保存资料”，假设找到三处结果。

| 搜索结果 | 打开后看到的内容 |
| --- | --- |
| `zh.json` | 文案对应的键名是 `profile.save` |
| `TeamSettings.js` | 输入框填写的是团队名称 |
| `ProfileForm.test.js` | 测试里有“昵称”和“个人简介” |

这里最值得读的是测试文件。看它导入了哪个表单，再去查谁在用这个表单。语言包也用得上，用键名再搜一次，可以找到页面上引用这段文字的位置。

把搜到的几个文件和路由配置一起交给 Cursor，试着这样问。

> 请只读这几个文件。从路由 /settings/profile 出发，找出实际显示昵称输入框和“保存资料”的组件。说明按钮如何触发表单提交，给出文件名和对应的函数。对没有代码依据的环节，请告诉我还需要看哪个文件。

假如答案停在一个通用的按钮组件上，往外再看一层。在这个例子里，按钮的类型是 `submit`，表单通过 `onSubmit` 调用 `saveProfile`。只盯着按钮找点击事件，很容易在这里绕上一圈。

## “已保存”这三个字证明了什么？

沿着 `saveProfile` 往下读，先找那句成功提示。假设它出现在保存结果写回表单之后，你已经能解释为什么输入框里的名字是新的。右上角呢？

为了看清两处显示的差别，把示例项目里的逻辑缩成下面这段 JavaScript。可以直接放进本地空文件，用 Node.js 运行。

```js
const session = { name: '小林' }
const form = { name: session.name }
const header = () => session.name

function saveProfile(value) {
  const saved = { name: value.trim() }
  form.name = saved.name
  console.log('已保存', form.name, header())
}

saveProfile(' 林夏 ')
```

屏幕上会出现“已保存 林夏 小林”。创建表单时，两个对象里的名字相同。后来给表单重新赋值，页头读取的 `session.name` 还留在原处。

在小例子里，在打印语句前面加一行 `session.name = saved.name`，再运行一次，就能看到两个“林夏”。实际项目如果用专门的状态管理工具，还要看其他页面怎样通知页头重新显示。

## 回到项目里，找一处已经做对的地方

这时可以再请 Cursor 帮一个忙。

> 请找出页头渲染昵称时读取的字段。项目里修改头像之后，页头头像是怎样更新的？请并排展示修改头像和修改昵称成功后的代码，只比较它们怎样更新当前用户资料。

为什么要找头像？它和昵称经常挨在一起。如果改头像能立即生效，你就有了一段可以对照的代码。假设头像保存成功后调用了 `refreshUser()`，再打开这个函数，确认它更新的确实是页头读取的那份资料。

走到这里，可以在任务里留下一段别人也能复查的笔记。

> 个人设置页由 ProfileForm 提交。保存成功后，saveProfile 只更新了表单。页头从 session 读取昵称，刷新页面时才重新填入。头像保存后会调用 refreshUser，下一步在昵称保存成功后复用这段逻辑，并检查保存失败时页头是否保留旧名。

测试改动时，先别刷新页面。点下保存按钮，看看右上角的名字有没有跟着变。这才是同事最初请你解决的问题。

## 相关文章

- [Notion AI 怎么整理项目复盘？从一次延期中提炼行动项](https://github.com/smnzl/blog/blob/main/a/Notion%20AI%20%E6%80%8E%E4%B9%88%E6%95%B4%E7%90%86%E9%A1%B9%E7%9B%AE%E5%A4%8D%E7%9B%98%EF%BC%9F%E4%BB%8E%E4%B8%80%E6%AC%A1%E5%BB%B6%E6%9C%9F%E4%B8%AD%E6%8F%90%E7%82%BC%E8%A1%8C%E5%8A%A8%E9%A1%B9.md)
- [可灵 AI 怎么写镜头提示词？让五秒视频里的运动更自然](https://github.com/smnzl/blog/blob/main/a/%E5%8F%AF%E7%81%B5%20AI%20%E6%80%8E%E4%B9%88%E5%86%99%E9%95%9C%E5%A4%B4%E6%8F%90%E7%A4%BA%E8%AF%8D%EF%BC%9F%E8%AE%A9%E4%BA%94%E7%A7%92%E8%A7%86%E9%A2%91%E9%87%8C%E7%9A%84%E8%BF%90%E5%8A%A8%E6%9B%B4%E8%87%AA%E7%84%B6.md)
- [Gemini 怎么整理会议纪要？把讨论转成决定和待办事项](https://github.com/smnzl/blog/blob/main/a/Gemini%20%E6%80%8E%E4%B9%88%E6%95%B4%E7%90%86%E4%BC%9A%E8%AE%AE%E7%BA%AA%E8%A6%81%EF%BC%9F%E6%8A%8A%E8%AE%A8%E8%AE%BA%E8%BD%AC%E6%88%90%E5%86%B3%E5%AE%9A%E5%92%8C%E5%BE%85%E5%8A%9E%E4%BA%8B%E9%A1%B9.md)
- [GitHub Copilot 怎么补单元测试？从购物车满减规则找边界条件](https://github.com/smnzl/blog/blob/main/a/GitHub%20Copilot%20%E6%80%8E%E4%B9%88%E8%A1%A5%E5%8D%95%E5%85%83%E6%B5%8B%E8%AF%95%EF%BC%9F%E4%BB%8E%E8%B4%AD%E7%89%A9%E8%BD%A6%E6%BB%A1%E5%87%8F%E8%A7%84%E5%88%99%E6%89%BE%E8%BE%B9%E7%95%8C%E6%9D%A1%E4%BB%B6.md)
- [Claude 怎么读长文档？用原文对照表检查摘要是否遗漏关键信息](https://github.com/smnzl/blog/blob/main/a/Claude%20%E6%80%8E%E4%B9%88%E8%AF%BB%E9%95%BF%E6%96%87%E6%A1%A3%EF%BC%9F%E7%94%A8%E5%8E%9F%E6%96%87%E5%AF%B9%E7%85%A7%E8%A1%A8%E6%A3%80%E6%9F%A5%E6%91%98%E8%A6%81%E6%98%AF%E5%90%A6%E9%81%97%E6%BC%8F%E5%85%B3%E9%94%AE%E4%BF%A1%E6%81%AF.md)

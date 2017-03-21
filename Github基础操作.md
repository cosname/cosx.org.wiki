刚接触Git/Github的同学可以通过阅读下文开始学习如何进行文章的合作编辑。


***


如果不会用 GIT，那么可以在 Github 上的 [cosx.org](https://github.com/cosname/cosx.org/) 库里打开相应的文件（切记**不要在自己账号下的 cosx.org 库里面打开！**），点击编辑按钮直接编辑 .md 文件，随后 Github 会指导你提交合并请求（pull request，简称 PR）：

![screen shot 2017-03-16 at 5 20 07 pm](https://cloud.githubusercontent.com/assets/163582/24021099/2c45cf90-0a6d-11e7-9cba-d67d555ce51a.png)

编辑完提交 PR 之后，如果评审要求更多的修改，请不要关闭 PR，而是先找到 PR 对应的 GIT 分支，在那个分支中找到上次修改的文件继续修改，提交修改后，新的修改会继续显示在 PR 中。在每个 PR 页面顶部的标题下面会显示分支名称，例如下图是[PR#19](https://github.com/cosname/cosx.org/pull/19)：

![GIT 分支](https://cloud.githubusercontent.com/assets/163582/24068899/5533acc8-0b68-11e7-9acf-60bce3ac1630.png)

它的作者是 `RockYanshi`，分支名称为 `patch-2`，那么作者应该从 https://github.com/RockYanshi/cosx.org 库中找到 patch-2 分支，并从中找到文件 2015-01-04-talking-about-data-scientist.md 继续修改。

![path-2 分支](https://cloud.githubusercontent.com/assets/163582/24068541/8667490c-0b5f-11e7-9db0-839e1d584d7d.png)

如果会用 GIT，那么按照一般的套路走就可以了，点 Fork 按钮把这个库复制到自己账户下，建新的分支，比如 `git checkout -b yihui/0317`，然后开始工作，最后把新的分支推上 Github，然后提交合并请求。不太推荐每次都用你的 master 分支，而是一篇文章对应一个分支，要特别注意，每次新建分支的时候**先回到主分支**再建，例如：

```sh
git checkout master
git checkout -b edit/0317
```

这里的分支名称 `edit/0317` 是任意给的，你可以自己根据具体情况命名分支。
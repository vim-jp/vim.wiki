このレポジトリは vim-jp メンバーが協力してパッチを作成するためのワークスペースとして vim/vim をフォークしました。
お題に対して project を作成し、協力してパッチを作成して PR するような運用を想定しています。
みんななかよく遊びましょう。

### 古い説明 (2017/11/27 以前)

[![Build Status](https://travis-ci.org/vim-jp/vim.svg?branch=master%2Bci)](https://travis-ci.org/vim-jp/vim)

このレポジトリは vim-jp メンバーが協力してパッチを作成するための [vim/vim](https://github.com/vim/vim) のフォークです。
vim-jp 

フォークの目的は CI を実行することです。

CIの結果は以下で確認できます。

*   [Travis-CI](https://travis-ci.org/vim-jp/vim)
*   [Appveyor](https://ci.appveyor.com/project/koron/vim) ~~(organizationの下にぶら下げられないみたい)~~

[簡単なスクリプト](https://gist.github.com/koron/1c050af4331d7efe4ddc)を用いて、定期的に vim/vim の master の内容を master+ci ブランチに反映させています。
スクリプトの改良については [vim-jp/issues](https://github.com/vim-jp/issues/issues) にまでお知らせください。

---

##### English

This repository is a temporal fork from [vim/vim](https://github.com/vim/vim).

The purpose of forking is executing CI.

You can access CI results at below.

*   [Travis-CI](https://travis-ci.org/vim-jp/vim)
*   [Appveyor](https://ci.appveyor.com/project/koron/vim)

We are using [a simple script](https://gist.github.com/koron/1c050af4331d7efe4ddc) to mirror changes from master branch of vim/vim to master+ci of vim-jp/vim.
If you have any idea to improve that script, please notify it to [vim-jp/issues](https://github.com/vim-jp/issues/issues).
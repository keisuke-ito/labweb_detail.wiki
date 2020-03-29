## SSH Keyの設定について

### GitHubにSSH Keyを設定する方法

#### 公開鍵・秘密鍵を生成する
GitHubに鍵を登録するには公開鍵を設定していください。\
(※ 間違っても秘密鍵は設定しないでくださいね。)

まず、鍵を入れるフォルダに移動
```
$ cd ~/.ssh
```

次に以下のコマンドで鍵を生成します。
```
$ ssh-keygen -t rsa
```
色々とオプションはありますが、ここではこれでいいです。\
すると、以下のように表示されると思います。
```
$ ssh-keygen -t rsa\
Generating public/private rsa key pair.\
Enter file in which to save the key (/Users/(username)/.ssh/id_rsa):\
Enter passphrase (empty for no passphrase):\
Enter same passphrase again:\
```
3回エンターを押せば、id_rsaとid_rsa.pubが生成されます。\
(※ 既にid_rsaが存在する人は上書きされてしまうので注意が必要)\
もし、違う名前で生成したい場合は
```
$ ssh-keygen -t rsa\
Generating public/private rsa key pair.\
Enter file in which to save the key (/Users/(username)/.ssh/id_rsa):id_github_rsa\
Enter passphrase (empty for no passphrase):\
Enter same passphrase again:\
```
などとしておくと良いと思います。

なお、2回目、3回目のエンターはパラフレーズの設定(パスワード的なもの)をしないことを示しますが、慣れてない場合はしなくていいと思います。

※ 名前を指定しない時は勝手に~/.ssh内に鍵を生成してくれますが、上記のように名前を指定するときは~/.ssh内にいないとこの中に生成してくれないので注意です。


#### 公開鍵をGitHubにアップする
自分のアカウント上の「Settings」にある「SSH and GPG keys」のをクリックすると、以下の画面が表示されるので、\
画面右上の「Add SSH key」のボタンを押す。

![image](https://user-images.githubusercontent.com/48672394/77838413-a2ee5d00-71ae-11ea-8a96-7fae4112ea2b.png)

「title」に公開鍵名、「key」に公開鍵の中身を入力。\
なお、鍵の中身のクリップボードへのコピーは
```
$ pbcopy < ~/.ssh/id_rsa.pub
```
※ 鍵の名前は自分の生成したもの

で出来る。


#### 接続の確認
```
$ ssh -T git@github.com
```
で返ってきたら接続完了。\
多分、こんな感じ
```
$ ssh -T git@github.com
Hi (account名)! You've successfully authenticated, but GitHub does not provide shell access.
```

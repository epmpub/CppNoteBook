### 4. 推荐直接改用 SSH

如果你经常操作 GitHub，我更推荐 SSH，而不是 HTTPS。

先检查：

```
ssh -T git@github.com
```

如果成功，会看到类似：

```
Hi andyhu5! You've successfully authenticated, but GitHub does not provide shell access.
```

然后把 remote 改成 SSH：

```
git remote set-url origin git@github.com:epmpub/utools.git
```

检查：

```
git remote -v
```

应该是：

```
origin  git@github.com:epmpub/utools.git (fetch)
origin  git@github.com:epmpub/utools.git (push)
```

然后：

```
git pull origin main
git push origin main
```

### 5. 还有一个重要问题：你的 upstream

日志里有：

```
git log --oneline --cherry main...main@{upstream}
```

以及：

```
Unable to read file:
...
refs/remotes/origin/main
```

这说明本地目前可能还没有：

```
origin/main
```

这个并不是根本错误，而是因为：

```
git pull
```

根本没有成功，所以 Git 没有更新本地的 remote-tracking branch。

可以执行：

```
git branch -vv
```

看一下：

```
* main xxxx [origin/main] ...
```

是否存在。

如果没有，可以在认证问题解决后：

```
git fetch origin
```

然后：

```
git branch -vv
```
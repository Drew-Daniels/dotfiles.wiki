## Software Installation

Install `man-db` package and create `mandb` database for debugging & help:

```bash
sudo pacman -S man-db
sudo mandb
```

Install most important packages first:

```bash
sudo pacman -S wget automake mise chezmoi shfmt jq git-credential-oauth ripgrep git-delta fish fzf fd-find bat ctags awscli
```

Install dependencies required to build `ruby`:

https://github.com/rbenv/ruby-build/wiki#arch-linux

```bash
pacman -S --needed base-devel rust libffi libyaml openssl zlib
```

Install secondary dependencies:

```bash

```

# rime-linux

## Description

- ![Tiger Code](https://www.tiger-code.com/)
- ![Rime Ice (Double Pinyin)](https://github.com/iDvel/rime-ice)
- ![Rime Japanese](https://github.com/gkovacs/rime-japanese)

## Install dependencies

```shell
paru -S rime-ice-double-pinyin-git rime-pinyin-zhwiki rime-pinyin-moegirl
```

## Clone dotfiles

```shell
mv ~/.local/share/fcitx5/rime ~/.local/share/fcitx5/rime.old

git clone https://github.com/AllenWu233/rime-linux ~/.local/share/fcitx5/rime
# Or:
# git clone https://github.com/AllenWu233/rime-linux
# ln -s <rime-linux-path> ~/.local/share/fcitx5/rime
```

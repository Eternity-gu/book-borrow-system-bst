# 书籍借阅管理系统（BST / AVL）

C 语言数据结构课程设计项目：用**二叉搜索树（BST）**组织图书数据，实现图书管理、借阅归还与统计查询，并提供 Win32 图形界面。

## 功能

- 图书的增、删、改、查（关键字为书号），先序 / 中序遍历输出
- 借阅与归还：借阅人、借出日期、应还日期、在借 / 已归还状态
- 统计：图书总数、树高、在借册数、馆藏总量
- 算法性能观察：最近一次查找的比较次数、累计旋转次数
- 图形界面（`gui.c`）：列表视图与树形视图、借阅记录页
- 同一套代码可切换**普通 BST** 与 **AVL 平衡树**（`-DUSE_AVL=0/1`），便于对比树高与查找效率

## 文件结构

| 文件 | 说明 |
| --- | --- |
| `bst.h` / `bst.c` | 二叉搜索树 / AVL 树的接口与实现（增删查、遍历、统计） |
| `storage.h` / `storage.c` | 数据持久化（图书与借阅记录读写） |
| `gui.c` | Win32 图形界面 |
| `test_core.c` | 数据层自测程序 |
| `build.bat` | 一键编译脚本（MinGW / gcc） |

## 编译

依赖 MinGW（gcc）。运行 `build.bat`，或手动编译：

```bash
# 界面版（AVL 平衡树）
gcc -Wall -Wextra -O2 -mwindows -municode -static -o BookBorrowSystemV2.exe gui.c bst.c storage.c -lcomctl32 -lcomdlg32 -lgdi32 -luser32

# 界面版（普通 BST，对比用）
gcc -Wall -Wextra -O2 -mwindows -municode -static -DUSE_AVL=0 -o BookBorrowSystemBST.exe gui.c bst.c storage.c -lcomctl32 -lcomdlg32 -lgdi32 -luser32

# 数据层自测
gcc -Wall -Wextra -O2 -o test_core.exe test_core.c bst.c storage.c
```

## 界面预览

![树形视图](界面-树形.png)

![列表视图](界面-列表.png)

![借阅记录](界面-借阅记录.png)
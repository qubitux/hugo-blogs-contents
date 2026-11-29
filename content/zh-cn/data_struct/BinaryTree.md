---
title: "二叉树：递归建树与三种遍历"
author: ["Hongbin Qu"]
date: 2024-10-15T00:00:00+08:00
tags: ["二叉树"]
categories: ["数据结构"]
draft: false
---

## 概要 {#概要}

二叉树是一种 **非线性** 数据结构：每个节点至多有两个子节点，分别称为左子节点 `leftChild` 与右子节点 `rightChild` 。它既可以递归地描述（一棵树 = 根节点 + 左子树 + 右子树），也天然适合用递归算法处理。

本笔记基于源码 `BinaryTree.c` 与 `BinaryTreePonP.c` ，重点记录两点：

1.  用「先序序列 + `#` 空节点标记」递归建树；
2.  建树函数中 **返回值指针** 与 **二级指针** 两种写法的区别。


## 基本术语 {#基本术语}

| 术语      | 含义            |
|---------|---------------|
| 根节点 root | 树的最顶层节点  |
| 叶子节点 leaf | 没有子节点的节点 |
| 边 edge   | 连接两个节点的指针 |
| 度 degree | 一个节点的子节点个数 |
| 层次 level | 从根节点（第 1 层）向下递增 |
| 高度 height | 从最深叶子到当前节点的边数 |


## 二叉树的常见形态 {#二叉树的常见形态}

1.  **完美二叉树** ：每一层都被填满，叶子都在最底层，其余节点度均为 2。
2.  **完全二叉树** ：除最底层外每一层填满，且最底层节点从左到右排列。
3.  **满二叉树** ：除叶子外，每个节点都有两个子节点。
4.  **平衡二叉树** ：任意节点左右子树高度差的绝对值不超过 1。

结构示意：

```text
        A
       / \
      B   C
     / \
    D   E
```


## 三种深度优先遍历 {#三种深度优先遍历}

递归版先序、中序、后序遍历只有 `printf` 语句的位置不同：

```c
void preOrder(BiTree* T){
    if (T == NULL) return;
    printf("%c", T->data);   // 先访问根
    preOrder(T->leftChild);
    preOrder(T->rightChild);
}

void inOrder(BiTree* T){
    if (T == NULL) return;
    inOrder(T->leftChild);
    printf("%c", T->data);   // 中间访问根
    inOrder(T->rightChild);
}

void postOrder(BiTree* T){
    if (T == NULL) return;
    postOrder(T->leftChild);
    postOrder(T->rightChild);
    printf("%c", T->data);   // 最后访问根
}
```

三者都属于 **深度优先搜索** （DFS），靠函数调用栈实现，遵循 **后进先出** （LIFO）规则。


## 建树：两种指针写法 {#建树-两种指针写法}


### 返回指针版（~BinaryTree.c~） {#返回指针版-binarytree-dot-c}

```c
BiTree* createTree(){
    BiTree* T;
    char input;
    scanf("%c", &input);
    if (input == '#') {
        T = NULL;
    } else {
        T = (BiTree*)malloc(sizeof(BiTree));
        T->data = input;
        T->leftChild  = createTree();
        T->rightChild = createTree();
    }
    return T;
}
```

以 `#` 表示空节点，按 **先序** 顺序输入即可建树。


### 二级指针版（~BinaryTreePonP.c~） {#二级指针版-binarytreeponp-dot-c}

```c
void createTree(BiTree** T){   // *T 本质上是一个地址
    char ch;
    scanf("%c", &ch);
    if (ch == '#') {
        *T = NULL;
    } else {
        (*T) = (BiTree*)malloc(sizeof(BiTree));
        (*T)->data = ch;
        createTree(&((*T)->leftChild));
        createTree(&((*T)->rightChild));
    }
}
```

> 为什么这里要传 `BiTree**` ？
>
> 因为要在函数内部 **修改指针本身** （让它指向新 `malloc` 的节点）。C 语言参数按值传递，若只传 `BiTree*` ，修改的只是指针的副本，调用者拿不到新地址。传入指针的地址 `&T` 后，通过 `*T` 才能真正改到调用者的指针。


## 易错点与常见误解 {#易错点与常见误解}

1.  递归建树与递归遍历的 **终止条件** 必须放在最前（~T `= NULL~ 或 ~input =` '#'~），否则会解引用空指针。
2.  `(*T)->data` 的括号不能省：先解引用得到节点，再取成员。
3.  先序序列中 `#` 的个数必须与真实空指针一一对应，否则建出来的树会变形。


## 术语表 {#术语表}

| **中文** | **English**    | **Meaning here** |
|--------|----------------|------------------|
| 二叉树 | Binary Tree    | 每个节点至多两个子节点的树 |
| 先序遍历 | pre-order      | 根 → 左 → 右     |
| 中序遍历 | in-order       | 左 → 根 → 右     |
| 后序遍历 | post-order     | 左 → 右 → 根     |
| 二级指针 | double pointer | 指向指针的指针   |


## 自测 {#自测}

-   给定先序序列 `AB##C##` ，画出对应二叉树，并写出其中序序列。
-   若把 `createTree` 从返回指针版改成二级指针版，~main~ 里的调用应如何修改？

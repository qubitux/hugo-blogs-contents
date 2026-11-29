---
title: "循环双向链表：首尾相连的链表"
author: ["Hongbin Qu"]
date: 2024-10-14T00:00:00+08:00
tags: ["双向链表", "循环链表"]
categories: ["数据结构"]
draft: false
---

## 概要 {#概要}

循环双向链表（circular doubly linked list）在双向链表的基础上，把 **头节点的 `pre` 指向尾节点、尾节点的 `next` 指回头节点** ，形成一个闭环。这样从任意节点出发都能沿任一方向走遍全表，遍历时不再以 `NULL` 为终点，而是以「回到头节点」为终点。

本笔记基于源码 `doubleLinkLoop.c` ，头节点的 `data` 字段同样被复用为 **长度计数器** 。

结构示意：

```text
    +---------------------------------+
    |                                 v
  [head] <-> [1] <-> [2] <-> [3] <-> [head]
    ^                                 |
    +---------------------------------+
```


## 结构定义 {#结构定义}

```c
typedef struct Node{
    int data;
    struct Node* pre;
    struct Node* next;
} Node;
```


## 基本操作 {#基本操作}


### 初始化 {#初始化}

关键区别：头节点的两个指针都 **指向自己** ，而不是 `NULL` 。

```c
Node* InitLink(){
    Node* headNode = (Node*)malloc(sizeof(Node));
    headNode->data = 0;
    headNode->next = headNode;
    headNode->pre  = headNode;
    return headNode;
}
```


### 头插 {#头插}

空表（~L-&gt;data == 0~）时需要同时改头节点的两个指针：

```c
void headInsert(Node* L, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    if (L->data == 0) {          // 空表
        node->next = L;
        node->pre  = L;
        L->next = node;
        L->pre  = node;
        L->data++;
    } else {                     // 非空表
        node->next = L->next;
        node->pre  = L;
        L->next->pre = node;
        L->next = node;
        L->data++;
    }
}
```


### 尾插 {#尾插}

先沿 `next` 走到最后一个节点（其 `next` 指回头节点），再挂到尾部：

```c
void tailInsert(Node* L, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    if (L->data == 0) {          // 空表，逻辑同头插
        node->next = L;
        node->pre  = L;
        L->next = node;
        L->pre  = node;
        L->data++;
    } else {
        node->next = L;
        Node* curNode = L->next;
        while (curNode->next != L)     // 循环终止：后继是头节点
            curNode = curNode->next;
        node->pre = curNode;
        curNode->next = node;
        L->data++;
    }
}
```


### 删除指定值 {#删除指定值}

与普通双向链表不同，这里要 **同时维护前后两个方向** 的指针：

```c
void delElement(Node* L, int data){
    if (L->data == 0) {
        printf("no arguments in link\n");
    } else {
        Node* currentNode = L->next;
        while (currentNode->data != data)
            currentNode = currentNode->next;
        currentNode->pre->next = currentNode->next;
        currentNode->next->pre = currentNode->pre;
        free(currentNode);
        L->data--;
    }
}
```


### 打印 {#打印}

```c
void printLink(Node* L){
    Node* cur = L->next;
    while (cur != L) {           // 回到头节点即结束
        printf("%d->", cur->data);
        cur = cur->next;
    }
    printf("NULL\n");
}
```


## 易错点与常见误解 {#易错点与常见误解}

1.  **循环终止条件** 从「遇到 ~NULL~」变成「回到头节点 ~L~」，写错会死循环。
2.  空表时头插/尾插必须同时改 `next` 与 `pre` 两个指针，漏一个环就断了。
3.  删除时若链表为空却继续查找，~currentNode-&gt;data~ 会解引用到头节点，逻辑出错。


## 术语表 {#术语表}

| **中文** | **English**          | **Meaning here** |
|--------|----------------------|------------------|
| 循环链表 | circular linked list | 尾节点指回头节点的链表 |
| 哨兵节点 | sentinel node        | 头节点，本身不存业务数据 |
| 空表   | empty list           | 只有头节点、长度为 0 的状态 |


## 自测 {#自测}

-   空表上 `headInsert` 与 `tailInsert` 的处理有何共同点？
-   若把头插的非空分支去掉，只保留空表分支，连续头插 1、2、3 会发生什么？

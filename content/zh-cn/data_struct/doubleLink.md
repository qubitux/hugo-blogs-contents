---
title: "双向链表：头插、尾插与删除"
author: ["Hongbin Qu"]
date: 2024-10-13T00:00:00+08:00
tags: ["双向链表"]
categories: ["数据结构"]
draft: false
---

## 概要 {#概要}

双向链表（doubly linked list）的每个节点同时持有 **前驱** `pre` 与 **后继** `next` 两个指针，因此既能向前也能向后遍历。相比单链表，它多存一个指针、多占空间，但换来的是 **删除节点无需单独维护前驱** 的便利——待删节点自己就知道它的前驱是谁。

本笔记基于源码 `doubleLink.c` ，其中 **头节点** 的 `data` 字段被复用为 **链表长度计数器** （初始化时置 0，每次插入 +1、删除 -1）。

结构示意：

```text
NULL <- [head] <-> [1] <-> [2] <-> [3] -> NULL
```


## 结构定义 {#结构定义}

```c
typedef struct Node{
    int data;
    struct Node* pre;   // 指向前驱节点
    struct Node* next;  // 指向后继节点
} Node;
```


## 基本操作 {#基本操作}


### 初始化 {#初始化}

```c
Node* initLink(){
    Node* headNode = (Node*)malloc(sizeof(Node));
    headNode->data = 0;   // 长度计数器
    headNode->pre  = NULL;
    headNode->next = NULL;
    return headNode;
}
```


### 头插 {#头插}

头插的关键是 **四步改链** ，且空表与非空表略有区别：

```c
void headInsert(Node* L, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    if (L->data == 0) {          // 空表
        node->next = L->next;    // NULL
        node->pre  = L;
        L->next = node;
        L->data++;
    } else {                     // 非空表
        node->pre  = L;
        node->next = L->next;
        L->next->pre = node;     // 原首节点的前驱指向新节点
        L->next = node;
        L->data++;
    }
}
```

> 插入时 **先处理新节点的两个指针** ，再改原链表节点的指针，可以避免丢失后继地址。


### 尾插 {#尾插}

```c
void tailInsert(Node* L, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    node->next = NULL;
    Node* currentNode = L;
    while (currentNode->next)     // 走到最后一个节点
        currentNode = currentNode->next;
    currentNode->next = node;
    node->pre = currentNode;
    L->data++;
}
```


### 删除指定值 {#删除指定值}

```c
void delElement(Node* L, int data){
    Node* preNode = L;
    Node* currentNode = L->next;
    while (currentNode->data != data) {
        preNode = currentNode;
        currentNode = currentNode->next;
    }
    preNode->next = currentNode->next;
    free(currentNode);
    L->data--;
}
```

> 此处的删除只解开了 **后继** 指针 `next` ，并未维护被删节点后继的 `pre` 指针。打印依赖 `next` 所以仍能正常输出，但若要支持 **反向遍历** ，还需补上把后继的 `pre` 指回前驱这一句。


## 易错点与常见误解 {#易错点与常见误解}

1.  头插的四步中，~L-&gt;next-&gt;pre = node~ 不能漏，否则原首节点仍指回头节点。
2.  尾插前必须先用循环找到末尾，直接插会断链。
3.  `delElement` 若删除的是 **尾节点** ，~currentNode-&gt;next~ 为 `NULL` ，解引用会崩溃。


## 术语表 {#术语表}

| **中文** | **English** | **Meaning here**  |
|--------|-------------|-------------------|
| 前驱   | predecessor | 指向前一个节点的指针 `pre` |
| 后继   | successor   | 指向后一个节点的指针 `next` |
| 头节点 | head node   | 不存业务数据的哨兵节点 |


## 自测 {#自测}

-   在空表上连续头插 1、2、3，再尾插 4，打印顺序是什么？
-   若要在 `delElement` 中补全反向指针维护，代码应如何改？

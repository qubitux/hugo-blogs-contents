---
title: "栈：链式实现的 LIFO 结构"
author: ["Hongbin Qu"]
date: 2024-10-14T00:00:00+08:00
tags: ["栈", "链表", "LIFO"]
categories: ["数据结构"]
draft: false
---

## 概要 {#概要}

栈（stack）是一种 **后进先出** （LIFO，Last In First Out）的线性结构：最后压入的元素最先弹出。它只有两个核心操作—— **入栈** `push` 与 **出栈** `pop` ，都在同一端（栈顶）进行。

本笔记基于源码 `stack.c` ，用 **单链表** 实现栈：头节点之后就是 **栈顶** ，头节点的 `data` 字段被复用为 **元素个数计数器** 。

结构示意（栈顶在头部）：

```text
push:  [head] <- [3] <- [2] <- [1]   (3 是栈顶)
pop:   [head] -> [2] -> [1]          (弹出 3)
```


## 结构定义 {#结构定义}

```c
typedef struct Node{
    int data;
    struct Node* next;
} Node;
```


## 基本操作 {#基本操作}


### 初始化 {#初始化}

```c
Node* InitNode(){
    Node* headNode = (Node*)malloc(sizeof(Node));
    headNode->data = 0;
    headNode->next = NULL;
    return headNode;
}
```


### 入栈（头插） {#入栈-头插}

入栈就是往头节点后插入新节点，新节点始终成为 **新栈顶** ：

```c
void stackPush(Node* S, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    if (S->data == 0) {          // 空栈
        node->next = NULL;
        S->next = node;
        S->data++;
    } else {                     // 非空栈
        node->next = S->next;
        S->next = node;
        S->data++;
    }
}
```

> 空栈与非空栈的差别只在 `node->next` 是 `NULL` 还是原栈顶。由于空栈时 `S->next` 本就是 `NULL` ，两者其实可以合并为 `node->next = S->next` 一种写法。


### 出栈（头删） {#出栈-头删}

出栈总是取走头节点之后的那个节点，并返回其数据：

```c
int stackPop(Node* S){
    if (S->data == 0) {          // 空栈，无元素可弹
        printf("stack is no elements\n");
        return -1;
    } else {
        Node* currentNode = S->next;
        int valuePop = currentNode->data;
        S->next = currentNode->next;
        free(currentNode);
        S->data--;
        return valuePop;
    }
}
```


### 打印 {#打印}

```c
void stackPrint(Node* S){
    Node* currentNode = S->next;
    while (currentNode) {
        printf("%d", currentNode->data);
        currentNode = currentNode->next;
    }
    printf("NULL\n");
}
```


## 为什么用链表实现栈 {#为什么用链表实现栈}

1.  链式栈 **不会满** ，只要内存够就能一直入栈，避免了顺序栈的容量上限。
2.  头插、头删都是 `O(1)` 操作，天然契合栈顶在头部的要求。
3.  代价是每个节点多存一个 `next` 指针，比顺序栈多耗空间。


## 易错点与常见误解 {#易错点与常见误解}

1.  出栈前必须先判断 `S->data == 0` ，否则空栈解引用会崩溃。
2.  头节点本身不存业务数据，打印时要从 `S->next` 开始，否则会把计数器的值也打出来。
3.  出栈返回的是被弹节点的数据，别忘了 `free` 掉节点，否则内存泄漏。


## 术语表 {#术语表}

| **中文** | **English** | **Meaning here** |
|--------|-------------|------------------|
| 栈     | stack       | 后进先出的线性结构 |
| 入栈   | push        | 在栈顶插入元素   |
| 出栈   | pop         | 从栈顶取出并删除元素 |
| 栈顶   | top         | 允许插入和删除的一端 |


## 自测 {#自测}

-   依次 `push` 1、2、3，再 `pop` 一次，剩余栈的打印顺序是什么？
-   `stackPush` 的空栈分支与非空栈分支能否合并？合并后的代码应怎么写？

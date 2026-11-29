---
title: "循环单链表：首尾相连的链表"
author: ["Hongbin Qu"]
date: 2024-10-12T00:00:00+08:00
tags: ["单链表", "循环链表"]
categories: ["数据结构"]
draft: false
---

## 概要 {#概要}

循环单链表（circular singly linked list）把单链表 **尾节点的 `next` 指回头节点** ，形成一个环。与普通单链表相比，它没有 `NULL` 终点，遍历时以「回到头节点」作为结束条件；好处是从任意节点出发都能走完整个环。

本笔记基于源码 `singalLinkLoop.c` ，头节点的 `data` 字段被复用为 **长度计数器** 。

结构示意：

```text
    +-----------------------------+
    |                             v
  [head] -> [1] -> [2] -> [3] -> [head]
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

头节点的 `next` 指向 **自己** ，而不是 `NULL` ：

```c
Node* InitzaLink(){
    Node* headNode = (Node*)malloc(sizeof(Node));
    headNode->data = 0;
    headNode->next = headNode;
    return headNode;
}
```


### 头插 {#头插}

与普通单链表完全一致，~node-&gt;next = L-&gt;next~ 自然处理了空表与非空表两种情况：

```c
void headInsert(Node* L, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    node->next = L->next;
    L->next = node;
    L->data++;
}
```


### 尾插 {#尾插}

先沿 `next` 走到「后继是头节点」的那个节点，再把它接上新节点：

```c
void tailInsert(Node* L, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    Node* currentNode = L->next;
    while (currentNode->next != L)   // 循环终止：后继是头节点
        currentNode = currentNode->next;
    currentNode->next = node;
    node->next = L;                  // 新尾节点指回头节点
    L->data++;
}
```


### 删除指定值 {#删除指定值}

```c
void delNode(Node* L, int data){
    Node* preNode = L;
    Node* currentNode = L->next;
    while (currentNode != L) {       // 绕环一圈为界
        if (currentNode->data != data) {
            preNode = currentNode;
            currentNode = currentNode->next;
        } else {
            preNode->next = currentNode->next;
            free(currentNode);
            break;
        }
    }
}
```


### 打印 {#打印}

```c
void printfList(Node* L){
    Node* node = L->next;
    while (node != L) {              // 回到头节点即结束
        printf("%d", node->data);
        node = node->next;
    }
    printf("NULL\n");
}
```


## 易错点与常见误解 {#易错点与常见误解}

1.  **循环终止条件** 从「遇到 ~NULL~」变成「回到头节点 ~L~」，写错会死循环。
2.  尾插的最后一步 `node->next = L` 不能漏，否则新节点指向空、环就断了。
3.  初始化时 `headNode->next = headNode` 是空表成立的根基，漏了会让后续遍历出问题。


## 术语表 {#术语表}

| **中文** | **English**                 | **Meaning here** |
|--------|-----------------------------|------------------|
| 循环单链表 | circular singly linked list | 尾节点指回头节点的单链表 |
| 哨兵节点 | sentinel node               | 头节点，本身不存业务数据 |
| 空表   | empty list                  | 只有头节点、长度为 0 的状态 |


## 自测 {#自测}

-   为什么循环单链表的头插不需要区分空表与非空表？
-   打印函数的循环条件若写成 `while (node->next != L)` 会少打印哪一个节点？

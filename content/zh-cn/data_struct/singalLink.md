---
title: "单链表：头插、尾插与删除"
author: ["Hongbin Qu"]
date: 2024-10-12T00:00:00+08:00
tags: ["单链表"]
categories: ["数据结构"]
draft: false
---

## 概要 {#概要}

单链表（singly linked list）是最基础的链式结构：每个节点只存一个 **后继** 指针 `next` ，因此只能 **单向** 遍历。它的优点是插入、删除无需搬动数据，只需改指针；缺点是不能直接访问前驱，删除节点时必须额外记录前驱。

本笔记基于源码 `point.c` 与 `singalLink.md` ，头节点的 `data` 字段被复用为 **长度计数器** 。

结构示意：

```text
[head] -> [1] -> [2] -> [3] -> NULL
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
Node* initLinkList(){
    Node* init_node = (Node*)malloc(sizeof(Node));
    init_node->data = 0;
    init_node->next = NULL;
    return init_node;
}
```


### 头插 {#头插}

新节点插到头节点之后、原首节点之前：

```c
void headInsert(Node* head_node, int data){
    Node* node = (Node*)malloc(sizeof(Node));
    node->next = head_node->next;   // 新节点指向原首节点
    node->data = data;
    head_node->next = node;         // 头节点指向新节点
    head_node->data++;              // 长度 +1
}
```

> 头插只需两步改链，天然适合用作 **栈** 的 `push` 操作（见 `Stack` 目录）。


### 尾插 {#尾插}

先从头走到最后一个节点（其 `next` 为 ~NULL~），再挂到尾部：

```c
void tailInsert(Node* head_node, int data){
    Node* head = head_node;
    Node* node = (Node*)malloc(sizeof(Node));
    node->data = data;
    node->next = NULL;
    head_node = head_node->next;
    while (head_node->next)          // 走到最后一个节点
        head_node = head_node->next;
    head_node->next = node;          // 把尾节点接上新节点
    head->data++;
}
```


### 删除指定值 {#删除指定值}

单链表删除必须 **边遍历边记录前驱** `pre_node` ：

```c
void Delete(Node* head_node, int data){
    Node* current  = head_node->next;
    Node* pre_node = head_node;
    while (current){
        if (current->data == data){
            pre_node->next = current->next;   // 前驱跨过被删节点
            free(current);
            break;
        }
        pre_node = current;
        current = current->next;
    }
}
```


## 二级指针：绕不开的一课 {#二级指针-绕不开的一课}

`singalLink.md` 用了大量篇幅讨论 **二级指针** 。核心结论：

> 一级指针保存的是 **数据地址** ，二级指针保存的是 **一级指针的地址** 。当你想在函数里改变调用者的指针（例如让它指向新分配的节点），就必须传入指针的地址，即二级指针；否则修改只作用于副本，函数返回后一切照旧。

相关实验代码见 `singalLink.md` 与 `point.c` 中的指针取值示例。


## 易错点与常见误解 {#易错点与常见误解}

1.  尾插若在空表上直接执行，~head_node-&gt;next~ 为空，解引用会崩溃；示例代码假定表非空。
2.  删除时忘记维护 `pre_node` ，会导致被删节点前后断链。
3.  `while (head_node->next)` 的判断依赖「尾节点 `next` 为 ~NULL~」，若误用循环链表写法会死循环。


## 术语表 {#术语表}

| **中文** | **English**        | **Meaning here** |
|--------|--------------------|------------------|
| 单链表 | singly linked list | 每个节点只有一个后继指针 |
| 头节点 | head node          | 不存业务数据的哨兵节点 |
| 二级指针 | double pointer     | 指向指针的指针   |


## 自测 {#自测}

-   连续头插 1、2、3 后，链表的实际顺序是什么？为什么？
-   若删除的是 **尾节点** ，~pre_node-&gt;next = current-&gt;next~ 会把尾指针改成什么值？

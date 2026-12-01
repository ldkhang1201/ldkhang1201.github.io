---
layout: post
title: nanoalloc, a memory allocator (not from scratch)
---
I am working on remote memory allocation lately. So I think I could create a distributed lock free allocator which I will gradually improve versions to versions from a simple allocator. In this article, it is better to keep the scope small so everyone can keep track on, the later improvements will go into next articles (if i still want to write).

We will go from the design to the implementation, then i will have tests (written by my AI pal) that we will work on to improve the program until we achive our goal.

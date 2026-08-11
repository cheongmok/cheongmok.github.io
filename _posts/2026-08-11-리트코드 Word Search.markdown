---
layout: post
title:  "리트코드 Word Search"
date:   2026-08-11 16:36:08 +0900
categories: algorithm
tags: [leetcode, typescript]
---

# [Word Search](https://leetcode.com/problems/word-search/)

## 문제개요
- m x n 보드와 단어가 주어지고, 단어가 존재하는지 반환
- 단어는 연속적으로 상하좌우에 인접한 셀에 있는 글자를 통해 구성되고, 같은 셀은 한번만 사용

## 제한사항
- m == board.length
- n == board[i].length
- 1 <= m, n <= 6
- 1 <= word.length <= 15
- board[i][j] 와 word는 오직 소문자와 대문자 알파벳으로 구성

## 문제풀이

보드 크기가 작으므로, 각 셀을 시작으로 dfs

상하좌우 인접셀을 확인하면서
- 보드 범위를 벗어나면 false
- 단어를 만들 수 없으면 false
- 이미 방문한 셀이면 false
- 단어를 완성하면 true

```
function exist(board: string[][], word: string): boolean {
    const DONE = '.';
    const [rows, cols] = [board.length, board[0].length];
    
    const dfs = (row: number, col: number, length: number): boolean => {
        if (length === word.length) {
            return true;
        }

        // not in board
        if (row < 0 || row >= rows || col < 0 || col >= cols) {
            return false;
        }

        const current = board[row][col];

        // not matched
        if (current !== word[length]) {
            return false;
        }
        // visited
        if (current === DONE) {
            return false;
        }

        board[row][col] = DONE;

        const result = dfs(row + 1, col, length + 1) || dfs(row - 1, col, length + 1) || dfs(row, col + 1, length + 1) || dfs(row, col - 1, length + 1);
        
        board[row][col] = current;
        return result;
    }

    for (let row = 0; row < rows; ++row) {
        for (let col = 0; col < cols; ++col) {
            if (dfs(row, col, 0)) return true;
        }
    }

    return false;
};
```

## 회고

Hard 난이도에 Word Search2 문제가 있는데... 지금 문제는 단순히 dfs로 word 하나만 찾으면 되지만 저 문제는 3만개의 단어를 존재하는지 안하는지 확인해야함

그래서 다른 방법도 생각을 해보긴 해야할듯
[Word Search II](https://leetcode.com/problems/word-search-ii/)
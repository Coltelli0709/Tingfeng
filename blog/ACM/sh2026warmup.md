---
title: 热身赛
date: 2026-12-05
category: 临阵磨枪
description: 补一下热身赛B、D题。
tags: [2026ICPC上海站热身赛]
---

# B
> 我已经有了天衣无缝的设计，但是我堪忧的代码能力一夫当关。

## 思路
很明显，第1轮的信息是可以完整传递给第2轮的，然而第2轮与第3轮之间只能传递长度为256的01串。
那么，我们需要的信息是什么？
很明显，只有最长子序列的信息是不够的，因为L+M的LIS不一定能和R完成最棒的拼装。所以我们需要的是`len + minmax`，也就是递增子序列的长度和其最右元素的最小大小。
case：1 3 1 4 5
len = 1时，minmax = 1，也就是取最小的数就可以；
len = 2时，minmax = 2，序列取{1, 2}；
len = 3时，minmax = 4，序列取{1, 3, 4}；
……
因为minmax - len变大的同时，可能的递增子序列长度也在减小，毕竟minmax一定是严格递增的，既然如此，长度为256的01串完全够用。

## 传递
01串初始为全0，若len = a时，minmax = b，则将第b个0置1，而前面恰好已经有a-1个1，所以len也被传递了出来。

## 接续
接下来在pass 3中拿到R部分，和01串传递出来的可能性拼拼装装即可。

## 局限性
由于我并不熟悉这个算法，所以只能先写暴力实现，然后慢慢剪枝优化，空悲切。

## gpt的帮助！
“第三轮其实比你预想的还要简单：不需要重新寻找首位最大的定长递增子序列，也不需要枚举 L+M 与 R 的拼接方式。
“因为你传递的 tail 数组，本身就是 LIS 贪心算法在处理完 L+M 之后的完整状态。第三轮只需要恢复这个状态，再继续用 R 中的元素更新 tail 即可。”

## code
``` cpp
#include<bits/stdc++.h>
using namespace std;

//global
int n; vector<int> v; int tmp;
//
void upt(vector<int> &tail){
    for(int &x : v){
        auto it = lower_bound(tail.begin(), tail.end(), x);
        if(it == tail.end()) tail.push_back(x);
        else *it = x;
    }
}
//
void solve1(){
    cin>>n;
    for(int i = 0; i<n; i++){cin>>tmp; v.push_back(tmp);}
    for(int &c : v) cout<<c<<" ";
    tmp = 256 - n;
    while(tmp--) cout<<0<<" ";
    cout<<endl; return;
}
//
void solve2(){
    cin>>n;
    while(n--){cin>>tmp; v.push_back(tmp);}
    for(int i = 0; i<256; i++){
        cin>>tmp; if(tmp)v.push_back(tmp);
    }
    //now v get(赛场上不知道怎么切中文输入法)
    //找有最小末位元素的定长子序列
    vector<int> tail;
    upt(tail);
    //output
    int mes[256] = {0};
    for(int i = 0; i<tail.size(); i++) mes[tail[i]-1] = 1;
    for(int i = 0; i<256; i++) cout<<mes[i]<<" ";
    cout<<endl;
}
//
void solve3(){
    cin>>n;
    while(n--){cin>>tmp; v.push_back(tmp);}
    vector<int> tail;
    for(int i = 0; i < 256; i++){
        cin>>tmp;
        if(tmp) tail.push_back(i + 1);
    }
    upt(tail);
    cout<<tail.size()<<endl;
}

int main(){
    //speed up
    ios::sync_with_stdio(0);
    cin.tie(0);
    int p; cin>>p;
    switch (p)
    {
    case 1:
        solve1(); break;
    case 2:
        solve2(); break;    
    default:
        solve3(); break;
    }
}
```

## 碎碎念
敲注释的时间其实很奢侈，热身赛刚坐到电脑前的时候我手都在抖，我不敢慢悠悠地敲我心爱的#define ll long long，全局变量//global variebles也只敢写//global，测试组数T声明的时候都不敢把手往右上角挪一下加一个=1，冒号遍历的时候不敢花一点时间加&……
赛场的鼠标灵敏度很快，因为linux实验我全都使用wsl做的，所以对它也不熟悉，我看不惯英文，我也不知道怎么让指针慢一点，于是更害怕了。
我像给别人装环境那样装模做样地在终端里g++ --version之后发现还是run不了，绑定了ctrl+c/v的鼠标侧键也没有了，键盘依旧包浆，我真是吓坏了。

# D
好累，有空再写，希望明天多一些小巧思题。
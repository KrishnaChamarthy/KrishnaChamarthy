<h1 align="center">Hey, I’m Krishna Chamarthy 👋</h1>

<p align="center">
  🎓 M.Tech in Computer Science &amp; Engineering at <strong>IIT Kanpur</strong><br>
  💜 Joining <strong>Stripe</strong> as a Software Engineering Intern in summer 2027
</p>

<p align="center">
  <a href="https://krishnachamarthy.netlify.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-7045CA?style=for-the-badge&amp;logo=netlify&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/krishna-chamarthy-291409187/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0967B2?style=for-the-badge"></a>
  <a href="https://codeforces.com/profile/DraGon9236"><img alt="Codeforces" src="https://img.shields.io/badge/Codeforces-087D76?style=for-the-badge&amp;logo=codeforces&amp;logoColor=white"></a>
  <a href="https://leetcode.com/u/chamarthysr/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-B34B10?style=for-the-badge&amp;logo=leetcode&amp;logoColor=white"></a>
</p>

I like getting a program to work. I *really* like finding out where the last few nanoseconds went. 🔍

I spend most of my time writing C and C++, playing around with computer architecture, and solving problems on Codeforces. I also teach introductory computing labs at IIT Kanpur, where I get to help students track down their first C bugs.

<p align="center">
  <img alt="C++20" src="https://img.shields.io/badge/C%2B%2B20-2459A8?style=flat-square&amp;logo=cplusplus&amp;logoColor=white">
  <img alt="C" src="https://img.shields.io/badge/C-6055AC?style=flat-square&amp;logo=c&amp;logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-30709B?style=flat-square&amp;logo=python&amp;logoColor=FFE178">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-303643?style=flat-square&amp;logo=linux&amp;logoColor=FFD54F">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-C34027?style=flat-square&amp;logo=pytorch&amp;logoColor=white">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-08796D?style=flat-square&amp;logo=apachekafka&amp;logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-126CBA?style=flat-square&amp;logo=docker&amp;logoColor=white">
</p>

## 🛠️ Things I’ve built

### ⚡ [Limit order book & matching engine](https://github.com/KrishnaChamarthy/limit-order-book)

How fast can you match orders on a single thread? My C++20 engine averaged **27.4 ns per operation** on an Apple M4 across a mix of adds, cancels and crosses, with **zero heap allocations after startup**.

<details>
<summary>How I checked the numbers 🔬</summary>

I preallocated the order pool and used a two-level bitmap to find the best prices. Then I counted calls to `operator new` to check for allocations and ran randomized tests against a simpler `std::map` implementation to catch matching errors.

</details>

### 🧠 Hiding CXL memory latency

The clue was an almost idle link. PageRank ran **9.1% slower** with a mix of DRAM and CXL memory, yet only 20 of 128 link slots were busy. I used that spare bandwidth to fetch CXL data 16 cache lines ahead. In SimCXL, PageRank ended up **4.5% faster than the all-DRAM baseline**.

### 🐧 Live patching on Linux

I taught a running key-value server new commands without restarting it or dropping a single TCP connection. On Linux x86-64, the patch took **4.35 ms**, rollback took **626 µs**, and each patched call added **6.10 ns**.

### 🎯 [Real-time conversion prediction](https://github.com/KrishnaChamarthy/DeepFM-Realtime-Conversion-Engine)

I built DeepFM from scratch in PyTorch to predict whether a shopper would make a purchase. I trained it on **1 million Taobao events** and served it through Kafka at about **0.75 ms per inference**.

## 🏆 Where I compete

| Platform | Rank | Peak rating | Best finish |
| --- | --- | ---: | --- |
| [Codeforces · DraGon9236](https://codeforces.com/profile/DraGon9236) | 🔵 Expert | **1715** | 381st · Round 1124 (Div. 2) |
| [LeetCode · chamarthysr](https://leetcode.com/u/chamarthysr/) | 🛡️ Knight | **2072** | 234th · Biweekly 185 |

🎓 I placed **118th in India** in GATE CSE 2026.

## 🌱 A little more about me

- 🏦 At **Northern Trust**, I built a Kafka pipeline that handled 50,000 events a minute and cut end-to-end latency from 15 seconds to 2.
- 🪐 I’ve also looked for planets in tiny dips in starlight. I wrote about it in [my exoplanet preprint](https://arxiv.org/abs/2506.17665).

---

<p align="center">
  Got a favorite C++ trick or a contest problem you’re proud of solving?<br>
  <a href="https://www.linkedin.com/in/krishna-chamarthy-291409187/"><strong>I’d love to hear about it 👋</strong></a>
</p>

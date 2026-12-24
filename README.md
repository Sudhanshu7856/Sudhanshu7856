[![Sudhanshu Kumar — C++17, data structures and algorithms. The maximum subarray [4, −1, 2, 1] sums to 6.](./assets/maximum-subarray.svg)](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L27-L37)

I’m a B.Tech student interested in software engineering. I use **C++** to test how algorithms handle edge cases such as duplicates and all-negative arrays.

### [C++ DSA Practice](https://github.com/Sudhanshu7856/cpp-dsa-practice) &nbsp; [![C++ checks](https://github.com/Sudhanshu7856/cpp-dsa-practice/actions/workflows/cpp.yml/badge.svg)](https://github.com/Sudhanshu7856/cpp-dsa-practice/actions/workflows/cpp.yml)

Four C++17 implementations with [worked examples](https://github.com/Sudhanshu7856/cpp-dsa-practice#understand-the-solutions), complexity analysis and [24 automated checks](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L70-L93).

[Two Sum](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L14-L25) · [Maximum subarray](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L27-L37) · [Sliding window](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L39-L52) · [Counting set bits](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L54-L62)

<details>
<summary><strong>Why keep −1 in the maximum subarray?</strong></summary>

A subarray must be contiguous. Keeping `−1` connects `4` to `[2, 1]`. We give up one point to gain three, so the sum rises from **4** to **6**.

[Kadane’s algorithm](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L27-L37) decides at each position whether to start a new subarray or extend the previous one. Tracking the best sum ending at each position and the best sum overall takes **O(n) time** and **O(1) extra space**.

**All-negative input**  ·  For `[−8, −3, −6]`, the best nonempty subarray is `[−3]`. Initializing both sums with the first element prevents an incorrect result of zero.

[See both test cases](https://github.com/Sudhanshu7856/cpp-dsa-practice/blob/3bd85c9b29edaa1b6adadb619ac78dd4c0089aec/practice.cpp#L77-L78) · [View the latest test runs](https://github.com/Sudhanshu7856/cpp-dsa-practice/actions/workflows/cpp.yml)

</details>

### Education

**B.Tech in Computer Science and Engineering (CSE)**  
Amity University Noida · Class of 2027

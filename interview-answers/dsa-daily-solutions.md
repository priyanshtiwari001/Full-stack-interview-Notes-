# Daily DSA solutions — JavaScript

Each day starts with an example. Open brute force, then the optimized solution. Compare time and auxiliary space, excluding returned output unless stated. Map and Set bounds assume expected constant-time access. Strings use the problem’s alphabet; numeric examples assume standard interview constraints and safe arithmetic. Linked-list nodes have val and next; tree nodes have val, left and right with null children. Each snippet runs independently; adapt the function name and node fields to the TUF starter. Design exercises return an object or closure exposing the required operations. Use fresh inputs when testing mutating solutions.

[Daily checklist and TUF links](dsa-daily-plan.md)

<a id="day-1"></a>
## Day 1 — Two Sum

**Hash map · P0** · [Practice](https://takeuforward.org/practice/dsa/two-sum)

Return the indices of two distinct entries whose sum equals the target. Assume exactly one valid pair.

```text
[3,3], target 6 → [0,1]
```

**Interviewer follow-up.** Why look up the complement before storing the current index? Trace the duplicate case above. At index 0 the map is empty, so store 3. At index 1 the map contains the earlier 3, so return both indices. Storing first could pair index 0 with itself. The table traces a second input with target 10.

| Index | Value | Complement | Action |
|---:|---:|---:|---|
| 0 | 4 | 6 | Store 4 → 0 |
| 1 | 1 | 9 | Store 1 → 1 |
| 2 | 9 | 1 | Return [1, 2] |

```js
const nums = [4, 1, 9, 7];
const target = 10;
```

```mermaid
flowchart LR
  A["Read value"] --> B{"Complement already stored?"}
  B -->|Yes| C["Return the earlier and current indices"]
  B -->|No| D["Store value and index"]
  D --> A
```

<details><summary>1. Brute force</summary>

Check every pair of distinct indices, O(n²)/O(1).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(nums, target) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === target) return [i, j];
    }
  }
  return [];
}
```

</details>

<details><summary>2. Optimized solution</summary>

Look up target minus current value among earlier indices, O(n) expected/O(n).

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function optimized(nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (seen.has(complement)) return [seen.get(complement), i];
    seen.set(nums[i], i);
  }
  return [];
}
```

</details>

<a id="day-2"></a>
## Day 2 — Valid Anagram

**Hash map · P0** · [Practice](https://takeuforward.org/practice/dsa/valid-anagram)

Decide whether two lowercase English strings contain the same multiset of characters.

```text
"aab","abb" → false
```

<details><summary>1. Brute force</summary>

Sort both strings and compare, O(n log n) time and O(n) storage in JS.

**Time / auxiliary space.** O(n log n) / O(n)

```js
function bruteForce(s, t) {
  return [...s].sort().join("") === [...t].sort().join("");
}
```

</details>

<details><summary>2. Optimized solution</summary>

Compare lengths and count letters, O(n) time and O(1) space for lowercase English.

**Time / auxiliary space.** O(n) / O(26)

```js
function optimized(s, t) {
  if (s.length !== t.length) return false;
  const counts = new Int32Array(26);
  for (let i = 0; i < s.length; i++) {
    counts[s.charCodeAt(i) - 97]++;
    counts[t.charCodeAt(i) - 97]--;
  }
  return counts.every(count => count === 0);
}
```

</details>

<a id="day-3"></a>
## Day 3 — Group Anagrams

**Hash map · P0** · [Practice](https://takeuforward.org/practice/dsa/group-words-by-anagrams)

Group lowercase English words by whether they contain exactly the same letters with the same multiplicities. Group order is immaterial.

```text
["eat","tea","tan"] → [["eat","tea"],["tan"]]
```

<details><summary>1. Brute force</summary>

Compare each incoming word's counts with existing groups, up to O(n²L) for fixed alphabet.

**Time / auxiliary space.** O(nL + 26n²) / O(26n) for group signatures, with bounded letter counts

```js
function signature(word) {
  const counts = new Uint32Array(26);
  for (const c of word) counts[c.charCodeAt(0) - 97]++;
  return counts.join(",");
}

function bruteForce(words) {
  const groups = [];
  for (const word of words) {
    const key = signature(word);
    const group = groups.find(group => group.key === key);
    if (group) group.words.push(word);
    else groups.push({ key, words: [word] });
  }
  return groups.map(group => group.words);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Key a Map by a delimited 26-count signature for lowercase English, O(nL+n·26) time; one bucket per signature.

**Time / auxiliary space.** Expected O(nL + 26n) / O(26n) for keys, excluding returned groups

```js
function signature(word) {
  const counts = new Uint32Array(26);
  for (const c of word) counts[c.charCodeAt(0) - 97]++;
  return counts.join(",");
}

function optimized(words) {
  const groups = new Map();
  for (const word of words) {
    const key = signature(word);
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(word);
  }
  return [...groups.values()];
}
```

</details>

<a id="day-4"></a>
## Day 4 — Contains Duplicate

**Hash set · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/contains-duplicate)

Decide whether any value occurs at least twice in the input array.

```text
[1,2,1] → true
```

<details><summary>1. Brute force</summary>

Compare every pair, O(n²)/O(1).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(nums) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] === nums[j]) return true;
    }
  }
  return false;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Insert into a Set and stop on a repeated value, expected O(n)/O(n).

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function optimized(nums) {
  const seen = new Set();
  for (const n of nums) {
    if (seen.has(n)) return true;
    seen.add(n);
  }
  return false;
}
```

</details>

<a id="day-5"></a>
## Day 5 — Longest Consecutive Sequence

**Hash set · P0** · [Practice](https://takeuforward.org/practice/dsa/longest-consecutive-sequence-in-an-array)

Return the length of the longest run of consecutive integer values in an unsorted array. Ignore duplicate occurrences.

```text
[100,4,200,1,3,2,2] → 4
```

<details><summary>1. Brute force</summary>

From every value, repeatedly search the array for its successor; duplicates can multiply work.

**Time / auxiliary space.** O(n³) upper bound / O(1)

```js
function bruteForce(nums) {
  let best = 0;
  for (const start of nums) {
    let end = start;
    while (nums.includes(end + 1)) end++;
    best = Math.max(best, end - start + 1);
  }
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Build a Set; start a run only when x−1 is absent. Expected O(n)/O(n).

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function optimized(nums) {
  const values = new Set(nums);
  let best = 0;
  for (const start of values) {
    if (values.has(start - 1)) continue;
    let end = start;
    while (values.has(end + 1)) end++;
    best = Math.max(best, end - start + 1);
  }
  return best;
}
```

</details>

<a id="day-6"></a>
## Day 6 — Best Time to Buy and Sell Stock

**Array traversal · P0** · [Practice](https://takeuforward.org/practice/dsa/best-time-to-buy-and-sell-stock)

Given daily prices, return the largest profit from one buy followed by one later sale. Return zero when every trade loses money.

```text
[7,1,5,3,6,4] → 5
```

<details><summary>1. Brute force</summary>

Try every buy/sell pair, O(n²).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(prices) {
  let best = 0;
  for (let buy = 0; buy < prices.length; buy++) {
    for (let sell = buy + 1; sell < prices.length; sell++) {
      best = Math.max(best, prices[sell] - prices[buy]);
    }
  }
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Track the cheapest earlier day and best profit, O(n) time and O(1) space.

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(prices) {
  let cheapest = Infinity, best = 0;
  for (const price of prices) {
    best = Math.max(best, price - cheapest);
    cheapest = Math.min(cheapest, price);
  }
  return best;
}
```

</details>

<a id="day-7"></a>
## Day 7 — Maximum Subarray

**Array traversal · P0** · [Practice](https://takeuforward.org/practice/dsa/kadane%27s-algorithm)

For a nonempty integer array, return the largest sum of a nonempty contiguous subarray.

```text
[-3,-1,-2] → -1
```

<details><summary>1. Brute force</summary>

Enumerate starts and extend each running sum, O(n²).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(nums) {
  let best = -Infinity;
  for (let left = 0; left < nums.length; left++) {
    let sum = 0;
    for (let right = left; right < nums.length; right++) {
      sum += nums[right];
      best = Math.max(best, sum);
    }
  }
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Kadane: keep the best sum ending here and the best overall, O(n)/O(1). Initialize from the first value.

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums) {
  let ending = nums[0], best = ending;
  for (let i = 1; i < nums.length; i++) {
    const n = nums[i];
    ending = Math.max(n, ending + n);
    best = Math.max(best, ending);
  }
  return best;
}
```

</details>

<a id="day-8"></a>
## Day 8 — Move Zeroes

**Array traversal · P0** · [Practice](https://takeuforward.org/practice/dsa/move-zeros-to-end)

Move all zeros to the end in place while preserving the order of the other values.

```text
[0,1,0,3] → [1,3,0,0]
```

<details><summary>1. Brute force</summary>

Repeatedly move a zero to the end by shifting later elements, O(n²).

**Time / auxiliary space.** O(n²) / O(1) peak auxiliary aside from JS array internals

```js
function bruteForce(nums) {
  for (let i = nums.length - 1; i >= 0; i--) {
    if (nums[i] === 0) {
      nums.splice(i, 1);
      nums.push(0);
    }
  }
  return nums;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Write nonzeros in order, then fill the tail, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums) {
  let write = 0;
  for (const n of nums) {
    if (n !== 0) nums[write++] = n;
  }
  while (write < nums.length) nums[write++] = 0;
  return nums;
}
```

</details>

<a id="day-9"></a>
## Day 9 — Valid Palindrome

**Two pointers · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/valid-palindrome)

Ignore non-alphanumeric ASCII characters and case, then decide whether the remaining sequence reads identically in both directions.

```text
“A man, a plan, a canal: Panama” → true
```

<details><summary>1. Brute force</summary>

Normalize letters and digits, reverse a copy and compare, O(n)/O(n).

**Time / auxiliary space.** O(n) / O(n)

```js
function bruteForce(s) {
  const clean = s.toLowerCase().replace(/[^a-z0-9]/g, "");
  return clean === [...clean].reverse().join("");
}
```

</details>

<details><summary>2. Optimized solution</summary>

Scan from both ends skipping ignored ASCII characters, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1) for ASCII input

```js
function optimized(s) {
  let left = 0, right = s.length - 1;
  while (left < right) {
    if (!/[a-z0-9]/i.test(s[left])) { left++; continue; }
    if (!/[a-z0-9]/i.test(s[right])) { right--; continue; }
    if (s[left++].toLowerCase() !== s[right--].toLowerCase()) return false;
  }
  return true;
}
```

</details>

<a id="day-10"></a>
## Day 10 — 3Sum

**Two pointers · P0** · [Practice](https://takeuforward.org/practice/dsa/3-sum)

Return every distinct value triple summing to zero. The three entries must occupy different indices.

```text
[-1,0,1,2,-1,-4] → [-1,-1,2] and [-1,0,1]
```

<details><summary>1. Brute force</summary>

Try every triple; canonicalize and deduplicate, O(n³) before output handling.

**Time / auxiliary space.** O(n³) / O(t) for t unique triples

```js
function bruteForce(nums) {
  const unique = new Map();
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      for (let k = j + 1; k < nums.length; k++) {
        if (nums[i] + nums[j] + nums[k] !== 0) continue;
        const triple = [nums[i], nums[j], nums[k]].sort((a, b) => a - b);
        unique.set(triple.join(","), triple);
      }
    }
  }
  return [...unique.values()];
}
```

</details>

<details><summary>2. Optimized solution</summary>

Sort, fix one value, scan remaining range with two pointers, skip duplicates. O(n²) time plus sort workspace and output.

**Time / auxiliary space.** O(n²) / sort workspace, typically O(n) upper bound in JS

```js
function optimized(nums) {
  nums.sort((a, b) => a - b);
  const result = [];
  for (let i = 0; i < nums.length - 2; i++) {
    if (i > 0 && nums[i] === nums[i - 1]) continue;
    let left = i + 1, right = nums.length - 1;
    while (left < right) {
      const sum = nums[i] + nums[left] + nums[right];
      if (sum < 0) left++;
      else if (sum > 0) right--;
      else {
        result.push([nums[i], nums[left], nums[right]]);
        const low = nums[left], high = nums[right];
        while (left < right && nums[left] === low) left++;
        while (left < right && nums[right] === high) right--;
      }
    }
  }
  return result;
}
```

</details>

<a id="day-11"></a>
## Day 11 — Container With Most Water

**Two pointers · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/container-with-most-water)

Choose two vertical walls to maximize the enclosed area, calculated as horizontal distance times the shorter height.

```text
[1,2,1] → 2
```

<details><summary>1. Brute force</summary>

Try all pairs of walls, O(n²)/O(1).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(heights) {
  let best = 0;
  for (let i = 0; i < heights.length; i++) {
    for (let j = i + 1; j < heights.length; j++) {
      best = Math.max(best, (j - i) * Math.min(heights[i], heights[j]));
    }
  }
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Move the shorter wall inward; keeping it cannot improve area at smaller width. O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(heights) {
  let left = 0, right = heights.length - 1, best = 0;
  while (left < right) {
    best = Math.max(best, (right - left) * Math.min(heights[left], heights[right]));
    if (heights[left] <= heights[right]) left++;
    else right--;
  }
  return best;
}
```

</details>

<a id="day-12"></a>
## Day 12 — Maximum Average Subarray I

**Fixed sliding window · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/maximum-average-subarray-i)

Return the largest average of any contiguous window of exactly k items, with 1 ≤ k ≤ n.

```text
[-5,-2,-3], k=2 → -2.5
```

<details><summary>1. Brute force</summary>

Sum every length-k window afresh, O(nk).

**Time / auxiliary space.** O(nk) / O(1)

```js
function bruteForce(nums, k) {
  let best = -Infinity;
  for (let i = 0; i + k <= nums.length; i++) {
    let sum = 0;
    for (let j = i; j < i + k; j++) sum += nums[j];
    best = Math.max(best, sum);
  }
  return best / k;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Maintain a rolling sum by removing the outgoing item, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums, k) {
  let sum = 0, best = -Infinity;
  for (let i = 0; i < nums.length; i++) {
    sum += nums[i];
    if (i >= k) sum -= nums[i - k];
    if (i >= k - 1) best = Math.max(best, sum);
  }
  return best / k;
}
```

</details>

<a id="day-13"></a>
## Day 13 — Find All Anagrams in a String

**Fixed sliding window · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/find-all-anagrams-in-a-string)

Return the starting indices of all substrings that are anagrams of the nonempty lowercase pattern.

```text
"abab","ab" → [0,1,2]
```

<details><summary>1. Brute force</summary>

Sort each length-m window to compare signatures, O(nm log m).

**Time / auxiliary space.** O(nm log m) / O(m) for m-character pattern

```js
function bruteForce(s, p) {
  const key = [...p].sort().join(""), result = [];
  for (let i = 0; i + p.length <= s.length; i++) {
    if ([...s.slice(i, i + p.length)].sort().join("") === key) result.push(i);
  }
  return result;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Maintain counts in a sliding window and compare fixed-size alphabet counts, O(26n) time plus output.

**Time / auxiliary space.** O(26n + m) / O(26)

```js
function optimized(s, p) {
  const counts = new Int32Array(26), result = [];
  for (const c of p) counts[c.charCodeAt(0) - 97]++;
  for (let i = 0; i < s.length; i++) {
    counts[s.charCodeAt(i) - 97]--;
    if (i >= p.length) counts[s.charCodeAt(i - p.length) - 97]++;
    if (i >= p.length - 1 && counts.every(n => n === 0)) result.push(i - p.length + 1);
  }
  return result;
}
```

</details>

<a id="day-14"></a>
## Day 14 — Longest Substring Without Repeating Characters

**Variable sliding window · P0** · [Practice](https://takeuforward.org/practice/dsa/longest-substring-without-repeating-characters)

Find the maximum length of a contiguous substring with no repeated character. The snippets index JavaScript string code units.

```text
"abba" → 2
```

<details><summary>1. Brute force</summary>

Start at every position and extend with a Set until duplicate, O(n²).

**Time / auxiliary space.** O(n²) / O(u) for distinct characters

```js
function bruteForce(s) {
  let best = 0;
  for (let i = 0; i < s.length; i++) {
    const seen = new Set();
    for (let j = i; j < s.length && !seen.has(s[j]); j++) {
      seen.add(s[j]);
      best = Math.max(best, seen.size);
    }
  }
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Track last index per character; advance left only forward, O(n) expected/O(distinct).

**Time / auxiliary space.** Expected O(n) / O(u)

```js
function optimized(s) {
  const last = new Map();
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    if (last.has(s[right])) left = Math.max(left, last.get(s[right]) + 1);
    last.set(s[right], right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

</details>

<a id="day-15"></a>
## Day 15 — Minimum Size Subarray Sum

**Variable sliding window · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/minimum-size-subarray-sum)

For a positive target and positive array values, return the shortest contiguous length whose sum reaches the target, or zero if none qualifies.

```text
[2,3,1,2,4,3], target 7 → 2
```

<details><summary>1. Brute force</summary>

Try every start and extend until target, O(n²).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(target, nums) {
  let best = Infinity;
  for (let i = 0; i < nums.length; i++) {
    let sum = 0;
    for (let j = i; j < nums.length; j++) {
      sum += nums[j];
      if (sum >= target) { best = Math.min(best, j - i + 1); break; }
    }
  }
  return best === Infinity ? 0 : best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

For positive integers shrink a qualifying window to its minimum, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1), positive elements and target

```js
function optimized(target, nums) {
  let sum = 0, left = 0, best = Infinity;
  for (let right = 0; right < nums.length; right++) {
    sum += nums[right];
    while (sum >= target) {
      best = Math.min(best, right - left + 1);
      sum -= nums[left++];
    }
  }
  return best === Infinity ? 0 : best;
}
```

</details>

<a id="day-16"></a>
## Day 16 — Range Sum Query – Immutable

**Prefix sum · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/prefix-sum-introduction-range-sum-query)

Prepare an immutable integer array for repeated inclusive range-sum queries. These implementations return a query function.

```text
[2,-1,4], range [1,2] → 3
```

<details><summary>1. Brute force</summary>

Sum from l through r for each query, O(n) per query.

**Time / auxiliary space.** O(1) setup, O(n) per query / O(1) besides input

```js
function bruteForce(nums) {
  return (left, right) => {
    let sum = 0;
    for (let i = left; i <= right; i++) sum += nums[i];
    return sum;
  };
}
```

</details>

<details><summary>2. Optimized solution</summary>

Precompute prefix[0]=0; answer prefix[r+1]−prefix[l], O(n) setup/storage and O(1) queries.

**Time / auxiliary space.** O(n) setup, O(1) per query / O(n) prefix storage

```js
function optimized(nums) {
  const prefix = [0];
  for (const n of nums) prefix.push(prefix.at(-1) + n);
  return (left, right) => prefix[right + 1] - prefix[left];
}
```

</details>

<a id="day-17"></a>
## Day 17 — Subarray Sum Equals K

**Prefix sum · P0** · [Practice](https://takeuforward.org/practice/dsa/count-subarrays-with-given-sum)

Count all nonempty contiguous subarrays whose sum equals k. Negative values and zeros are allowed.

```text
[1,-1,1], k=1 → 3
```

<details><summary>1. Brute force</summary>

Try all starts and extend a running total, O(n²).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(nums, k) {
  let count = 0;
  for (let i = 0; i < nums.length; i++) {
    let sum = 0;
    for (let j = i; j < nums.length; j++) {
      sum += nums[j];
      if (sum === k) count++;
    }
  }
  return count;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Count earlier prefix sums equal to current−k; seed zero once. O(n) expected/O(n).

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function optimized(nums, k) {
  const frequencies = new Map([[0, 1]]);
  let sum = 0, count = 0;
  for (const n of nums) {
    sum += n;
    count += frequencies.get(sum - k) ?? 0;
    frequencies.set(sum, (frequencies.get(sum) ?? 0) + 1);
  }
  return count;
}
```

</details>

<a id="day-18"></a>
## Day 18 — Binary Search

**Binary search · P0** · [Practice](https://takeuforward.org/practice/dsa/search-x-in-sorted-array)

Locate a target in an ascending sorted array of distinct integers. Return its index or −1.

```text
[-2,0,5], target 0 → index 1
```

<details><summary>1. Brute force</summary>

Scan in order, O(n).

**Time / auxiliary space.** O(n) / O(1)

```js
function bruteForce(nums, target) {
  return nums.indexOf(target);
}
```

</details>

<details><summary>2. Optimized solution</summary>

In a sorted array discard half using the midpoint, O(log n)/O(1).

**Time / auxiliary space.** O(log n) / O(1)

```js
function optimized(nums, target) {
  let left = 0, right = nums.length - 1;
  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}
```

</details>

<a id="day-19"></a>
## Day 19 — Search in Rotated Sorted Array

**Binary search · P0** · [Practice](https://takeuforward.org/practice/dsa/search-in-rotated-sorted-array-i)

Locate a target in an ascending distinct array rotated at an unknown pivot. Return its index or −1.

```text
[4,5,1,2,3], target 2 → 3
```

<details><summary>1. Brute force</summary>

Linear search, O(n).

**Time / auxiliary space.** O(n) / O(1)

```js
function bruteForce(nums, target) {
  return nums.indexOf(target);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Identify the sorted half then test its range, O(log n)/O(1) for distinct values.

**Time / auxiliary space.** O(log n) / O(1), distinct values

```js
function optimized(nums, target) {
  let left = 0, right = nums.length - 1;
  while (left <= right) {
    const mid = left + Math.floor((right - left) / 2);
    if (nums[mid] === target) return mid;
    if (nums[left] <= nums[mid]) {
      if (nums[left] <= target && target < nums[mid]) right = mid - 1;
      else left = mid + 1;
    } else {
      if (nums[mid] < target && target <= nums[right]) left = mid + 1;
      else right = mid - 1;
    }
  }
  return -1;
}
```

</details>

<a id="day-20"></a>
## Day 20 — Valid Parentheses

**Stack · P0** · [Practice](https://takeuforward.org/practice/dsa/valid-paranthesis-checker)

For a string containing only round, square and curly brackets, check that every closer matches the last unclosed opener.

```text
"([)]" → false
```

<details><summary>1. Brute force</summary>

Repeatedly remove adjacent matching pairs until stable, O(n²).

**Time / auxiliary space.** O(n²) / O(n)

```js
function bruteForce(s) {
  let previous;
  do {
    previous = s;
    s = s.replace(/\(\)|\[\]|\{\}/g, "");
  } while (s !== previous);
  return s.length === 0;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Match each closer to the last unmatched opener using a stack, O(n)/O(n).

**Time / auxiliary space.** O(n) / O(n)

```js
function optimized(s) {
  const expected = { "(": ")", "[": "]", "{": "}" }, stack = [];
  for (const c of s) {
    if (c in expected) stack.push(expected[c]);
    else if (stack.pop() !== c) return false;
  }
  return stack.length === 0;
}
```

</details>

<a id="day-21"></a>
## Day 21 — Min Stack

**Stack · P0** · [Practice](https://takeuforward.org/practice/dsa/implement-min-stack)

Design a stack supporting push, pop, top and minimum. Assume all reads and removals are on a nonempty stack.

```text
push 2,1,1; pop; getMin → 1
```

<details><summary>1. Brute force</summary>

Store values; scan for minimum on each query, O(n) per getMin.

**Time / auxiliary space.** O(n) minimum query, O(1) amortized push/pop / O(n)

```js
function bruteForce() {
  const values = [];
  return {
    push: n => values.push(n), pop: () => values.pop(), top: () => values.at(-1),
    getMin: () => values.reduce((a, b) => Math.min(a, b), Infinity)
  };
}
```

</details>

<details><summary>2. Optimized solution</summary>

Store the minimum so far with every pushed value, O(1) per operation and O(n) space.

**Time / auxiliary space.** O(1) amortized per operation / O(n)

```js
function optimized() {
  const entries = [];
  return {
    push(n) { entries.push({ n, min: Math.min(n, entries.at(-1)?.min ?? Infinity) }); },
    pop() { return entries.pop().n; },
    top() { return entries.at(-1).n; },
    getMin() { return entries.at(-1).min; }
  };
}
```

</details>

<a id="day-22"></a>
## Day 22 — Evaluate Reverse Polish Notation

**Stack · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/evaluate-reverse-polish-notation)

Evaluate a valid postfix integer expression with +, −, * and /. Division truncates toward zero.

```text
["4","13","5","/","+"] → 6
```

<details><summary>1. Brute force</summary>

Repeatedly find and replace a reducible operand-operand-operator triple, O(n²).

**Time / auxiliary space.** O(n²) / O(n)

```js
function isOperator(token) {
  return ["+", "-", "*", "/"].includes(token);
}

function calculate(left, right, op) {
  switch (op) {
    case "+": return left + right;
    case "-": return left - right;
    case "*": return left * right;
    case "/": return Math.trunc(left / right);
    default: throw new Error("Unexpected operator");
  }
}

function bruteForce(tokens) {
  const work = [...tokens];
  while (work.length > 1) {
    const i = work.findIndex(isOperator);
    work.splice(i - 2, 3, String(calculate(Number(work[i - 2]), Number(work[i - 1]), work[i])));
  }
  return Number(work[0]);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Push operands, pop right then left operand at each operator; truncate division toward zero. O(n)/O(n).

**Time / auxiliary space.** O(n) / O(n)

```js
function isOperator(token) {
  return ["+", "-", "*", "/"].includes(token);
}

function calculate(left, right, op) {
  switch (op) {
    case "+": return left + right;
    case "-": return left - right;
    case "*": return left * right;
    case "/": return Math.trunc(left / right);
    default: throw new Error("Unexpected operator");
  }
}

function optimized(tokens) {
  const stack = [];
  for (const token of tokens) {
    if (!isOperator(token)) { stack.push(Number(token)); continue; }
    const right = stack.pop(), left = stack.pop();
    stack.push(calculate(left, right, token));
  }
  return stack[0];
}
```

</details>

<a id="day-23"></a>
## Day 23 — Linked List Cycle

**Fast and slow pointers · P0** · [Practice](https://takeuforward.org/practice/dsa/detect-a-loop-in-ll)

Decide whether following next pointers eventually revisits a node in a singly linked list.

```text
A → B → C → B gives true
```

<details><summary>1. Brute force</summary>

Store visited node references, O(n)/O(n).

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function bruteForce(head) {
  const seen = new Set();
  while (head) {
    if (seen.has(head)) return true;
    seen.add(head);
    head = head.next;
  }
  return false;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Slow advances one, fast advances two; meeting implies cycle. O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(head) {
  let slow = head, fast = head;
  while (fast?.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```

</details>

<a id="day-24"></a>
## Day 24 — Middle of the Linked List

**Fast and slow pointers · P0** · [Practice](https://takeuforward.org/practice/dsa/find-middle-of-linked-list)

Return the middle node of a singly linked list. For even length, return the second middle.

```text
A → B → C → D gives C
```

<details><summary>1. Brute force</summary>

Count nodes, then walk floor(n/2) steps, O(n)/O(1), two passes.

**Time / auxiliary space.** O(n) / O(1), two passes

```js
function bruteForce(head) {
  let length = 0;
  for (let node = head; node; node = node.next) length++;
  for (let i = 0; i < Math.floor(length / 2); i++) head = head.next;
  return head;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use slow/fast pointers for one pass, O(n)/O(1); return second middle for even n.

**Time / auxiliary space.** O(n) / O(1), one pass

```js
function optimized(head) {
  let slow = head, fast = head;
  while (fast?.next) {
    slow = slow.next;
    fast = fast.next.next;
  }
  return slow;
}
```

</details>

<a id="day-25"></a>
## Day 25 — Happy Number

**Fast and slow pointers · P0** · [Related TUF practice](https://takeuforward.org/practice/dsa/detect-a-loop-in-ll)

For a positive integer repeatedly sum the squares of its base-ten digits. Decide whether the sequence reaches 1.

```text
19 → 82 → 68 → 100 → 1
```

<details><summary>1. Brute force</summary>

Track all sums of squared digits until one repeats.

**Time / auxiliary space.** O(sd) / O(s) for s visited states and maximum d digits

```js
function digitSquares(n) {
  let sum = 0;
  while (n > 0) { sum += (n % 10) ** 2; n = Math.floor(n / 10); }
  return sum;
}

function bruteForce(n) {
  const seen = new Set();
  while (n !== 1 && !seen.has(n)) {
    seen.add(n);
    n = digitSquares(n);
  }
  return n === 1;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use Floyd cycle detection on the digit-square transformation for constant auxiliary space.

**Time / auxiliary space.** O(sd) / O(1)

```js
function digitSquares(n) {
  let sum = 0;
  while (n > 0) { sum += (n % 10) ** 2; n = Math.floor(n / 10); }
  return sum;
}

function optimized(n) {
  let slow = n, fast = n;
  do {
    slow = digitSquares(slow);
    fast = digitSquares(digitSquares(fast));
  } while (slow !== fast);
  return slow === 1;
}
```

</details>

<a id="day-26"></a>
## Day 26 — Reverse Linked List

**Linked list reversal · P0** · [Practice](https://takeuforward.org/practice/dsa/reverse-a-ll)

Reverse an acyclic singly linked list and return its new head.

```text
A → B → C becomes C → B → A
```

<details><summary>1. Brute force</summary>

Store node references and relink in reverse order, O(n)/O(n).

**Time / auxiliary space.** O(n) / O(n)

```js
function bruteForce(head) {
  const nodes = [];
  for (let node = head; node; node = node.next) nodes.push(node);
  for (let i = nodes.length - 1; i >= 0; i--) nodes[i].next = nodes[i - 1] ?? null;
  return nodes.at(-1) ?? null;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Maintain previous, current and saved next pointers, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(head) {
  let previous = null;
  while (head) {
    const next = head.next;
    head.next = previous;
    previous = head;
    head = next;
  }
  return previous;
}
```

</details>

<a id="day-27"></a>
## Day 27 — Merge Two Sorted Lists

**Linked list reversal · P0** · [Practice](https://takeuforward.org/practice/dsa/merge-sorted-lists-)

Merge two ascending acyclic lists with disjoint nodes and return the sorted head.

```text
[1,4] + [1,3] → [1,1,3,4]
```

<details><summary>1. Brute force</summary>

Collect nodes, sort by value and relink, O(N log N)/O(N).

**Time / auxiliary space.** O(N log N) / O(N) for total N nodes

```js
function bruteForce(left, right) {
  const nodes = [];
  for (let node of [left, right]) {
    while (node) { nodes.push(node); node = node.next; }
  }
  nodes.sort((a, b) => a.val - b.val);
  for (let i = 0; i < nodes.length; i++) nodes[i].next = nodes[i + 1] ?? null;
  return nodes[0] ?? null;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Advance the smaller of two sorted heads and append remaining tail, O(N)/O(1) extra.

**Time / auxiliary space.** O(N) / O(1)

```js
function optimized(left, right) {
  const dummy = { next: null };
  let tail = dummy;
  while (left && right) {
    if (left.val <= right.val) { tail.next = left; left = left.next; }
    else { tail.next = right; right = right.next; }
    tail = tail.next;
  }
  tail.next = left ?? right;
  return dummy.next;
}
```

</details>

<a id="day-28"></a>
## Day 28 — Sort Colors

**Sorting · P0** · [Practice](https://takeuforward.org/practice/dsa/sort-an-array-of-0%27s-1%27s-and-2%27s)

Sort an array consisting only of 0, 1 and 2 in place.

```text
[2,0,2,1] → [0,1,2,2]
```

<details><summary>1. Brute force</summary>

Sort values, O(n log n).

**Time / auxiliary space.** O(n log n) / sort workspace

```js
function bruteForce(nums) {
  return nums.sort((a, b) => a - b);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Dutch national flag maintains 0,1,unknown,2 regions, O(n)/O(1). Recheck any item swapped from the high end.

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums) {
  let low = 0, scan = 0, high = nums.length - 1;
  while (scan <= high) {
    if (nums[scan] === 0) {
      [nums[low], nums[scan]] = [nums[scan], nums[low]];
      low++; scan++;
    } else if (nums[scan] === 2) {
      [nums[scan], nums[high]] = [nums[high], nums[scan]];
      high--;
    } else scan++;
  }
  return nums;
}
```

</details>

<a id="day-29"></a>
## Day 29 — Merge Sorted Array

**Sorting · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/merge-sorted-array)

Merge sorted arrays into the first array, whose first m positions are valid and whose remaining n positions provide capacity for the second array.

```text
[2,0,0], m=1 plus [1,3] → [1,2,3]
```

<details><summary>1. Brute force</summary>

Copy both valid prefixes, sort and write back, O(N log N)/O(N).

**Time / auxiliary space.** O(N log N) / O(N)

```js
function bruteForce(first, m, second, n) {
  const sorted = first.slice(0, m).concat(second.slice(0, n)).sort((a, b) => a - b);
  for (let i = 0; i < sorted.length; i++) first[i] = sorted[i];
  return first;
}
```

</details>

<details><summary>2. Optimized solution</summary>

With capacity in first array, fill from the back using larger tail, O(N)/O(1).

**Time / auxiliary space.** O(N) / O(1)

```js
function optimized(first, m, second, n) {
  let i = m - 1, j = n - 1, write = m + n - 1;
  while (j >= 0) {
    if (i >= 0 && first[i] > second[j]) first[write--] = first[i--];
    else first[write--] = second[j--];
  }
  return first;
}
```

</details>

<a id="day-30"></a>
## Day 30 — Merge Intervals

**Merge intervals · P0** · [Practice](https://takeuforward.org/practice/dsa/merge-intervals)

Merge all overlapping closed intervals. Intervals sharing an endpoint overlap; the order of returned disjoint intervals is immaterial here.

```text
[[1,4],[2,3],[4,6]] → [[1,6]]
```

<details><summary>1. Brute force</summary>

Repeatedly merge overlapping pairs and rescan until stable.

**Time / auxiliary space.** O(n³) upper bound / O(n)

```js
function bruteForce(intervals) {
  const work = intervals.map(pair => [...pair]);
  let changed;
  do {
    changed = false;
    outer: for (let i = 0; i < work.length; i++) {
      for (let j = i + 1; j < work.length; j++) {
        const [a,b] = work[i], [c,d] = work[j];
        if (a > d || c > b) continue;
        work[i] = [Math.min(a,c), Math.max(b,d)];
        work.splice(j, 1);
        changed = true;
        break outer;
      }
    }
  } while (changed);
  return work;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Sort by start, then merge each interval into the last output if overlapping, O(n log n) plus output.

**Time / auxiliary space.** O(n log n) / O(n) sorted copy

```js
function optimized(intervals) {
  const sorted = [...intervals].sort((a, b) => a[0] - b[0]);
  const result = [];
  for (const [start, end] of sorted) {
    const last = result.at(-1);
    if (!last || start > last[1]) result.push([start, end]);
    else last[1] = Math.max(last[1], end);
  }
  return result;
}
```

</details>

<a id="day-31"></a>
## Day 31 — Insert Interval

**Merge intervals · P0** · [Practice](https://takeuforward.org/practice/dsa/insert-interval)

Insert one closed interval into a sorted non-overlapping interval list and return the sorted merged result.

```text
[[1,2],[5,7]] insert [2,5] → [[1,7]]
```

<details><summary>1. Brute force</summary>

Append the interval, sort and merge, O(n log n).

**Time / auxiliary space.** O(n log n) / O(n)

```js
function bruteForce(intervals, added) {
  const sorted = [...intervals, added].sort((a,b) => a[0] - b[0]);
  const result = [];
  for (const [a,b] of sorted) {
    if (result.length && result.at(-1)[1] >= a) result.at(-1)[1] = Math.max(result.at(-1)[1], b);
    else result.push([a,b]);
  }
  return result;
}
```

</details>

<details><summary>2. Optimized solution</summary>

For sorted disjoint intervals copy before, merge overlaps, append after. O(n) time plus output.

**Time / auxiliary space.** O(n) / O(1) besides output

```js
function optimized(intervals, added) {
  let [start, end] = added, i = 0;
  const result = [];
  while (i < intervals.length && intervals[i][1] < start) result.push(intervals[i++]);
  while (i < intervals.length && intervals[i][0] <= end) {
    start = Math.min(start, intervals[i][0]);
    end = Math.max(end, intervals[i++][1]);
  }
  result.push([start,end]);
  while (i < intervals.length) result.push(intervals[i++]);
  return result;
}
```

</details>

<a id="day-32"></a>
## Day 32 — Non-overlapping Intervals

**Merge intervals · P0** · [Practice](https://takeuforward.org/practice/dsa/non-overlapping-intervals)

Return the minimum number of intervals to remove so that the rest do not overlap. An end equal to the next start is allowed.

```text
[[1,2],[2,3],[1,3]] → remove 1
```

<details><summary>1. Brute force</summary>

Enumerate subsets and check compatibility, exponential.

**Time / auxiliary space.** O(2ⁿ + n log n) / O(n)

```js
function bruteForce(intervals) {
  const sorted = [...intervals].sort((a,b) => a[0] - b[0]);
  function most(i, lastEnd) {
    if (i === sorted.length) return 0;
    const skip = most(i + 1, lastEnd);
    if (sorted[i][0] < lastEnd) return skip;
    return Math.max(skip, 1 + most(i + 1, sorted[i][1]));
  }
  return sorted.length - most(0, -Infinity);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Sort by earliest finish and keep compatible intervals. O(n log n); touching endpoints are allowed here.

**Time / auxiliary space.** O(n log n) / O(n) sorted copy

```js
function optimized(intervals) {
  const sorted = [...intervals].sort((a,b) => a[1] - b[1]);
  let lastEnd = -Infinity, removed = 0;
  for (const [start, end] of sorted) {
    if (start < lastEnd) removed++;
    else lastEnd = end;
  }
  return removed;
}
```

</details>

<a id="day-33"></a>
## Day 33 — Maximum Depth of Binary Tree

**Tree DFS · P0** · [Practice](https://takeuforward.org/practice/dsa/maximum-depth-in-bt)

Return the largest number of nodes on a root-to-leaf path. An empty tree has depth zero.

```text
A chain of 3 nodes → depth 3
```

<details><summary>1. Brute force</summary>

Enumerate root-to-leaf paths and store copies to measure their lengths.

**Time / auxiliary space.** O(nh) / O(h²) live path copies for height h

```js
function bruteForce(root) {
  let best = 0;
  function visit(node, path) {
    if (!node) return;
    const next = [...path, node];
    best = Math.max(best, next.length);
    visit(node.left, next);
    visit(node.right, next);
  }
  visit(root, []);
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Compute 1 + max(leftDepth,rightDepth), O(n)/O(h) stack.

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root) {
  function depth(node) {
    if (!node) return 0;
    return 1 + Math.max(depth(node.left), depth(node.right));
  }
  return depth(root);
}
```

</details>

<a id="day-34"></a>
## Day 34 — Diameter of Binary Tree

**Tree DFS · P0** · [Practice](https://takeuforward.org/practice/dsa/diameter-of-binary-tree)

Return the number of edges on the longest path between any two nodes in a binary tree. The path may bypass the root.

```text
Root with two leaves → diameter 2
```

<details><summary>1. Brute force</summary>

Compute left/right heights anew at each node, O(n²) worst case.

**Time / auxiliary space.** O(n²) worst case / O(h)

```js
function bruteForce(root) {
  function height(node) {
    return node ? 1 + Math.max(height(node.left), height(node.right)) : 0;
  }
  function diameter(node) {
    if (!node) return 0;
    return Math.max(height(node.left) + height(node.right), diameter(node.left), diameter(node.right));
  }
  return diameter(root);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Postorder returns height and updates largest sum of child heights, O(n)/O(h). Diameter counts edges.

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root) {
  let diameter = 0;
  function height(node) {
    if (!node) return 0;
    const left = height(node.left), right = height(node.right);
    diameter = Math.max(diameter, left + right);
    return 1 + Math.max(left, right);
  }
  height(root);
  return diameter;
}
```

</details>

<a id="day-35"></a>
## Day 35 — Invert Binary Tree

**Tree DFS · P0** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/invert-binary-tree)

Return the mirror image of a binary tree by exchanging the left and right subtrees at every node.

```text
Root children 2,3 → children 3,2
```

<details><summary>1. Brute force</summary>

Build a mirrored copy, O(n)/O(n) new nodes.

**Time / auxiliary space.** O(n) / O(n) new nodes plus O(h) stack

```js
function bruteForce(root) {
  function mirror(node) {
    return node ? {val:node.val, left:mirror(node.right), right:mirror(node.left)} : null;
  }
  return mirror(root);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Swap child pointers in place at each node, O(n)/O(h) recursion.

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root) {
  function invert(node) {
    if (!node) return null;
    [node.left,node.right] = [node.right,node.left];
    invert(node.left); invert(node.right);
    return node;
  }
  return invert(root);
}
```

</details>

<a id="day-36"></a>
## Day 36 — Binary Tree Level Order Traversal

**Tree BFS · P0** · [Practice](https://takeuforward.org/practice/dsa/level-order-traversal)

Return an array of values per level, ordered left to right from the root downward.

```text
[1,2,3] → [[1],[2,3]]
```

<details><summary>1. Brute force</summary>

For each level traverse from root to collect nodes at that depth, O(nh).

**Time / auxiliary space.** O(nh) / O(h) excluding levels

```js
function bruteForce(root) {
  const levels = [];
  function atDepth(node, depth, row) {
    if (!node) return;
    if (depth === 0) { row.push(node.val); return; }
    atDepth(node.left, depth - 1, row);
    atDepth(node.right, depth - 1, row);
  }
  for (let d = 0; ; d++) {
    const row = [];
    atDepth(root, d, row);
    if (!row.length) break;
    levels.push(row);
  }
  return levels;
}
```

</details>

<details><summary>2. Optimized solution</summary>

BFS with a queue partitioned by level, O(n) time and O(width) live frontier.

**Time / auxiliary space.** O(n) / O(width) excluding levels

```js
function optimized(root) {
  let frontier = root ? [root] : [];
  const levels = [];
  while (frontier.length) {
    levels.push(frontier.map(node => node.val));
    const next = [];
    for (const node of frontier) {
      if (node.left) next.push(node.left);
      if (node.right) next.push(node.right);
    }
    frontier = next;
  }
  return levels;
}
```

</details>

<a id="day-37"></a>
## Day 37 — Binary Tree Right Side View

**Tree BFS · P0** · [Related TUF practice](https://takeuforward.org/practice/dsa/right-left-view-of-bt)

Return the rightmost visible node value at each tree depth.

```text
Root 1 has only left child 2 → [1,2]
```

<details><summary>1. Brute force</summary>

Collect all levels then take last value per level, O(n) stored values.

**Time / auxiliary space.** O(n) / O(n)

```js
function bruteForce(root) {
  let level = root ? [root] : [];
  const rows = [];
  while (level.length) {
    rows.push(level.map(node => node.val));
    level = level.flatMap(node => [node.left,node.right].filter(Boolean));
  }
  return rows.map(row => row.at(-1));
}
```

</details>

<details><summary>2. Optimized solution</summary>

Right-first DFS records first node at each depth, O(n)/O(h) besides result.

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root) {
  const view = [];
  function visit(node, depth) {
    if (!node) return;
    if (depth === view.length) view.push(node.val);
    visit(node.right, depth + 1);
    visit(node.left, depth + 1);
  }
  visit(root, 0);
  return view;
}
```

</details>

<a id="day-38"></a>
## Day 38 — Top K Frequent Elements

**Heap / priority queue · P0** · [Practice](https://takeuforward.org/practice/dsa/top-k-frequent-elements)

Return k distinct values with the highest frequencies; any order is acceptable. Assume 1 ≤ k ≤ distinct count and an unambiguous top-k set.

```text
[1,1,2,3,3,3], k=2 → {3,1}
```

<details><summary>1. Brute force</summary>

Count values and sort frequency pairs, O(n+u log u) for u unique.

**Time / auxiliary space.** O(n+u log u) / O(u) for u unique values

```js
function bruteForce(nums, k) {
  const counts = new Map();
  for (const n of nums) counts.set(n, (counts.get(n) ?? 0) + 1);
  return [...counts].sort((a,b) => b[1]-a[1]).slice(0,k).map(([n]) => n);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Bucket keys by frequency, collect largest buckets until k. O(n) expected time and O(n) space.

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function optimized(nums, k) {
  const counts = new Map();
  for (const n of nums) counts.set(n, (counts.get(n) ?? 0) + 1);
  const buckets = Array.from({length:nums.length+1}, () => []);
  for (const [n,count] of counts) buckets[count].push(n);
  const result = [];
  for (let f = nums.length; f >= 1; f--) {
    for (const n of buckets[f]) {
      result.push(n);
      if (result.length === k) return result;
    }
  }
  return result;
}
```

</details>

<a id="day-39"></a>
## Day 39 — Kth Largest Element in an Array

**Heap / priority queue · P0** · [Practice](https://takeuforward.org/practice/dsa/k-th-largest-element-in-an-array)

Return the kth largest element, counting duplicates separately, for valid positive k.

```text
[3,2,1,5,6,4], k=2 → 5
```

<details><summary>1. Brute force</summary>

Sort descending and read kth, O(n log n).

**Time / auxiliary space.** O(n log n) / O(n)

```js
function bruteForce(nums, k) {
  return [...nums].sort((a,b) => b-a)[k-1];
}
```

</details>

<details><summary>2. Optimized solution</summary>

Randomized quickselect partitions until kth, expected O(n), worst O(n²), O(1) iterative auxiliary. A size-k heap gives predictable O(n log k).

**Time / auxiliary space.** Expected O(n), worst O(n²) / O(1)

```js
function optimized(nums, k) {
  const target = nums.length - k;
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const pivot = nums[lo + Math.floor(Math.random() * (hi-lo+1))];
    let lt = lo, i = lo, gt = hi;
    while (i <= gt) {
      if (nums[i] < pivot) {
        [nums[i], nums[lt]] = [nums[lt], nums[i]]; i++; lt++;
      } else if (nums[i] > pivot) {
        [nums[i], nums[gt]] = [nums[gt], nums[i]]; gt--;
      } else i++;
    }
    if (target < lt) hi = lt - 1;
    else if (target > gt) lo = gt + 1;
    else return pivot;
  }
}
```

</details>

<a id="day-40"></a>
## Day 40 — Koko Eating Bananas

**Binary search on answer · P1** · [Practice](https://takeuforward.org/practice/dsa/koko-eating-bananas)

Find the lowest positive eating speed that finishes all positive piles in h hours. Only one pile can be worked on per hour; h is at least the number of piles.

```text
[3,6,7,11], h=8 → 4
```

<details><summary>1. Brute force</summary>

Test every integer speed until feasible, O(nM) for max pile M.

**Time / auxiliary space.** O(nM) / O(1), maximum pile M, hours ≥ number of piles

```js
function bruteForce(piles, hours) {
  for (let speed = 1; ; speed++) {
    if (piles.reduce((h, pile) => h + Math.ceil(pile / speed), 0) <= hours) return speed;
  }
}
```

</details>

<details><summary>2. Optimized solution</summary>

Binary-search the minimum feasible speed; sum ceil(pile/speed). O(n log M)/O(1).

**Time / auxiliary space.** O(n log(M+1)) / O(1)

```js
function optimized(piles, hours) {
  let low = 1, high = piles.reduce((a, b) => Math.max(a, b), 0);
  while (low < high) {
    const speed = low + Math.floor((high - low) / 2);
    const time = piles.reduce((h, pile) => h + Math.ceil(pile / speed), 0);
    if (time <= hours) high = speed;
    else low = speed + 1;
  }
  return low;
}
```

</details>

<a id="day-41"></a>
## Day 41 — Capacity to Ship Packages Within D Days

**Binary search on answer · P1** · [Practice](https://takeuforward.org/practice/dsa/capacity-to-ship-packages-within-d-days)

Find the least ship capacity that transports all positive weights in their original order within the given positive number of days.

```text
[1,2,3,1,1], days=4 → 3
```

<details><summary>1. Brute force</summary>

Try capacities from max weight through total, simulating each.

**Time / auxiliary space.** O(nS) / O(1), total weight S

```js
function daysNeeded(weights, capacity) {
  let days = 1, load = 0;
  for (const w of weights) {
    if (load + w > capacity) { days++; load = 0; }
    load += w;
  }
  return days;
}

function bruteForce(weights, days) {
  let capacity = weights.reduce((a, b) => Math.max(a, b), 0);
  while (daysNeeded(weights, capacity) > days) capacity++;
  return capacity;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Binary-search capacity; greedily load in order to count days. O(n log(sum))/O(1).

**Time / auxiliary space.** O(n log(S+1)) / O(1)

```js
function daysNeeded(weights, capacity) {
  let days = 1, load = 0;
  for (const w of weights) {
    if (load + w > capacity) { days++; load = 0; }
    load += w;
  }
  return days;
}

function optimized(weights, days) {
  let low = weights.reduce((a, b) => Math.max(a, b), 0);
  let high = weights.reduce((a, b) => a + b, 0);
  while (low < high) {
    const capacity = low + Math.floor((high - low) / 2);
    if (daysNeeded(weights, capacity) <= days) high = capacity;
    else low = capacity + 1;
  }
  return low;
}
```

</details>

<a id="day-42"></a>
## Day 42 — Daily Temperatures

**Monotonic stack · P1** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/daily-temperatures)

For each day return the number of days until a strictly warmer temperature, or zero if none follows.

```text
[70,70,71] → [2,1,0]
```

<details><summary>1. Brute force</summary>

Scan right from each day until warmer, O(n²).

**Time / auxiliary space.** O(n²) / O(1) excluding output

```js
function bruteForce(temps) {
  return temps.map((t, i) => {
    for (let j = i + 1; j < temps.length; j++) if (temps[j] > t) return j - i;
    return 0;
  });
}
```

</details>

<details><summary>2. Optimized solution</summary>

Maintain unresolved indices in a decreasing stack, O(n)/O(n).

**Time / auxiliary space.** O(n) / O(n)

```js
function optimized(temps) {
  const wait = Array(temps.length).fill(0), pending = [];
  for (let i = 0; i < temps.length; i++) {
    while (pending.length && temps[pending.at(-1)] < temps[i]) {
      const day = pending.pop();
      wait[day] = i - day;
    }
    pending.push(i);
  }
  return wait;
}
```

</details>

<a id="day-43"></a>
## Day 43 — Next Greater Element I

**Monotonic stack · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/next-greater-element)

For each queried value, return the first larger value to its right in a reference array, or −1. Both arrays have distinct entries and query is a subset.

```text
query [2,4], reference [2,4,3] → [4,-1]
```

<details><summary>1. Brute force</summary>

For each queried value find it and scan right for a larger value, O(mn).

**Time / auxiliary space.** O(mn) / O(1) excluding output

```js
function bruteForce(query, nums) {
  return query.map(n => {
    for (let i = nums.indexOf(n) + 1; i < nums.length; i++) if (nums[i] > n) return nums[i];
    return -1;
  });
}
```

</details>

<details><summary>2. Optimized solution</summary>

Process the distinct reference array once with a monotonic stack and map answers, O(m+n) expected/O(n).

**Time / auxiliary space.** Expected O(m+n) / O(n)

```js
function optimized(query, nums) {
  const next = new Map(), pending = [];
  for (const n of nums) {
    while (pending.length && pending.at(-1) < n) next.set(pending.pop(), n);
    pending.push(n);
  }
  return query.map(n => next.get(n) ?? -1);
}
```

</details>

<a id="day-44"></a>
## Day 44 — Implement Queue Using Stacks

**Queue · P1** · [Practice](https://takeuforward.org/practice/dsa/implement-queue-using-stack)

Implement FIFO push, pop, peek and empty using only stack operations. Assume valid pop and peek calls.

```text
push A,B; pop; push C; pop → A then B
```

<details><summary>1. Brute force</summary>

Keep newest at bottom by transferring stacks on every push, O(n) push.

**Time / auxiliary space.** O(n) push, O(1) pop / O(n)

```js
function bruteForce() {
  const stack = [];
  return {
    push(x) {
      const temp = [];
      while (stack.length) temp.push(stack.pop());
      stack.push(x);
      while (temp.length) stack.push(temp.pop());
    },
    pop: () => stack.pop(), peek: () => stack.at(-1), empty: () => !stack.length
  };
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use inbound and outbound stacks; transfer only when outbound is empty. Amortized O(1) operations, O(n) storage.

**Time / auxiliary space.** Amortized O(1) per operation / O(n)

```js
function optimized() {
  const incoming = [], outgoing = [];
  function refill() {
    if (!outgoing.length) while (incoming.length) outgoing.push(incoming.pop());
  }
  return {
    push: x => incoming.push(x),
    pop() { refill(); return outgoing.pop(); },
    peek() { refill(); return outgoing.at(-1); },
    empty: () => !incoming.length && !outgoing.length
  };
}
```

</details>

<a id="day-45"></a>
## Day 45 — Number of Recent Calls

**Queue · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/implement-queue-using-arrays)

For strictly increasing ping timestamps t, return the count in the inclusive interval [t−3000,t].

```text
pings 1,100,3001,3002 → counts 1,2,3,3
```

<details><summary>1. Brute force</summary>

Keep all timestamps and count qualifying entries per call, O(n).

**Time / auxiliary space.** O(n) per ping / O(n) retained and transient

```js
function bruteForce() {
  const times = [];
  return t => {
    times.push(t);
    return times.filter(x => x >= t - 3000).length;
  };
}
```

</details>

<details><summary>2. Optimized solution</summary>

For increasing timestamps evict entries older than t−3000 using a deque, amortized O(1) per call; release retired storage.

**Time / auxiliary space.** Amortized O(1) per ping / O(w) maximum active window size

```js
function optimized() {
  let times = [], head = 0;
  return t => {
    times.push(t);
    while (times[head] < t - 3000) head++;
    if (head * 2 > times.length) { times = times.slice(head); head = 0; }
    return times.length - head;
  };
}
```

</details>

<a id="day-46"></a>
## Day 46 — Remove Nth Node From End

**Linked list manipulation · P1** · [Practice](https://takeuforward.org/practice/dsa/remove-nth-node-from-the-back-of-the-ll)

Remove the nth node counting backward from the end and return the resulting head. Assume 1 ≤ n ≤ length.

```text
[1,2], n=2 → [2]
```

<details><summary>1. Brute force</summary>

Count length, then walk to predecessor, O(n)/O(1) in two passes.

**Time / auxiliary space.** O(n) / O(1), two passes

```js
function bruteForce(head, n) {
  const dummy = { next: head };
  let length = 0, previous = dummy;
  for (let node = head; node; node = node.next) length++;
  for (let i = 0; i < length - n; i++) previous = previous.next;
  previous.next = previous.next.next;
  return dummy.next;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use a dummy node and fixed n-node gap for one pass, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1), one pass

```js
function optimized(head, n) {
  const dummy = { next: head };
  let fast = dummy, slow = dummy;
  for (let i = 0; i < n; i++) fast = fast.next;
  while (fast.next) { fast = fast.next; slow = slow.next; }
  slow.next = slow.next.next;
  return dummy.next;
}
```

</details>

<a id="day-47"></a>
## Day 47 — Intersection of Two Linked Lists

**Linked list manipulation · P1** · [Practice](https://takeuforward.org/practice/dsa/find-the-intersection-point-of-y-ll)

Find the first shared node by reference in two acyclic singly linked lists; return null if they never meet.

```text
Equal values in separate nodes → no intersection
```

<details><summary>1. Brute force</summary>

Compare every node identity across the two lists, O(mn).

**Time / auxiliary space.** O(mn) / O(1)

```js
function bruteForce(first, second) {
  for (let a = first; a; a = a.next) {
    for (let b = second; b; b = b.next) if (a === b) return a;
  }
  return null;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Switch each pointer to the other head at end; distances equalize, O(m+n)/O(1) for acyclic lists.

**Time / auxiliary space.** O(m+n) / O(1)

```js
function optimized(first, second) {
  let a = first, b = second;
  while (a !== b) {
    a = a ? a.next : second;
    b = b ? b.next : first;
  }
  return a;
}
```

</details>

<a id="day-48"></a>
## Day 48 — Spiral Matrix

**Matrix traversal · P1** · [Practice](https://takeuforward.org/practice/dsa/print-the-matrix-in-spiral-manner)

Return the elements of a rectangular matrix in clockwise spiral order starting at the top left.

```text
[[1,2,3],[4,5,6]] → [1,2,3,6,5,4]
```

<details><summary>1. Brute force</summary>

Simulate turns with a visited matrix, O(rc)/O(rc) auxiliary.

**Time / auxiliary space.** O(rc) / O(rc)

```js
function bruteForce(grid) {
  if (!grid.length || !grid[0].length) return [];
  const rows = grid.length, cols = grid[0].length, result = [];
  const seen = Array.from({length: rows}, () => Array(cols).fill(false));
  const moves = [[0,1],[1,0],[0,-1],[-1,0]];
  let r = 0, c = 0, dir = 0;
  for (let count = 0; count < rows * cols; count++) {
    result.push(grid[r][c]);
    seen[r][c] = true;
    let nr = r + moves[dir][0], nc = c + moves[dir][1];
    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || seen[nr][nc]) dir = (dir + 1) % 4;
    r += moves[dir][0]; c += moves[dir][1];
  }
  return result;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Shrink top, right, bottom and left boundaries, checking bounds before the final two sides. O(rc)/O(1) besides output.

**Time / auxiliary space.** O(rc) / O(1)

```js
function optimized(grid) {
  const result = [];
  let top = 0, bottom = grid.length - 1, left = 0, right = (grid[0]?.length ?? 0) - 1;
  while (top <= bottom && left <= right) {
    for (let c = left; c <= right; c++) result.push(grid[top][c]);
    top++;
    for (let r = top; r <= bottom; r++) result.push(grid[r][right]);
    right--;
    if (top <= bottom) {
      for (let c = right; c >= left; c--) result.push(grid[bottom][c]);
      bottom--;
    }
    if (left <= right) {
      for (let r = bottom; r >= top; r--) result.push(grid[r][left]);
      left++;
    }
  }
  return result;
}
```

</details>

<a id="day-49"></a>
## Day 49 — Rotate Image

**Matrix traversal · P1** · [Practice](https://takeuforward.org/practice/dsa/rotate-matrix-by-90-degrees)

Rotate an n-by-n matrix clockwise by 90 degrees in place.

```text
[[1,2],[3,4]] → [[3,1],[4,2]]
```

<details><summary>1. Brute force</summary>

Write cells into a second rotated matrix, O(n²)/O(n²).

**Time / auxiliary space.** O(n²) / O(n²)

```js
function bruteForce(grid) {
  const n = grid.length;
  const copy = Array.from({length:n}, () => Array(n));
  for (let r = 0; r < n; r++) {
    for (let c = 0; c < n; c++) copy[c][n-1-r] = grid[r][c];
  }
  for (let r = 0; r < n; r++) grid[r] = copy[r];
  return grid;
}
```

</details>

<details><summary>2. Optimized solution</summary>

For square matrix transpose then reverse each row, O(n²)/O(1).

**Time / auxiliary space.** O(n²) / O(1)

```js
function optimized(grid) {
  for (let r = 0; r < grid.length; r++) {
    for (let c = r + 1; c < grid.length; c++) {
      [grid[r][c], grid[c][r]] = [grid[c][r], grid[r][c]];
    }
  }
  for (const row of grid) row.reverse();
  return grid;
}
```

</details>

<a id="day-50"></a>
## Day 50 — Set Matrix Zeroes

**Matrix traversal · P1** · [Practice](https://takeuforward.org/practice/dsa/set-matrix-zeroes)

If a matrix cell was originally zero, set every cell in its row and column to zero, in place.

```text
[[1,0],[3,4]] → [[0,0],[3,0]]
```

<details><summary>1. Brute force</summary>

Record zero rows and columns in sets, O(rc)/O(r+c).

**Time / auxiliary space.** O(rc) / O(r+c)

```js
function bruteForce(grid) {
  const rows = new Set(), cols = new Set();
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (grid[r][c] === 0) { rows.add(r); cols.add(c); }
    }
  }
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) if (rows.has(r) || cols.has(c)) grid[r][c] = 0;
  }
  return grid;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use first row/column as markers and preserve their original zero flags, O(rc)/O(1).

**Time / auxiliary space.** O(rc) / O(1)

```js
function optimized(grid) {
  if (!grid.length || !grid[0].length) return grid;
  const firstRow = grid[0].includes(0), firstCol = grid.some(row => row[0] === 0);
  for (let r = 1; r < grid.length; r++) {
    for (let c = 1; c < grid[r].length; c++) {
      if (grid[r][c] === 0) { grid[r][0] = 0; grid[0][c] = 0; }
    }
  }
  for (let r = 1; r < grid.length; r++) {
    for (let c = 1; c < grid[r].length; c++) {
      if (!grid[r][0] || !grid[0][c]) grid[r][c] = 0;
    }
  }
  if (firstRow) grid[0].fill(0);
  if (firstCol) for (const row of grid) row[0] = 0;
  return grid;
}
```

</details>

<a id="day-51"></a>
## Day 51 — Validate Binary Search Tree

**Binary search tree · P1** · [Practice](https://takeuforward.org/practice/dsa/check-if-a-tree-is-a-bst-or-not)

Decide whether each node is strictly between its inherited lower and upper bounds. Duplicate keys are invalid.

```text
Root 5, right 7 with left 4 → false
```

<details><summary>1. Brute force</summary>

Verify all descendants against each node, O(n²) worst case.

**Time / auxiliary space.** O(n²) / O(h)

```js
function bruteForce(root) {
  function all(node, accept) {
    return !node || (accept(node.val) && all(node.left, accept) && all(node.right, accept));
  }
  function valid(node) {
    return !node || (all(node.left, x => x < node.val) && all(node.right, x => x > node.val)
      && valid(node.left) && valid(node.right));
  }
  return valid(root);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Carry strict lower/upper bounds down the tree, O(n)/O(h).

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root) {
  function valid(node, low, high) {
    if (!node) return true;
    if (node.val <= low || node.val >= high) return false;
    return valid(node.left, low, node.val) && valid(node.right, node.val, high);
  }
  return valid(root, -Infinity, Infinity);
}
```

</details>

<a id="day-52"></a>
## Day 52 — Kth Smallest Element in a BST

**Binary search tree · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/kth-smallest-and-largest-element-in-bst)

Return the kth smallest key of a valid BST for 1 ≤ k ≤ number of nodes.

```text
BST with values 1,2,3, k=2 → 2
```

<details><summary>1. Brute force</summary>

Collect and sort values, O(n log n)/O(n).

**Time / auxiliary space.** O(n log n) / O(n)

```js
function bruteForce(root, k) {
  const values = [];
  function visit(node) {
    if (!node) return;
    values.push(node.val); visit(node.left); visit(node.right);
  }
  visit(root);
  return values.sort((a,b) => a-b)[k-1];
}
```

</details>

<details><summary>2. Optimized solution</summary>

Iterative inorder traversal stops at kth, O(h+k)/O(h).

**Time / auxiliary space.** O(h+k) / O(h)

```js
function optimized(root, k) {
  const stack = [];
  let node = root;
  while (node || stack.length) {
    while (node) { stack.push(node); node = node.left; }
    node = stack.pop();
    if (--k === 0) return node.val;
    node = node.right;
  }
}
```

</details>

<a id="day-53"></a>
## Day 53 — Same Tree

**Tree recursion · P1** · [Practice](https://takeuforward.org/practice/dsa/check-if-two-trees-are-identical-or-not)

Determine whether two binary trees have identical shape and matching values at every position.

```text
Same preorder values with different shapes → false
```

<details><summary>1. Brute force</summary>

Serialize both trees with null markers and compare, O(n)/O(n).

**Time / auxiliary space.** O(n+m) / O(n+m) serialized nodes

```js
function bruteForce(first, second) {
  function serialize(node) {
    return node ? [node.val, serialize(node.left), serialize(node.right)] : null;
  }
  return JSON.stringify(serialize(first)) === JSON.stringify(serialize(second));
}
```

</details>

<details><summary>2. Optimized solution</summary>

Compare paired nodes and corresponding children, O(n)/O(h) on matching trees.

**Time / auxiliary space.** O(min(n,m)+1) / O(h) recursive depth

```js
function optimized(first, second) {
  function same(a, b) {
    if (!a || !b) return a === b;
    return a.val === b.val && same(a.left,b.left) && same(a.right,b.right);
  }
  return same(first, second);
}
```

</details>

<a id="day-54"></a>
## Day 54 — Balanced Binary Tree

**Tree recursion · P1** · [Practice](https://takeuforward.org/practice/dsa/check-for-balanced-binary-tree)

Decide whether the two child-subtree heights differ by at most one at every node.

```text
Three-node one-sided chain → false
```

<details><summary>1. Brute force</summary>

Compute subtree heights anew for each node, O(n²) upper bound.

**Time / auxiliary space.** O(n²) upper bound / O(h)

```js
function bruteForce(root) {
  function height(node) { return node ? 1 + Math.max(height(node.left), height(node.right)) : 0; }
  function balanced(node) {
    return !node || (Math.abs(height(node.left)-height(node.right)) <= 1
      && balanced(node.left) && balanced(node.right));
  }
  return balanced(root);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Return height or failure sentinel in one postorder, O(n)/O(h).

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root) {
  function height(node) {
    if (!node) return 0;
    const left = height(node.left);
    if (left === -1) return -1;
    const right = height(node.right);
    if (right === -1 || Math.abs(left - right) > 1) return -1;
    return 1 + Math.max(left, right);
  }
  return height(root) !== -1;
}
```

</details>

<a id="day-55"></a>
## Day 55 — Lowest Common Ancestor

**Tree recursion · P1** · [Practice](https://takeuforward.org/practice/dsa/lca-in-bt)

For two node references present in a binary tree, return their deepest shared ancestor. A node is its own ancestor.

```text
Targets in opposite subtrees → root
```

<details><summary>1. Brute force</summary>

Store both root-to-target paths and take their final shared node.

**Time / auxiliary space.** O(n) / O(h) for paths and stack

```js
function bruteForce(root, p, q) {
  function path(node, target, out) {
    if (!node) return false;
    out.push(node);
    if (node === target || path(node.left,target,out) || path(node.right,target,out)) return true;
    out.pop();
    return false;
  }
  const a = [], b = [];
  path(root,p,a); path(root,q,b);
  let i = 0;
  while (i < a.length && i < b.length && a[i] === b[i]) i++;
  return a[i-1];
}
```

</details>

<details><summary>2. Optimized solution</summary>

DFS returns target or found ancestor; if both sides report a match, current node is LCA. O(n)/O(h), both targets present.

**Time / auxiliary space.** O(n) / O(h)

```js
function optimized(root, p, q) {
  function ancestor(node) {
    if (!node || node === p || node === q) return node;
    const left = ancestor(node.left), right = ancestor(node.right);
    return left && right ? node : left ?? right;
  }
  return ancestor(root);
}
```

</details>

<a id="day-56"></a>
## Day 56 — Subsets

**Backtracking · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/subsets-i)

Return every subset of an array of distinct integers, including the empty subset.

```text
[1,2] → [],[1],[2],[1,2]
```

<details><summary>1. Brute force</summary>

Enumerate bitmasks and scan all positions per mask, O(n·2ⁿ) output work.

**Time / auxiliary space.** O(n·2ⁿ) / O(n) transient per subset

```js
function bruteForce(nums) {
  const result = [];
  for (let mask = 0; mask < 2 ** nums.length; mask++) {
    result.push(nums.filter((_, i) => Math.floor(mask / 2 ** i) % 2 === 1));
  }
  return result;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Backtrack include/exclude and copy each emitted subset; same output-bound order with O(n) path. Avoid JS 32-bit shift overflow for large masks.

**Time / auxiliary space.** O(n·2ⁿ) / O(n) path and recursion, excluding output

```js
function optimized(nums) {
  const result = [], path = [];
  function visit(i) {
    if (i === nums.length) { result.push([...path]); return; }
    visit(i+1);
    path.push(nums[i]); visit(i+1); path.pop();
  }
  visit(0);
  return result;
}
```

</details>

<a id="day-57"></a>
## Day 57 — Permutations

**Backtracking · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/permutations-of-a-string)

Return every ordering of an array of distinct values.

```text
[1,2] → [1,2],[2,1]
```

<details><summary>1. Brute force</summary>

Generate length-n sequences and reject repeated indices, up to nⁿ candidates.

**Time / auxiliary space.** O(n·nⁿ) / O(n) besides output

```js
function bruteForce(nums) {
  const result = [], path = [];
  function visit() {
    if (path.length === nums.length) {
      if (new Set(path).size === nums.length) result.push([...path]);
      return;
    }
    for (const n of nums) { path.push(n); visit(); path.pop(); }
  }
  visit();
  return result;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Choose only unused elements via in-place swaps, O(n·n!) output time and O(n) stack for distinct inputs.

**Time / auxiliary space.** O(n·n!) / O(n) stack besides output

```js
function optimized(nums) {
  const result = [];
  function visit(i) {
    if (i === nums.length) { result.push([...nums]); return; }
    for (let j = i; j < nums.length; j++) {
      [nums[i],nums[j]] = [nums[j],nums[i]];
      visit(i+1);
      [nums[i],nums[j]] = [nums[j],nums[i]];
    }
  }
  visit(0);
  return result;
}
```

</details>

<a id="day-58"></a>
## Day 58 — Combination Sum

**Backtracking · P1** · [Practice](https://takeuforward.org/practice/dsa/combination-sum)

List unique combinations of distinct positive candidates that sum to target. Each candidate may be reused.

```text
[2,3,6,7], target 7 → [2,2,3],[7]
```

<details><summary>1. Brute force</summary>

Enumerate all candidate multiplicities up to target/value and filter sums.

**Time / auxiliary space.** Exponential; at most ∏(1+⌊target/value⌋) leaf choices / O(k+d) for k candidates and max depth d=⌊target/min⌋

```js
function bruteForce(candidates, target) {
  const result = [], path = [];
  function visit(i, sum) {
    if (i === candidates.length) { if (sum === target) result.push([...path]); return; }
    const len = path.length, value = candidates[i];
    for (let count = 0; sum + count*value <= target; count++) {
      visit(i+1, sum + count*value);
      path.push(value);
    }
    path.length = len;
  }
  visit(0,0);
  return result;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Backtrack with nondecreasing candidate index, stop above remaining target. Output-sensitive exponential search; depth ≤ target/minCandidate for distinct positive candidates.

**Time / auxiliary space.** O(k log k + search nodes × (k+d)) upper bound including emitted copies / O(k+d) besides output

```js
function optimized(candidates, target) {
  const result = [], path = [], sorted = [...candidates].sort((a,b) => a-b);
  function visit(start, remaining) {
    if (remaining === 0) { result.push([...path]); return; }
    for (let i = start; i < sorted.length && sorted[i] <= remaining; i++) {
      path.push(sorted[i]); visit(i, remaining-sorted[i]); path.pop();
    }
  }
  visit(0,target);
  return result;
}
```

</details>

<a id="day-59"></a>
## Day 59 — Number of Islands

**Graph DFS · P1** · [Practice](https://takeuforward.org/practice/dsa/number-of-islands)

Count components of string-valued land cells "1" in a rectangular grid using four-directional adjacency.

```text
Diagonal-only land in 2×2 → 2 islands
```

<details><summary>1. Brute force</summary>

Build an explicit graph of land cells and traverse components, O(rc) time/space.

**Time / auxiliary space.** O(rc) / O(rc) including explicit graph

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function bruteForce(grid) {
  const graph = new Map();
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (grid[r][c] !== "1") continue;
      graph.set([r,c].join(), adjacent(grid,r,c).filter(([a,b]) => grid[a][b] === "1").map(cell => cell.join()));
    }
  }
  const seen = new Set();
  let islands = 0;
  for (const key of graph.keys()) {
    if (seen.has(key)) continue;
    islands++;
    const stack = [key]; seen.add(key);
    while (stack.length) {
      for (const neighbor of graph.get(stack.pop())) {
        if (!seen.has(neighbor)) { seen.add(neighbor); stack.push(neighbor); }
      }
    }
  }
  return islands;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Flood fill directly in grid, marking land on discovery. O(rc) time, O(rc) worst-case frontier; saves adjacency storage.

**Time / auxiliary space.** O(rc) / O(rc) worst-case stack; modifies grid

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function optimized(grid) {
  let islands = 0;
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (grid[r][c] !== "1") continue;
      islands++;
      grid[r][c] = "0";
      const stack = [[r,c]];
      while (stack.length) {
        for (const [a,b] of adjacent(grid, ...stack.pop())) {
          if (grid[a][b] === "1") { grid[a][b] = "0"; stack.push([a,b]); }
        }
      }
    }
  }
  return islands;
}
```

</details>

<a id="day-60"></a>
## Day 60 — Max Area of Island

**Graph DFS · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/number-of-islands)

Return the largest four-connected area of numeric land cells 1, or zero if no land exists.

```text
[[1,1],[0,1]] → 3
```

<details><summary>1. Brute force</summary>

Start a fresh flood fill at each land cell without reusing discoveries, O((rc)²).

**Time / auxiliary space.** O((rc)²) / O(rc)

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function bruteForce(grid) {
  let best = 0;
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (!grid[r][c]) continue;
      const seen = new Set([[r,c].join()]), stack = [[r,c]];
      while (stack.length) {
        for (const cell of adjacent(grid,...stack.pop())) {
          const [a,b] = cell, key = cell.join();
          if (grid[a][b] && !seen.has(key)) { seen.add(key); stack.push(cell); }
        }
      }
      best = Math.max(best, seen.size);
    }
  }
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Visit each component once and retain max area, O(rc) time/space worst case.

**Time / auxiliary space.** O(rc) / O(rc); modifies grid

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function optimized(grid) {
  let best = 0;
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (!grid[r][c]) continue;
      grid[r][c] = 0;
      const stack = [[r,c]];
      let area = 0;
      while (stack.length) {
        area++;
        for (const [a,b] of adjacent(grid,...stack.pop())) {
          if (grid[a][b]) { grid[a][b] = 0; stack.push([a,b]); }
        }
      }
      best = Math.max(best, area);
    }
  }
  return best;
}
```

</details>

<a id="day-61"></a>
## Day 61 — Rotting Oranges

**Graph BFS · P1** · [Practice](https://takeuforward.org/practice/dsa/rotten-oranges)

Each minute all rotten oranges infect adjacent fresh oranges in the four cardinal directions. Return the elapsed minutes, or −1 if some remain unreachable; 0 denotes an empty cell.

```text
[[2,1,1],[0,1,1]] → 3
```

<details><summary>1. Brute force</summary>

Simulate complete grid scans per minute, O((rc)²) worst case.

**Time / auxiliary space.** O((rc)²) / O(rc)

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function bruteForce(grid) {
  let minutes = 0;
  while (true) {
    const rot = [];
    let fresh = 0;
    for (let r = 0; r < grid.length; r++) {
      for (let c = 0; c < grid[r].length; c++) {
        if (grid[r][c] !== 1) continue;
        fresh++;
        if (adjacent(grid,r,c).some(([a,b]) => grid[a][b] === 2)) rot.push([r,c]);
      }
    }
    if (!fresh) return minutes;
    if (!rot.length) return -1;
    for (const [r,c] of rot) grid[r][c] = 2;
    minutes++;
  }
}
```

</details>

<details><summary>2. Optimized solution</summary>

Multi-source BFS advances all rotten cells one layer per minute, O(rc) time/space.

**Time / auxiliary space.** O(rc) / O(rc)

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function optimized(grid) {
  let frontier = [], fresh = 0, minutes = 0;
  for (let r = 0; r < grid.length; r++) {
    for (let c = 0; c < grid[r].length; c++) {
      if (grid[r][c] === 2) frontier.push([r,c]);
      if (grid[r][c] === 1) fresh++;
    }
  }
  while (fresh && frontier.length) {
    const next = [];
    for (const [r,c] of frontier) {
      for (const [a,b] of adjacent(grid,r,c)) {
        if (grid[a][b] === 1) { grid[a][b] = 2; fresh--; next.push([a,b]); }
      }
    }
    minutes++; frontier = next;
  }
  return fresh ? -1 : minutes;
}
```

</details>

<a id="day-62"></a>
## Day 62 — Flood Fill

**Graph BFS · P1** · [Practice](https://takeuforward.org/practice/dsa/flood-fill-algorithm)

Starting at the supplied row and column, recolor exactly the four-connected component sharing the seed's original color.

```text
[[1,1],[1,0]], seed (0,0), color 2 → [[2,2],[2,0]]
```

<details><summary>1. Brute force</summary>

Repeatedly scan for original-color neighbors of the growing region.

**Time / auxiliary space.** O((rc)²) / O(rc)

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function bruteForce(grid, sr, sc, color) {
  const old = grid[sr][sc], marked = new Set([[sr,sc].join()]);
  let previous;
  do {
    previous = marked.size;
    for (let r = 0; r < grid.length; r++) {
      for (let c = 0; c < grid[r].length; c++) {
        if (grid[r][c] === old && adjacent(grid,r,c).some(cell => marked.has(cell.join()))) marked.add([r,c].join());
      }
    }
  } while (marked.size !== previous);
  for (const key of marked) { const [r,c] = key.split(","); grid[r][c] = color; }
  return grid;
}
```

</details>

<details><summary>2. Optimized solution</summary>

BFS/DFS from seed recolors on discovery; return early when old and new colors match. O(rc) time/space worst case.

**Time / auxiliary space.** O(rc) / O(rc)

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function optimized(grid, sr, sc, color) {
  const old = grid[sr][sc];
  if (old === color) return grid;
  const stack = [[sr,sc]];
  grid[sr][sc] = color;
  while (stack.length) {
    for (const [r,c] of adjacent(grid,...stack.pop())) {
      if (grid[r][c] === old) { grid[r][c] = color; stack.push([r,c]); }
    }
  }
  return grid;
}
```

</details>

<a id="day-63"></a>
## Day 63 — Course Schedule

**Topological sorting · P1** · [Practice](https://takeuforward.org/practice/dsa/course-schedule-i)

For courses labeled 0 through n−1 and pairs [course, prerequisite], determine if every course can be completed.

```text
0 requires 1 and 1 requires 0 → false
```

<details><summary>1. Brute force</summary>

Try all course orderings and validate prerequisites, factorial search.

**Time / auxiliary space.** O(V!·V·(E+1)) upper bound / O(V)

```js
function possibleOrdering(n, prerequisites) {
  const path = [], used = new Set();
  function search() {
    if (path.length === n) {
      return prerequisites.every(([course,pre]) => path.indexOf(pre) < path.indexOf(course))
        ? [...path] : null;
    }
    for (let course = 0; course < n; course++) {
      if (used.has(course)) continue;
      used.add(course); path.push(course);
      const result = search();
      if (result) return result;
      path.pop(); used.delete(course);
    }
    return null;
  }
  return search();
}

function bruteForce(n, prerequisites) {
  return possibleOrdering(n, prerequisites) !== null;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Kahn's algorithm decrements indegrees; feasible iff processed count equals V. O(V+E) time/space.

**Time / auxiliary space.** O(V+E) / O(V+E)

```js
function topo(n, prerequisites) {
  const next = Array.from({length:n}, () => []), degree = Array(n).fill(0);
  for (const [course,pre] of prerequisites) { next[pre].push(course); degree[course]++; }
  const queue = [];
  for (let i = 0; i < n; i++) if (!degree[i]) queue.push(i);
  for (let head = 0; head < queue.length; head++) {
    for (const course of next[queue[head]]) if (--degree[course] === 0) queue.push(course);
  }
  return queue;
}

function optimized(n, prerequisites) {
  return topo(n, prerequisites).length === n;
}
```

</details>

<a id="day-64"></a>
## Day 64 — Course Schedule II

**Topological sorting · P1** · [Practice](https://takeuforward.org/practice/dsa/course-schedule-ii)

Return any feasible course order for pairs [course, prerequisite], or an empty array if no such order exists.

```text
Prerequisite 0 before 1 → [0,1]
```

<details><summary>1. Brute force</summary>

Enumerate permutations until finding a valid topological order.

**Time / auxiliary space.** O(V!·V·(E+1)) upper bound / O(V)

```js
function possibleOrdering(n, prerequisites) {
  const path = [], used = new Set();
  function search() {
    if (path.length === n) {
      return prerequisites.every(([course,pre]) => path.indexOf(pre) < path.indexOf(course))
        ? [...path] : null;
    }
    for (let course = 0; course < n; course++) {
      if (used.has(course)) continue;
      used.add(course); path.push(course);
      const result = search();
      if (result) return result;
      path.pop(); used.delete(course);
    }
    return null;
  }
  return search();
}

function bruteForce(n, prerequisites) {
  return possibleOrdering(n, prerequisites) ?? [];
}
```

</details>

<details><summary>2. Optimized solution</summary>

Record nodes removed at indegree zero; return empty if a cycle remains, O(V+E) time/space.

**Time / auxiliary space.** O(V+E) / O(V+E)

```js
function topo(n, prerequisites) {
  const next = Array.from({length:n}, () => []), degree = Array(n).fill(0);
  for (const [course,pre] of prerequisites) { next[pre].push(course); degree[course]++; }
  const queue = [];
  for (let i = 0; i < n; i++) if (!degree[i]) queue.push(i);
  for (let head = 0; head < queue.length; head++) {
    for (const course of next[queue[head]]) if (--degree[course] === 0) queue.push(course);
  }
  return queue;
}

function optimized(n, prerequisites) {
  const ordered = topo(n, prerequisites);
  return ordered.length === n ? ordered : [];
}
```

</details>

<a id="day-65"></a>
## Day 65 — Jump Game

**Greedy · P1** · [Practice](https://takeuforward.org/practice/dsa/jump-game---i)

From index zero, each nonnegative entry bounds how far forward you can jump. Determine whether the last index is reachable.

```text
[3,2,1,0,4] → false
```

<details><summary>1. Brute force</summary>

Recursively try every reachable next position, exponential worst case.

**Time / auxiliary space.** Exponential worst case / O(n) stack

```js
function bruteForce(nums) {
  function reaches(i) {
    if (i >= nums.length - 1) return true;
    for (let step = 1; step <= nums[i]; step++) if (reaches(i+step)) return true;
    return false;
  }
  return reaches(0);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Maintain farthest reachable index while scanning; if index exceeds it, fail. O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums) {
  let farthest = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > farthest) return false;
    farthest = Math.max(farthest, i + nums[i]);
  }
  return true;
}
```

</details>

<a id="day-66"></a>
## Day 66 — Gas Station

**Greedy · P1** · [Related TUF practice](https://takeuforward.org/practice/dsa/jump-game---i)

Return a starting station allowing one complete clockwise trip from an empty tank, or −1. Each leg gains gas[i] and costs cost[i].

```text
gas [1,2,3], cost [3,1,2] → start 1
```

<details><summary>1. Brute force</summary>

Simulate from every station, O(n²).

**Time / auxiliary space.** O(n²) / O(1)

```js
function bruteForce(gas, cost) {
  for (let start = 0; start < gas.length; start++) {
    let tank = 0, step = 0;
    for (; step < gas.length; step++) {
      const i = (start + step) % gas.length;
      tank += gas[i] - cost[i];
      if (tank < 0) break;
    }
    if (step === gas.length) return start;
  }
  return -1;
}
```

</details>

<details><summary>2. Optimized solution</summary>

If total surplus is negative fail; when running surplus drops below zero reset start after that segment. O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(gas, cost) {
  let total = 0, tank = 0, start = 0;
  for (let i = 0; i < gas.length; i++) {
    const net = gas[i] - cost[i];
    total += net; tank += net;
    if (tank < 0) { start = i + 1; tank = 0; }
  }
  return total < 0 ? -1 : start;
}
```

</details>

<a id="day-67"></a>
## Day 67 — Climbing Stairs

**1D dynamic programming · P1** · [Practice](https://takeuforward.org/practice/dsa/climbing-stairs)

Count the ways to reach step n using moves of one or two steps. Use n small enough for exact JavaScript Number arithmetic.

```text
n=4 → 5
```

<details><summary>1. Brute force</summary>

Recursively branch into one or two steps, exponential.

**Time / auxiliary space.** O(2ⁿ) upper bound / O(n)

```js
function bruteForce(n) {
  function ways(steps) {
    if (steps <= 1) return 1;
    return ways(steps-1) + ways(steps-2);
  }
  return ways(n);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Keep last two counts, O(n)/O(1) under fixed-width arithmetic.

**Time / auxiliary space.** O(n) / O(1) under fixed-width arithmetic

```js
function optimized(n) {
  let previous = 1, current = 1;
  for (let step = 2; step <= n; step++) [previous,current] = [current,previous+current];
  return current;
}
```

</details>

<a id="day-68"></a>
## Day 68 — House Robber

**1D dynamic programming · P1** · [Practice](https://takeuforward.org/practice/dsa/house-robber)

Maximize the sum collected from a line of houses without choosing adjacent houses. Amounts are nonnegative.

```text
[2,7,9,3,1] → 12
```

<details><summary>1. Brute force</summary>

Try rob/skip branches, exponential.

**Time / auxiliary space.** O(2ⁿ) upper bound / O(n)

```js
function bruteForce(nums) {
  function best(i) {
    if (i >= nums.length) return 0;
    return Math.max(best(i+1), nums[i]+best(i+2));
  }
  return best(0);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Keep best totals for previous two prefixes, O(n)/O(1).

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums) {
  let twoBack = 0, oneBack = 0;
  for (const money of nums) [twoBack,oneBack] = [oneBack,Math.max(oneBack,twoBack+money)];
  return oneBack;
}
```

</details>

<a id="day-69"></a>
## Day 69 — Coin Change

**1D dynamic programming · P1** · [Practice](https://takeuforward.org/practice/dsa/minimum-coins)

Return the fewest positive-denomination coins needed to make the amount with unlimited copies, or −1 if impossible.

```text
[1,3,4], amount 6 → 2
```

<details><summary>1. Brute force</summary>

Try every sequence of positive coins until remaining amount reaches zero, exponential.

**Time / auxiliary space.** O(k^(d+1)) upper bound for k≥2 coin types and depth d, linear for one type / O(d)

```js
function bruteForce(coins, amount) {
  function min(left) {
    if (left === 0) return 0;
    let best = Infinity;
    for (const coin of coins) if (coin <= left) best = Math.min(best, 1 + min(left-coin));
    return best;
  }
  const answer = min(amount);
  return answer === Infinity ? -1 : answer;
}
```

</details>

<details><summary>2. Optimized solution</summary>

dp[a] stores minimum coins for amount a; initialize unreachable amounts to infinity. O(amount·coins)/O(amount).

**Time / auxiliary space.** O(amount·k) / O(amount)

```js
function optimized(coins, amount) {
  const dp = Array(amount+1).fill(Infinity);
  dp[0] = 0;
  for (let a = 1; a <= amount; a++) {
    for (const coin of coins) if (coin <= a) dp[a] = Math.min(dp[a], 1 + dp[a-coin]);
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```

</details>

<a id="day-70"></a>
## Day 70 — Unique Paths

**2D dynamic programming · P2** · [Practice](https://takeuforward.org/practice/dsa/grid-unique-paths)

Count paths from top left to bottom right in a positive rectangular obstacle-free grid using only right and down moves.

```text
3×7 → 28
```

<details><summary>1. Brute force</summary>

Enumerate all right/down paths, exponential.

**Time / auxiliary space.** O(2^(r+c)) upper bound / O(r+c)

```js
function bruteForce(rows, cols) {
  function paths(r,c) {
    if (r === 1 || c === 1) return 1;
    return paths(r-1,c) + paths(r,c-1);
  }
  return paths(rows,cols);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use row DP, O(rc)/O(min(r,c)); on an obstacle-free grid the binomial formula takes O(min(r,c)) arithmetic operations with exact intermediates.

**Time / auxiliary space.** O(rc) / O(min(r,c)) for row DP; see binomial alternative above

```js
function optimized(rows, cols) {
  const width = Math.min(rows,cols), height = Math.max(rows,cols);
  const dp = Array(width).fill(1);
  for (let r = 1; r < height; r++) {
    for (let c = 1; c < width; c++) dp[c] += dp[c-1];
  }
  return dp[width-1];
}
```

</details>

<a id="day-71"></a>
## Day 71 — Longest Common Subsequence

**2D dynamic programming · P2** · [Practice](https://takeuforward.org/practice/dsa/longest-common-subsequence)

Return the length of the longest sequence of characters occurring in order in both strings; gaps are allowed.

```text
"abcde","ace" → 3
```

<details><summary>1. Brute force</summary>

Try both skips when characters differ; exponential recursion.

**Time / auxiliary space.** O(2^(m+n)) upper bound / O(m+n)

```js
function bruteForce(a, b) {
  function length(i,j) {
    if (i === a.length || j === b.length) return 0;
    if (a[i] === b[j]) return 1 + length(i+1,j+1);
    return Math.max(length(i+1,j), length(i,j+1));
  }
  return length(0,0);
}
```

</details>

<details><summary>2. Optimized solution</summary>

Keep one DP row and previous diagonal, O(mn)/O(min(m,n)).

**Time / auxiliary space.** O(mn) / O(min(m,n))

```js
function optimized(a, b) {
  if (b.length > a.length) [a,b] = [b,a];
  const dp = Array(b.length+1).fill(0);
  for (const x of a) {
    let diagonal = 0;
    for (let j = 1; j <= b.length; j++) {
      const old = dp[j];
      dp[j] = x === b[j-1] ? diagonal+1 : Math.max(dp[j], dp[j-1]);
      diagonal = old;
    }
  }
  return dp[b.length];
}
```

</details>

<a id="day-72"></a>
## Day 72 — Implement Trie

**Trie · P2** · [Related TUF practice](https://takeuforward.org/practice/dsa/trie-implementation-and-operations)

Implement insertion, whole-word lookup and prefix lookup for nonempty lowercase words and prefixes.

```text
Insert "apple" → search "app" false → prefix "app" true
```

<details><summary>1. Brute force</summary>

Store words in a list and scan for exact or prefix matches.

**Time / auxiliary space.** O(1) amortized insert, O(words·L) lookup / stored words

```js
function bruteForce() {
  const words = [];
  return { insert: word => words.push(word), search: word => words.includes(word),
    startsWith: prefix => words.some(word => word.startsWith(prefix)) };
}
```

</details>

<details><summary>2. Optimized solution</summary>

Follow one child per character with an end-of-word marker; expected O(L) per operation, storage bounded by inserted characters.

**Time / auxiliary space.** Expected O(L) per operation / O(total inserted characters)

```js
function trieNode() { return { children: new Map(), end: false }; }

function trieInsert(root, word) {
  let node = root;
  for (const c of word) {
    if (!node.children.has(c)) node.children.set(c, trieNode());
    node = node.children.get(c);
  }
  node.end = true;
}

function optimized() {
  const root = trieNode();
  function lookup(word) {
    let node = root;
    for (const c of word) {
      node = node.children.get(c);
      if (!node) return null;
    }
    return node;
  }
  return { insert: word => trieInsert(root, word), search: word => lookup(word)?.end === true,
    startsWith: prefix => lookup(prefix) !== null };
}
```

</details>

<a id="day-73"></a>
## Day 73 — Design Add and Search Words

**Trie · P2** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/design-add-and-search-words-data-structure)

Support adding lowercase words and searching patterns in which a dot matches exactly one character.

```text
Add "bad" and "dad" → search ".ad" true
```

<details><summary>1. Brute force</summary>

Scan every equal-length word and compare positions with wildcard support.

**Time / auxiliary space.** O(1) amortized add, O(words·L) search / stored words and O(L) transient

```js
function bruteForce() {
  const words = [];
  return { addWord: word => words.push(word), search: pattern =>
    words.some(word => word.length === pattern.length && [...pattern].every((c,i) => c === "." || c === word[i])) };
}
```

</details>

<details><summary>2. Optimized solution</summary>

Use a trie; concrete letters follow one edge and dots branch. Worst-case search visits the matching trie frontier; insertion O(L) expected.

**Time / auxiliary space.** Expected O(L) add, search O(nodes visited × alphabet bound) / trie plus O(L) recursion

```js
function trieNode() { return { children: new Map(), end: false }; }

function trieInsert(root, word) {
  let node = root;
  for (const c of word) {
    if (!node.children.has(c)) node.children.set(c, trieNode());
    node = node.children.get(c);
  }
  node.end = true;
}

function optimized() {
  const root = trieNode();
  function match(node, pattern, i) {
    if (i === pattern.length) return node.end;
    const c = pattern[i];
    if (c !== ".") {
      const child = node.children.get(c);
      return Boolean(child && match(child,pattern,i+1));
    }
    for (const child of node.children.values()) if (match(child,pattern,i+1)) return true;
    return false;
  }
  return { addWord: word => trieInsert(root,word), search: pattern => match(root,pattern,0) };
}
```

</details>

<a id="day-74"></a>
## Day 74 — Redundant Connection

**Union find · P2** · [TUF editorial](https://takeuforward.org/blogs/data-structure-and-algorithm/redundant-connection)

An undirected tree with labels 1 through n receives one extra edge. Return the last input edge that can be removed to restore a tree.

```text
[[1,2],[1,3],[2,3]] → [2,3]
```

<details><summary>1. Brute force</summary>

Before each undirected edge run DFS to see if its endpoints already connect, O(E(V+E)) upper bound.

**Time / auxiliary space.** O(E(V+E)) / O(V+E)

```js
function bruteForce(edges) {
  const graph = new Map();
  function connected(a,b,seen) {
    if (a === b) return true;
    seen.add(a);
    return (graph.get(a) ?? []).some(n => !seen.has(n) && connected(n,b,seen));
  }
  for (const [a,b] of edges) {
    if (connected(a,b,new Set())) return [a,b];
    if (!graph.has(a)) graph.set(a,[]);
    if (!graph.has(b)) graph.set(b,[]);
    graph.get(a).push(b); graph.get(b).push(a);
  }
}
```

</details>

<details><summary>2. Optimized solution</summary>

Union-find with path compression and union by size identifies first already-connected edge, O(E·α(V))/O(V).

**Time / auxiliary space.** O(E·α(V)) / O(V)

```js
function unionFind(n) {
  const parent = Array.from({length:n}, (_,i) => i), size = Array(n).fill(1);
  function root(x) {
    while (x !== parent[x]) { parent[x] = parent[parent[x]]; x = parent[x]; }
    return x;
  }
  return (a,b) => {
    a = root(a); b = root(b);
    if (a === b) return false;
    if (size[a] < size[b]) [a,b] = [b,a];
    parent[b] = a; size[a] += size[b];
    return true;
  };
}

function optimized(edges) {
  const join = unionFind(edges.length+1);
  for (const [a,b] of edges) if (!join(a,b)) return [a,b];
}
```

</details>

<a id="day-75"></a>
## Day 75 — Number of Provinces

**Union find · P2** · [Practice](https://takeuforward.org/practice/dsa/number-of-provinces)

Count connected groups of cities from a symmetric square adjacency matrix with ones along its diagonal.

```text
Three cities, only cities 1 and 2 connected → 2
```

<details><summary>1. Brute force</summary>

Compute transitive closure of adjacency matrix, O(n³)/O(n²).

**Time / auxiliary space.** O(n³) / O(n²)

```js
function bruteForce(matrix) {
  const reach = matrix.map(row => [...row]);
  for (let k = 0; k < reach.length; k++) {
    for (let i = 0; i < reach.length; i++) {
      for (let j = 0; j < reach.length; j++) reach[i][j] ||= reach[i][k] && reach[k][j];
    }
  }
  const seen = new Set();
  let count = 0;
  for (let i = 0; i < reach.length; i++) {
    if (seen.has(i)) continue;
    count++;
    for (let j = 0; j < reach.length; j++) if (reach[i][j]) seen.add(j);
  }
  return count;
}
```

</details>

<details><summary>2. Optimized solution</summary>

DFS/BFS scanning matrix rows achieves O(n²)/O(n) auxiliary; also practice DSU unions for the upper triangle.

**Time / auxiliary space.** O(n²) / O(n)

```js
function optimized(matrix) {
  const seen = new Set();
  let count = 0;
  for (let i = 0; i < matrix.length; i++) {
    if (seen.has(i)) continue;
    count++;
    const stack = [i]; seen.add(i);
    while (stack.length) {
      const city = stack.pop();
      for (let j = 0; j < matrix.length; j++) {
        if (matrix[city][j] && !seen.has(j)) { seen.add(j); stack.push(j); }
      }
    }
  }
  return count;
}
```

</details>

<a id="day-76"></a>
## Day 76 — Single Number

**Bit manipulation · P2** · [Practice](https://takeuforward.org/practice/dsa/single-number---i)

Every signed 32-bit array value occurs exactly twice except one. Find the unpaired value.

```text
[4,1,2,1,2] → 4
```

<details><summary>1. Brute force</summary>

Count occurrences in a Map, expected O(n)/O(n).

**Time / auxiliary space.** Expected O(n) / O(n)

```js
function bruteForce(nums) {
  const counts = new Map();
  for (const n of nums) counts.set(n,(counts.get(n) ?? 0)+1);
  return [...counts].find(([,count]) => count === 1)[0];
}
```

</details>

<details><summary>2. Optimized solution</summary>

XOR all values; pairs cancel, O(n)/O(1) for signed 32-bit integer inputs in JS.

**Time / auxiliary space.** O(n) / O(1)

```js
function optimized(nums) {
  return nums.reduce((value,n) => value ^ n,0);
}
```

</details>

<a id="day-77"></a>
## Day 77 — Counting Bits

**Bit manipulation · P2** · [Related TUF practice](https://takeuforward.org/practice/dsa/count-the-number-of-set-bits)

Return the number of one bits for every integer from zero through n inclusive.

```text
n=5 → [0,1,1,2,1,2]
```

<details><summary>1. Brute force</summary>

Count set bits separately for every value, O(n log n).

**Time / auxiliary space.** O(n log(n+1)) / O(1) besides output

```js
function bruteForce(n) {
  return Array.from({length:n+1}, (_, value) => {
    let count = 0;
    while (value) { count += value % 2; value = Math.floor(value / 2); }
    return count;
  });
}
```

</details>

<details><summary>2. Optimized solution</summary>

Reuse bits[i >> 1] plus low bit; O(n) time and result space for feasible nonnegative 32-bit indices.

**Time / auxiliary space.** O(n) / O(1) besides output

```js
function optimized(n) {
  const bits = Array(n+1).fill(0);
  for (let i = 1; i <= n; i++) bits[i] = bits[i >> 1] + (i & 1);
  return bits;
}
```

</details>

<a id="day-78"></a>
## Day 78 — Network Delay Time

**Shortest path · P2** · [Practice](https://takeuforward.org/practice/dsa/network-delay-time)

For a directed graph on 1 through n with nonnegative travel times, return the time needed to reach all vertices from the source or −1.

```text
Edges 1→2 cost 3, source 1, n=2 → 3
```

<details><summary>1. Brute force</summary>

Repeatedly relax edges using Bellman–Ford, O(VE) time and O(V) distances.

**Time / auxiliary space.** O(VE+V) / O(V)

```js
function bruteForce(times, n, start) {
  const dist = Array(n+1).fill(Infinity); dist[start] = 0;
  for (let pass = 1; pass < n; pass++) {
    for (const [a,b,w] of times) dist[b] = Math.min(dist[b],dist[a]+w);
  }
  const delay = dist.slice(1).reduce((a,b) => Math.max(a,b),0);
  return Number.isFinite(delay) ? delay : -1;
}
```

</details>

<details><summary>2. Optimized solution</summary>

For nonnegative weights use Dijkstra with a min-heap; skip stale entries. O((V+E) log(E+1)) time, O(V+E) storage.

**Time / auxiliary space.** O((V+E) log(E+2)) / O(V+E)

```js
function minHeap() {
  const items = [];
  return {
    size: () => items.length,
    push(item) {
      let i = items.length;
      items.push(item);
      while (i > 0) {
        const parent = Math.floor((i-1)/2);
        if (items[parent][0] <= item[0]) break;
        items[i] = items[parent]; i = parent;
      }
      items[i] = item;
    },
    pop() {
      const first = items[0], tail = items.pop();
      if (!items.length) return first;
      let i = 0;
      while (2*i+1 < items.length) {
        let child = 2*i+1;
        if (child+1 < items.length && items[child+1][0] < items[child][0]) child++;
        if (items[child][0] >= tail[0]) break;
        items[i] = items[child]; i = child;
      }
      items[i] = tail;
      return first;
    }
  };
}

function optimized(times, n, start) {
  const graph = Array.from({length:n+1}, () => []);
  for (const [a,b,w] of times) graph[a].push([b,w]);
  const dist = Array(n+1).fill(Infinity);
  const heap = minHeap();
  dist[start] = 0; heap.push([0,start]);
  while (heap.size()) {
    const [cost,u] = heap.pop();
    if (cost !== dist[u]) continue;
    for (const [v,w] of graph[u]) {
      if (cost+w >= dist[v]) continue;
      dist[v] = cost+w; heap.push([dist[v],v]);
    }
  }
  const delay = dist.slice(1).reduce((a,b) => Math.max(a,b),0);
  return Number.isFinite(delay) ? delay : -1;
}
```

</details>

<a id="day-79"></a>
## Day 79 — Path With Minimum Effort

**Shortest path · P2** · [Practice](https://takeuforward.org/practice/dsa/path-with-minimum-effort)

Find a four-directional path across a nonempty rectangular height grid minimizing the largest absolute height change on any one step.

```text
[[1,2,2],[3,8,2],[5,3,5]] → 2
```

<details><summary>1. Brute force</summary>

Enumerate simple grid paths and minimize their maximum edge difference, exponential.

**Time / auxiliary space.** Exponential in rc / O(rc) depth and visited set

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function bruteForce(grid) {
  const lastR = grid.length-1, lastC = grid[0].length-1;
  const seen = new Set(), key = (r,c) => r * grid[0].length + c;
  let best = Infinity;
  function visit(r,c,effort) {
    if (effort >= best) return;
    if (r === lastR && c === lastC) { best = effort; return; }
    seen.add(key(r,c));
    for (const [a,b] of adjacent(grid,r,c)) {
      if (!seen.has(key(a,b))) visit(a,b,Math.max(effort,Math.abs(grid[r][c]-grid[a][b])));
    }
    seen.delete(key(r,c));
  }
  visit(0,0,0);
  return best;
}
```

</details>

<details><summary>2. Optimized solution</summary>

Minimax Dijkstra relaxes max(currentEffort, edgeDifference); O(rc log(rc)) time and O(rc) space.

**Time / auxiliary space.** O(rc log(rc+1)) / O(rc)

```js
function adjacent(grid, r, c) {
  return [[r-1,c],[r+1,c],[r,c-1],[r,c+1]].filter(([a,b]) =>
    a >= 0 && a < grid.length && b >= 0 && b < grid[a].length);
}

function minHeap() {
  const items = [];
  return {
    size: () => items.length,
    push(item) {
      let i = items.length;
      items.push(item);
      while (i > 0) {
        const parent = Math.floor((i-1)/2);
        if (items[parent][0] <= item[0]) break;
        items[i] = items[parent]; i = parent;
      }
      items[i] = item;
    },
    pop() {
      const first = items[0], tail = items.pop();
      if (!items.length) return first;
      let i = 0;
      while (2*i+1 < items.length) {
        let child = 2*i+1;
        if (child+1 < items.length && items[child+1][0] < items[child][0]) child++;
        if (items[child][0] >= tail[0]) break;
        items[i] = items[child]; i = child;
      }
      items[i] = tail;
      return first;
    }
  };
}

function optimized(grid) {
  const dist = grid.map(row => row.map(() => Infinity));
  const heap = minHeap();
  dist[0][0] = 0; heap.push([0,0,0]);
  while (heap.size()) {
    const [effort,r,c] = heap.pop();
    if (effort !== dist[r][c]) continue;
    if (r === grid.length-1 && c === grid[0].length-1) return effort;
    for (const [a,b] of adjacent(grid,r,c)) {
      const next = Math.max(effort,Math.abs(grid[r][c]-grid[a][b]));
      if (next < dist[a][b]) { dist[a][b] = next; heap.push([next,a,b]); }
    }
  }
}
```

</details>

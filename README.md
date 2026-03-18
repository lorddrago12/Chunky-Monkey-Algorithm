# 🐒 Chunky Monkey Algorithm

> *Split arrays into groups — no bananas required.*

---

## What is it?

**Chunky Monkey** is a lightweight JavaScript utility that slices an array into sub-arrays (chunks) of a given size. The last chunk may be smaller if the array doesn't divide evenly.

---

## Usage

```js
function chunkArrayInGroups(arr, size) {
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size));
  }
  return result;
}
```

---

## Examples

```js
chunkArrayInGroups([1, 2, 3, 4], 2);
// → [[1, 2], [3, 4]]

chunkArrayInGroups([1, 2, 3, 4, 5], 2);
// → [[1, 2], [3, 4], [5]]

chunkArrayInGroups([1, 2, 3, 4, 5, 6], 3);
// → [[1, 2, 3], [4, 5, 6]]

chunkArrayInGroups(["a", "b", "c", "d", "e"], 4);
// → [["a", "b", "c", "d"], ["e"]]

chunkArrayInGroups([1], 1);
// → [[1]]
```

---

## Parameters

| Parameter | Type    | Description                                 |
|-----------|---------|---------------------------------------------|
| `arr`     | `Array` | The array to be split into chunks           |
| `size`    | `Number`| The desired length of each chunk            |

**Returns:** `Array` — A new 2D array of chunked sub-arrays.

---

## How It Works

The algorithm iterates over the input array using a `for` loop, stepping `size` elements at a time. On each iteration, `Array.slice(i, i + size)` extracts the current chunk and pushes it into the result array.

```
Input:  [1, 2, 3, 4, 5]   size = 2

Step 1: i=0 → slice(0, 2) → [1, 2]
Step 2: i=2 → slice(2, 4) → [3, 4]
Step 3: i=4 → slice(4, 6) → [5]

Output: [[1, 2], [3, 4], [5]]
```

---

## Edge Cases

- **Empty array** — Returns `[]`
- **Size ≥ array length** — Returns the whole array as a single chunk: `[[...arr]]`
- **Size of 1** — Each element becomes its own chunk
- **Non-integer size** — `Math.floor` is applied internally by `slice`, but passing integers is recommended

---

## Time & Space Complexity

| Complexity | Value  |
|------------|--------|
| Time       | O(n)   |
| Space      | O(n)   |

Where `n` is the number of elements in the input array.

---

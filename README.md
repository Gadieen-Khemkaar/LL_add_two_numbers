# Add Two Numbers in a Linked List

## ✅ Problem Statement

Given two non-empty linked lists representing two non-negative integers.
The digits are stored in **reverse order**, and each of their nodes contains a single digit.
Add the two numbers and return the sum as a linked list.

### Example:

```
Input:
l1 = [2 -> 4 -> 3]  (represents number 342)
l2 = [5 -> 6 -> 4]  (represents number 465)

Output:
[7 -> 0 -> 8]      (represents number 807)
```

---

## ✅ Code Explanation

* We use a **dummy head node** to simplify list building.
* We iterate over both lists until both are fully traversed.
* In each iteration:

  * Add corresponding digits from `l1`, `l2`, and any carry from previous addition.
  * Compute new digit with `(sum % 10)`.
  * Update carry with `(sum / 10)`.
* After the loop, if there is any remaining carry, we create a new node for it.

---

## ✅ Time & Space Complexity

* **Time Complexity:** O(max(n, m))
  Where `n` and `m` are the lengths of the two linked lists.

* **Space Complexity:** O(max(n, m))
  For the new linked list storing the result.

---

## ✅ Example Usage

```cpp
ListNode* l1 = new ListNode(2, new ListNode(4, new ListNode(3)));
ListNode* l2 = new ListNode(5, new ListNode(6, new ListNode(4)));

Solution solution;
ListNode* result = solution.addTwoNumbers(l1, l2);

// Result will represent [7 -> 0 -> 8]
```

---

## ✅ Notes

* Assumes input lists do not have leading zeros except for the number zero itself.
* Handles lists of different lengths.
* Properly handles carry at the end.


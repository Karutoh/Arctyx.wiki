# Arrays

An array is a counted sequence of elements. Stack arrays have a fixed count. Heap arrays created with `New` carry a length cookie.

## Stack arrays

```text
Char_8 buf[4]
buf[0] = 65
UInt_64 hits[3] = {592, 700, 1}
UInt_8 unsized[] = {7, 8, 9}
Char_8 name[] = "ok"
```

The index may be an expression. Indexing is unchecked. A sized array zero-fills missing elements. Extra initializers report `Too many initializers for array name.` An unsized array without a brace initializer reports `Unsized array name needs a brace initializer.`

`nums.Length` is the element count. `Sizeof(nums)` of `UInt_64 nums[3]` is `24`.

## Walk an array

```text
UInt_64 nums[3] = {1, 2, 3}
UInt_64 sum = 0
For (UInt_64 n : nums)
	sum = sum + n
```

The range form also walks a heap array created with `New`. A primitive element is copied into the loop name.

## Class arrays

```text
Inner items[2]
If (items[0].value != 4)
	Return 23
items[1].value = 11

For (Inner it : items)
	itemSum = itemSum + it.value
```

A stack class array default-constructs each element. `items[i].value` reads or writes an element field. In range-for, a class element binds that array element, so `it.value` reads it.

## Heap arrays

```text
UInt_8 *heap = New UInt_8[4]
UInt_8 *filled = New UInt_8[] = {1, 2, 3}
UInt_64 *heapNums = New UInt_64[3]
heapNums.Length
DelArr heapNums
```

Heap arrays store an 8-byte count cookie in front of the first element. The returned pointer names the first element. `name.Length` reads that cookie.

Brace initializers are a declaration form: `Type *name = New Type[] = { ... }`. They require a primitive element type. A class heap array default-constructs each element.

```text
Item *items = New Item[3]
items[0].value = 7
items[1].Get()
holder.items[0].value = 4
DelArr items
```

`DelArr` of a class array destroys elements last to first. [Memory and heap](Memory-and-Heap) covers allocation rounding and the cookie.

## Member chains

```text
o.inner.value
items[i].inner.field
Make().value
```

Those forms read or write a nested field. `Make().value` can read a field of a returned object.

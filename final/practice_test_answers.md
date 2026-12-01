# Answer Key

## Section 1 Answers


| # | Answer | Explanation |
| - | ------ | ----------- |
| 1 | C | `sizeof` on an array gives total bytes. 5 elements * 4 bytes = 20 bytes |
| 2 | B | Array parameters decay to pointers so `sizeof` gives pointer size |
| 3 | B | Postfix `++` binds tighter than `*`: it gets the old `*p`, then advances the pointer. |
| 4 | B | Parentheses forces dereference first, so the value pointed to by `p` gets incremented. |
| 5 | B | 5 characters + null terminator `\0`. |
| 6 | A | `strlen` counts the characters up to but not including the null terminator. |
| 7 | C | String literals may **sometimes** be defined in the programs read-only memory (ROM) and so modification is undefined behaviour. |
| 8 | C | `malloc` returns NULL on failure, so always check the result. |
| 9 | C | Double free is undefined behavior and can corrupt the heap. Setting `p = NULL` after freeing makes a second `free(p)` harmless. |
| 10 | B | `calloc(n, size)` zero-initializes the memory. `malloc` leaves it indeterminate. |
| 11 | B | On failure the original block stays allocated. Assign the result to a temporary pointer first, or `p = realloc(p, n)` leaks on failure. |
| 12 | B | A dangling pointer holds an address, but the object there no longer exists. |
| 13 | C | Valid indices are 0 through 9. `p[10]` is one past the end. |
| 14 | B | `strcpy` copies until the null terminator regardless of destination size, so it can overflow the buffer. |
| 15 | B | If `strlen(src) >= n`, `strncpy` copies n characters and does not append a null terminator. |
| 16 | C | Both operands are ints, so this is integer division and the fraction is truncated. |
| 17 | B | 7 is `111` in binary. Shifting right by one gives `011`, which is 3. |
| 18 | C | `101 XOR 011 = 110`, which is 6. (For reference, `5 & 3 = 1` and `5 \| 3 = 7`.) |
| 19 | B | A power of two has exactly one bit set. Subtracting 1 flips that bit and all lower bits, so the AND is zero. |
| 20 | B | Macros are textual substitution: `2+3*2+3 = 11`. The fix is `#define SQUARE(x) ((x)*(x))`. |
| 21 | B | A static local is initialized once and keeps its value across calls, though it's only visible inside the function. |
| 22 | A | At file scope, `static` restricts the name to the current translation unit (internal linkage). |
| 23 | B | `extern` declares a variable without defining it, so the linker resolves it to a definition elsewhere. |
| 24 | B | The compiler pads 3 bytes after `c` so `i` is 4-byte aligned, giving 8 bytes. |
| 25 | B | C passes by value, so the struct is copied. Pass a pointer to modify the original. |
| 26 | B | The arrow operator is shorthand for dereference then member access. `*ptr.field` would parse as `*(ptr.field)`. |
| 27 | B | Without parentheses around `*f`, the `*` belongs to the return type, so `f` returns an `int*`. |
| 28 | B | The parentheses around `*fp` bind the pointer to the name. |
| 29 | C | `fopen` returns a NULL `FILE` pointer on failure. Always check it. |
| 30 | B | `fgets` reads at most n-1 characters and always null-terminates. It stops early at a newline, which is kept. |
| 31 | A | Output is buffered. `fclose` flushes it to disk and releases the handle. |
| 32 | B | `fread` returns the number of complete items read, which may be fewer than requested at EOF or on error. |
| 33 | B | `scanf` needs the address to store into. Passing `x` passes its garbage value as an address. |
| 34 | C | `%zu` is the length modifier designed for `size_t`. |
| 35 | B | `%d` prints the integer value of the char, and `'A'` is 65 in ASCII. |
| 36 | A | `a[i]` is defined as `*(a + i)`. |
| 37 | B | Pointer arithmetic scales by the pointed-to type's size: 1000 + 3 x 4 = 1012. |
| 38 | B | Subtracting pointers into the same array gives the distance in elements (`ptrdiff_t`), not bytes. |
| 39 | B | Read right to left: p is a const pointer to int. `const int *p` is the opposite: a pointer to const int. |
| 40 | B | Only static and global variables are zero-initialized by default. Locals hold whatever was in that memory. |
| 41 | B | Locals live in the function's stack frame and disappear when it returns. |
| 42 | B | `buf` is destroyed on return, so the caller gets a dangling pointer. Use `malloc`, a static buffer, or a caller-supplied buffer. |
| 43 | B | Link the new node to the old head first, then update head. The other order makes `new->next` point to itself and loses the list. |
| 44 | B | `free` only releases memory. Bypass the node first, or the list will point to freed memory. |
| 45 | A | The C standard defines `sizeof(char)` as 1. It's the unit `sizeof` is measured in. |
| 46 | B | Without `break`, execution continues into the next case until a `break` or the end of the switch. |
| 47 | C | `i` is modified twice without a sequence point between the modifications: undefined behavior. |
| 48 | B | Signed overflow is undefined behavior. Unsigned overflow is well-defined and wraps modulo 2^n. |
| 49 | B | `=` is assignment, and the expression evaluates to 5 (nonzero, so true). A classic bug where `==` was intended. |
| 50 | B | `argv[0]` is conventionally the name used to invoke the program. Real arguments start at `argv[1]`, and `argv[argc]` is NULL. |

## Section 2 Answers

| # | Answer | Explanation |
|---|--------|-------------|
| 1.1 | C | `p++` moves p to `a[1]`, and `*p += 5` makes `a[1]` 25. `q` starts at `a[4]` and `q--` moves it to `a[3]` (40). `x = 40 - 25 = 15`, and `q - p` is the element distance, 3 - 1 = 2. Prints `25 15 2`. |
| 1.2 | B | After `q--`, q points at `a[3]`, which is 40. |
| 1.3 | B | Runtime error. `a + 5` is legal (one past the end), but dereferencing it is undefined behavior. It compiles fine and may or may not crash. |
| 2.1 | D | `t = s + 3` points at `'p'`, so `t[0] = 'P'` makes `s` `"comPuter"`. Then `s[5] = '\0'` ends the string at index 5, so `s` is `"comPu"` and `strlen(s)` is 5. `t` is `"Pu"`. `sizeof(s)` is the array size, 9, unaffected by the string content. Prints `comPu\|Pu\|5\|9`. |
| 2.2 | A | `t[0]` is `'P'`, `t[1]` is `'u'`, and `t[2]` is `s[5]`, the new null terminator, so `strlen(t)` is 2. |
| 2.3 | A | Compiler error. An array name isn't a modifiable lvalue, so you can't assign to it. (`char *s` would allow this.) |
| 3.1 | A | `swap_a` swaps copies, so the first line is `3 8`. `swap_b` really swaps, giving `8 3`. Then `*p = y + 1` sets `x = 3 + 1 = 4`, and `p = &y; *p *= 2` makes `y = 6`: `4 6`. |
| 3.2 | D | `y` is 3 after the swap, then doubled through `p`, giving 6. |
| 3.3 | C | Logic error. It compiles and runs, but the function works on copies, so nothing is swapped. |
| 4.1 | B | The pushes build the list 16 → 9 → 4 → 1, so the head holds 16, and the sum is 16 + 9 + 4 + 1 = 30. Prints `16 30`. |
| 4.2 | C | Logic error. `free(head)` releases only the first node, so the other three are leaked. It compiles and doesn't crash, but it doesn't do what was intended. A correct version walks the list and frees each node. |
| 4.3 | B | Runtime error. Use after free is undefined behavior. It may appear to work, which is part of what makes it dangerous. |
| 5.1 | D | `move_val` modifies a copy, so `a.x` stays 1. `move_ptr` changes `a.y` to 12. `b` is a copy of the original `a`, so only `b.x` changes (to 99) and `b.y` stays 2. Prints `1 12 99 2`. |
| 5.2 | B | Two 4-byte ints with no padding needed: 8 bytes. |
| 5.3 | A | Compiler error. Passing a `struct Point` where a `struct Point *` is expected is an incompatible type. |
| 6.1 | B | `a / b` is integer division (3) converted to 3.0. The cast version gives 3.5. `int c = d2` truncates to 3. `'a' + 2` is `'c'`. For `e`: `a++ * 2` is 7 * 2 = 14 (a becomes 8), and `--b` is 1, so `e = 15`. |
| 6.2 | A | `a++` incremented `a` to 8 and `--b` decremented `b` to 1. |
| 6.3 | D | No error. Implicit conversion from `double` to `int` is allowed in C and truncates. Some compilers warn only with extra flags. |
| 7.1 | A | `1011 & 0110 = 0010` (2). `1011 \| 0110 = 1111` (15). `1011 ^ 0110 = 1101` (13). `1011 << 2 = 101100` (44). `~x & 0xF` flips the low four bits to `0100` (4). |
| 7.2 | B | `==` has higher precedence than `&`, so the condition is `y & (1 == 0)`, which is `6 & 0`, which is 0 (false), so the `else` branch prints `odd`. |
| 7.3 | C | Logic error. It compiles and runs, but even numbers get reported as odd. The fix is `(y & 1) == 0`. |
| 8.1 | D | The static `c` persists, so the three calls return 1, 2, 3. The macro isn't parenthesized: `DOUBLE(a + 1) * 2` expands to `a + 1 + a + 1 * 2`, which is `1 + 1 + 1 + 2 = 5`. |
| 8.2 | C | `((a + 1) + (a + 1)) * 2 = (2 + 2) * 2 = 8`. |
| 8.3 | D | No error. The two `c` variables are in different scopes, so there's no conflict. |
| 9.1 | B | The first call reads 10 and 20 and returns 2. The second reads 30 and returns 1. The third hits `abc`, fails to match `%d`, returns 0, and leaves `d` unchanged at 7. So `count = 3` and `a + b + c = 60`. Prints `60 3 7`. |
| 9.2 | B | `fscanf` returns the number of items successfully assigned. A matching failure gives 0. `EOF` (-1) would only be returned if input ended before the first conversion. |
| 9.3 | B | Runtime error. The code compiles (usually with a format warning), but `fscanf` would treat `c`'s garbage value as an address and write to it, which is undefined behavior. |
| 10.1 | C | `add(6, 2) = 8`, then `sub(8, 3) = 5`, then `mul(5, 4) = 20`. |
| 10.2 | A | Compiler error. `ops` is an array of function pointers, not callable itself. It has to be indexed first. |
| 10.3 | B | Runtime error. Valid indices are 0 to 2. `ops[3]` reads past the end of the array and then calls whatever garbage is there. |

## Section 3 Answers

### Question 1

```c
void reverse(int *arr, size_t n) {
    if (n < 2) return;
    int *lo = arr;
    int *hi = arr + n - 1;
    while (lo < hi) {
        int tmp = *lo;
        *lo = *hi;
        *hi = tmp;
        lo++;
        hi--;
    }
}
```

### Question 2

```c
int *filter_evens(const int *arr, size_t n, size_t *out_count) {
    size_t count = 0;
    for (size_t i = 0; i < n; i++) {
        if (arr[i] % 2 == 0) count++;
    }
    *out_count = count;
    if (count == 0) return NULL;
 
    int *result = malloc(count * sizeof *result);
    if (result == NULL) {
        *out_count = 0;
        return NULL;
    }
    size_t j = 0;
    for (size_t i = 0; i < n; i++) {
        if (arr[i] % 2 == 0) result[j++] = arr[i];
    }
    return result;
}
```

### Question 3
 
```c
Node *push_back(Node *head, int v) {
    Node *n = malloc(sizeof *n);
    if (n == NULL) return head;
    n->val = v;
    n->next = NULL;
 
    if (head == NULL) return n;
 
    Node *cur = head;
    while (cur->next != NULL) cur = cur->next;
    cur->next = n;
    return head;
}
 
Node *reverse_list(Node *head) {
    Node *prev = NULL;
    while (head != NULL) {
        Node *next = head->next;
        head->next = prev;
        prev = head;
        head = next;
    }
    return prev;
}
```

### Question 4

```c
void free_list(Node *head) {
    while (head != NULL) {
        Node *next = head->next;
        free(head);
        head = next;
    }
}
```

### Question 5

```c
int stack_push(Stack *s, int v) {
    if (s->top == STACK_CAP - 1) return 0;
    s->data[++s->top] = v;
    return 1;
}
 
int stack_pop(Stack *s, int *out) {
    if (s->top < 0) return 0;
    *out = s->data[s->top--];
    return 1;
}
```

### Question 6

```c
int enqueue(Queue *q, int v) {
    if (q->size == QCAP) return 0;
    q->data[(q->head + q->size) % QCAP] = v;
    q->size++;
    return 1;
}
 
int dequeue(Queue *q, int *out) {
    if (q->size == 0) return 0;
    *out = q->data[q->head];
    q->head = (q->head + 1) % QCAP;
    q->size--;
    return 1;
}
```

### Question 7


```c
const char *day_name(Day d) {
    static const char *names[DAY_COUNT] = {
        "Monday", "Tuesday", "Wednesday", "Thursday",
        "Friday", "Saturday", "Sunday"
    };
    if ((int)d < 0 || (int)d >= DAY_COUNT) return "Invalid";
    return names[d];
}
```

### Question 8

```c
double value_total(const Value *vals, size_t n) {
    double total = 0.0;
    for (size_t i = 0; i < n; i++) {
        switch (vals[i].type) {
            case VAL_INT:
                total += vals[i].as.i;
                break;
            case VAL_DOUBLE:
                total += vals[i].as.d;
                break;
            case VAL_STRING:
                if (vals[i].as.s != NULL) total += strlen(vals[i].as.s);
                break;
        }
    }
    return total;
}
```


# C Practice Exam

## Section 1 - Short Question MC

1. Assuming 4-byte `ints`, what does `sizeof(a)` give for `int a[5]`?

A. 4
B. 5
C. 20
D. 8

2. Inside `void f(int arr[])`, what does `sizeof(arr)` return?

A. The size of the whole array passed in
B. The size of a pointer
C. The number of elements
D. 0

3. What does `*p++` do?

A. Increments the value p points to, then returns it
B. Returns the value p points to, then advances p to the next element
C. Advances p, then dereferences the new location
D. Compile error

4. What does `(*p)++` do?

A. Increments the pointer p
B. Increments the value p points to
C. Dereferences p twice
D. Undefined behavior always

5. What is `sizeof(arr)` for `char arr[] = "hello"`?

A. 5
B. 6
C. 4
D. 8

6. What does `strlen("hello")` return?

A. 5
B. 6
C. 4
D. It depends on the platform

7. What happens with `char *s = "hi"` in `s[0] = 'H'`?

A. `s` becomes "Hi"
B. Compile error
C. Undefined behavior
D. A new copy is made automatically

8. What does `malloc` return if it cannot allocate memory?

A. 0 bytes of memory
B. A pointer to the stack
C. NULL
D. It terminates the program

9. What is the result of calling `free(p)` twice on the same pointer without reassigning it?

A. Nothing, the second call is ignored
B. Compile error
C. Undefined behavior (double free)
D. The memory is zeroed

10. How does `calloc` differ from `malloc`?

A. `calloc` allocates on the stack
B. `calloc` zero-initializes the allocated memory
C. `calloc` cannot fail
D. `calloc` doesn't need free

11. If `realloc` fails, what happens to the original block?

A. It is freed automatically
B. It is left valid and unchanged, and `realloc` returns NULL
C. It is zeroed
D. It is truncated to size 0

12. Which best describes a dangling pointer?

A. A pointer set to NULL
B. A pointer to memory that has been freed or gone out of scope
C. A pointer to a function
D. A pointer with no type

13. Given `int *p = malloc(10 * sizeof(int))`, which access is out of bounds?

A. `p[0]`
B. `p[9]`
C. `p[10]`
D. `*(p + 5)`

14. Why is `strcpy` considered dangerous?

A. It is slow
B. It doesn't check whether the destination is large enough
C. It only works on literals
D. It converts to uppercase

15. What is a common pitfall of `strncpy(dest, src, n)`?

A. It always adds two null terminators
B. It may not null-terminate `dest` if `src` has n or more characters
C. It modifies `src`
D. It returns the length copied

16. What does `printf("%d", 7 / 2)` print?

A. 3.5
B. 4
C. 3
D. 3.0

17. What is the value of `7 >> 1`?

A. 14
B. 3
C. 4
D. 6

18. What is `5 ^ 3`?

A. 1
B. 7
C. 6
D. 15

19. For a positive integer `x`, what does `(x & (x - 1)) == 0` test? (Hint: try a few different numbers before answering)

A. `x` is even
B. `x` is a power of two
C. `x` is prime
D. `x` is odd

20. Given `#define SQUARE(x) x*x`, what is `SQUARE(2+3)`?

A. 25
B. 11
C. 10
D. Compile error

21. What does a `static` local variable do?

A. Is visible to all files
B. Retains its value between function calls
C. Is stored on the heap and must be freed
D. Cannot be modified

22. What does `static` do when applied to a global variable or function?

A. Gives it internal linkage (visible only in that file)
B. Makes it constant
C. Moves it to the heap
D. Makes it thread-safe

23. What is the purpose of `extern int count`?

A. Defines count and allocates storage
B. Declares that count is defined in another file
C. Makes count constant
D. Creates a local copy of count

24. On a typical platform with 4-byte `ints`, what is `sizeof(struct { char c; int i; })` most likely to be?

A. 5
B. 8
C. 4
D. 6

25. If you pass a `struct` to a function by value and modify a field inside the function, what happens to the caller's `struct`?

A. It is modified too
B. It is unchanged, since the function works on a copy
C. Undefined behavior
D. Compile error

26. Which expression is equivalent to `ptr->field`?

A. `*ptr.field`
B. `(*ptr).field`
C. `&ptr.field`
D. `ptr.*field`

27. What does `int *f(char a, char *b)` declare?

A. A pointer to a function
B. A function returning a pointer to int
C. A pointer to an int named f
D. An array of function pointers

28. Which declares a pointer to a function taking two `ints` and returning an `int`?

A. `int *fp(int, int)`
B. `int (*fp)(int, int)`
C. `int fp*(int, int)`
D. `(int *)fp(int, int)`

29. What does `fopen` return if the file cannot be opened?

A. -1
B. 0 as an int, cast to EOF
C. NULL
D. An empty FILE struct

30. What does `fgets(buf, 10, fp)` read at most?

A. 10 characters, no terminator
B. 9 characters plus a null terminator
C. 11 characters
D. A whole line, regardless of size

31. Why should you call `fclose` on a file you wrote to?

A. To flush buffered data and release the file resource
B. To delete the file
C. To reset the file position to the start
D. It's only needed for read mode

32. What does `fread(buf, sizeof(int), 10, fp)` return?

A. The number of bytes read
B. The number of items successfully read
C. Always 10
D. The file position

33. What is wrong with `int x; scanf("%d", x);`?

A. Nothing
B. It should pass &x, the address of x
C. %d should be %i
D. `x` must be a pointer type

34. Which is the correct `printf` format specifier for a `size_t` value?

A. %d
B. %f
C. `%zu`
D. %s

35. What does `char c = 'A'; printf("%d", c);` print on an ASCII system?

A. A
B. 65
C. 97
D. Undefined

36. Which is equivalent to `a[i]`?

A. `*(a + i)`
B. `*a + i`
C. `&a + i`
D. `a + *i`

37. If `int *p` holds address 1000 and `ints` are 4 bytes, what address is `p + 3`?

A. 1003
B. 1012
C. 1004
D. 1030

38. If `p` and `q` point into the same `int` array and `q - p` is evaluated, what does it yield?

A. The difference in bytes
B. The number of elements between them
C. Always a positive number
D. Undefined behavior

39. What does `int *const p = &x` mean?

A. *p cannot be modified, but p can be reassigned
B. p cannot be reassigned, but *p can be modified
C. Neither can change
D. Both can change

40. What is the value of an uninitialized local `int x`?

A. 0
B. Garbage data
C. -1
D. NULL

41. Where are local (automatic) variables typically stored?

A. Heap
B. Stack
C. Data segment
D. Registers only

42. What is wrong with a function that does `char buf[20]; ... return buf;`?

A. Nothing, it works fine
B. It returns a pointer to a local array that no longer exists after the function returns
C. Arrays can't be returned by name
D. It leaks memory

43. To insert a new node at the head of a singly linked list, what is the correct order?

A. `head = new; new->next = head;`
B. `new->next = head; head = new;`
C. `head->next = new; head = new;`
D. `new->next = NULL; head = new;`

44. When deleting a node from a linked list, what must you do before calling free(node)?

A. Set node to NULL
B. Relink the previous node's next pointer around it
C. Call `malloc`
D. Nothing, free handles links

45. What is `sizeof(char)` guaranteed to be?

A. 1
B. 2
C. 8
D. Platform dependent

46. What happens in a switch if a case has no break?

A. Compile error
B. Execution falls through into the next case
C. The program exits
D. The switch restarts

47. What is the result of `int i = 1; int r = i++ + ++i;`?

A. 3
B. 4
C. Undefined behavior
D. 2

48. What happens on signed integer overflow, like `INT_MAX + 1`?

A. It wraps around to `INT_MIN`, guaranteed
B. Undefined behavior
C. It saturates at `INT_MAX`
D. The program always crashes

49. What does `if (x = 5)` do?

A. Compares x to 5
B. Assigns 5 to x, and the condition is always true
C. Compile error
D. Assigns 5 only if x was 0

50. In `int main(int argc, char *argv[])`, what is `argv[0]` typically?

A. The first user argument
B. The program's name (or path)
C. NULL
D. The number of arguments

## Section 2 - Code Tracing

This section has 10 questions each question will provide you a block of code and 3 questions about the code: what does it print, what something is after the code is run, and how to classify a given error.

**Assumptions:** 4-byte int, all text is ASCII, a typical desktop compiler (GCC/Clang). Unless a question says otherwise, assume the code in the listing is exactly as shown and every #include it needs is present.

**Error categories used in the classification questions:**

| Category | What it means | Typical examples |
|----------|---------------|------------------|
| **Compile error** | The compiler rejects the program. | Missing `;`, undeclared identifier, conflicting types, wrong argument count, invalid operands, assigning to a `const` or array |
| **Run-time error** | It compiles, but the program crashes or aborts while running. | Segmentation fault, stack overflow from runaway recursion, divide by zero |
| **Logic error** | It compiles and runs, but the behavior does not match the intent. | Wrong formula, off-by-one, missing `break`, infinite loop that does not crash |
| **No error** | It compiles and behaves as intended. | Legal but unusual code (shadowing, empty `for` clauses) |


### Question 1: Pointers and Arrays

```c
#include <stdio.h>

int main(void) {
    int a[] = {10, 20, 30, 40, 50};
    int *p = a;
    int *q = a + 4;

    p++;
    *p += 5;
    q--;
    int x = *q - *p;
    int d = (int)(q - p);

    printf("%d %d %d\n", a[1], x, d);
    return 0;
}
```

**1.1** What does the program print?

A. 20 20 3
B. 25 15 3
C. 25 15 2
D. 25 35 2

**1.2** After the code runs what is `*q`

A. 30
B. 40
C. 50
D. 25

**1.3** The following two lines are added just before `return 0;`. How should they be classified?

```c
int *r = a + 5;
printf("%d\n", *r);
```

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 2: Strings

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char s[] = "computer";
    char *t = s + 3;

    t[0] = 'P';
    s[5] = '\0';

    printf("%s|%s|%zu|%zu\n", s, t, strlen(s), sizeof(s));
    return 0;
}
```

**2.1** What does the program print?

A. comPuter|Pu|8|9
B. comPu|Pu|5|6
C. computer|Pu|8|9
D. comPu|Pu|5|9

**2.2** After the code runs, what is `strlen(t)`?

A. 2
B. 3
C. 5
D. 0

**2.3** The following line is added just before `return 0;`. How should it be classified?

```c
s = "laptop"
```

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 3: Pass by Value vs. Pass by Reference

```c
#include <stdio.h>

void swap_a(int a, int b) {
    int t = a;
    a = b;
    b = t;
}

void swap_b(int *a, int *b) {
    int t = *a;
    *a = *b;
    *b = t;
}

int main(void) {
    int x = 3, y = 8;

    swap_a(x, y);
    printf("%d %d\n", x, y);

    swap_b(&x, &y);
    printf("%d %d\n", x, y);

    int *p = &x;
    *p = y + 1;
    p = &y;
    *p *= 2;
    printf("%d %d\n", x, y);

    return 0;
}
```

**3.1** What does the program print?

A. `3 8` / `8 3` / `4 6`
B. `3 8` / `3 8` / `4 6`
C. `8 3` / `3 8` / `4 6`
D. `3 8` / `8 3` / `4 3`

**3.2** What is the final value of y?

A. 8
B. 3
C. 4
D. 6

**3.3** A programmer wants to swap `x` and `y` and writes only `swap_a(x, y);` (with the functions as defined above). How should that call be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 4: Linked List and Heap

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int val;
    struct Node *next;
};

struct Node *push(struct Node *head, int v) {
    struct Node *n = malloc(sizeof(struct Node));
    n->val = v;
    n->next = head;
    return n;
}

int main(void) {
    struct Node *head = NULL;
    for (int i = 1; i <= 4; i++)
        head = push(head, i * i);

    int sum = 0;
    for (struct Node *c = head; c != NULL; c = c->next)
        sum += c->val;

    printf("%d %d\n", head->val, sum);   // line A
    free(head);                          // line B
    printf("%d\n", head->val);           // line C
    return 0;
}
```

**4.1** What does the `printf` at line A print?

A. 1 30
B. 16 30
C. 16 16
D. 4 30

**4.2** The programmer's intent is to release all of the list's memory. How should line B be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

**4.3** How should line C be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 5: Structs

```c
#include <stdio.h>

struct Point {
    int x;
    int y;
};

void move_val(struct Point p) { p.x += 10; }
void move_ptr(struct Point *p) { p->y += 10; }

int main(void) {
    struct Point a = {1, 2};
    struct Point b = a;

    move_val(a);
    move_ptr(&a);
    b.x = 99;

    printf("%d %d %d %d\n", a.x, a.y, b.x, b.y);
    return 0;
}
```

**5.1** What does the program print?

A. 11 12 99 2
B. 1 2 99 2
C. 1 12 1 2
D. 1 12 99 2

**5.2** What is `sizeof(struct Point)`?

A. 4
B. 8
C. 2
D. 16

**5.3** The line `move_ptr(a);` replaces `move_ptr(&a);`. How should it be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 6: Types, Conversions, and Increment Operators

```c
#include <stdio.h>

int main(void) {
    int a = 7, b = 2;
    double d1 = a / b;
    double d2 = (double)a / b;
    int c = d2;
    char ch = 'a' + 2;
    int e = a++ * 2 + --b;

    printf("%.1f %.1f %d %c %d\n", d1, d2, c, ch, e);
    return 0;
}
```

**6.1** What does the program print?

A. 3.5 3.5 3 c 15
B. 3.0 3.5 3 c 15
C. 3.0 3.5 4 c 15
D. 3.0 3.5 3 c 16

**6.2** After the code runs, what are the values of a and b?

A. a = 8, b = 1
B. a = 7, b = 1
C. a = 8, b = 2
D. a = 7, b = 2

**6.3** How should the line `int c = d2;` be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 7: Bitwise Operators and Precedence

```c
#include <stdio.h>

int main(void) {
    unsigned int x = 0xB;   // binary 1011
    unsigned int y = 6;     // binary 0110

    unsigned int a = x & y;
    unsigned int b = x | y;
    unsigned int c = x ^ y;
    unsigned int d = x << 2;
    unsigned int e = ~x & 0xF;

    printf("%u %u %u %u %u\n", a, b, c, d, e);

    if (y & 1 == 0)
        puts("even");
    else
        puts("odd");

    return 0;
}
```

**7.1** What does the first `printf` print?

A. 2 15 13 44 4
B. 6 15 13 44 4
C. 2 15 9 44 4
D. 2 15 13 22 11

**7.2** What does the if/else print?

A. even
B. odd
C. Nothing
D. It doesn't compile

**7.3** How should the line `if (y & 1 == 0)` be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

### Question 8: Static variables and Macros

```c
#include <stdio.h>

#define DOUBLE(x) x + x

int counter(void) {
    static int c = 0;
    c++;
    return c;
}

int main(void) {
    int a = counter();
    int b = counter();
    int c = counter();
    int r = DOUBLE(a + 1) * 2;

    printf("%d %d %d %d\n", a, b, c, r);
    return 0;
}
```

**8.1** What does the program print?

A. 1 2 3 8
B. 1 1 1 5
C. 1 2 3 4
D. 1 2 3 5

**8.2** If the macro were instead `#define DOUBLE(x) ((x) + (x))`, what would r be?

A. 4
B. 5
C. 8
D. 6

**8.3** `main` declares `int c` while counter declares `static int c`. How should this be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

Assume `data.txt` exists in the working directory and contains exactly these three lines:
 
```txt
10 20
30
abc
```
 
```c
#include <stdio.h>
 
int main(void) {
    FILE *fp = fopen("data.txt", "r");
    if (fp == NULL) {
        perror("open");
        return 1;
    }
 
    int a, b, c, count = 0;
    int d = 7;
 
    count += fscanf(fp, "%d %d", &a, &b);
    count += fscanf(fp, "%d", &c);
    count += fscanf(fp, "%d", &d);
    fclose(fp);
 
    printf("%d %d %d\n", a + b + c, count, d);
    return 0;
}
```
 
**9.1** What does the program print?

A. 60 4 7
B. 60 3 7
C. 60 3 0
D. 60 2 7

**9.2** What does the third `fscanf` return?

A. -1 (`EOF`)
B. 0
C. 1
D. It is undefined behavior

**9.3** The second `fscanf` is changed to `fscanf(fp, "%d", c);` (no `&`). How should it be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

```c
#include <stdio.h>
 
int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }
int mul(int a, int b) { return a * b; }
 
int main(void) {
    int (*ops[3])(int, int) = { add, sub, mul };
    int v = 6;
 
    for (int i = 0; i < 3; i++)
        v = ops[i](v, i + 2);
 
    printf("%d\n", v);
    return 0;
}
```
 
**10.1** What does the program print?

A. 18
B. 12
C. 20
D. 40

**10.2** The line `int r = ops(v, 2);` is added before `return 0;`. How should it be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

**10.3** The line `ops[3](v, 1);` is added before `return 0;`. How should it be classified?

A. Compiler error
B. Runtime error
C. Logic error
D. No error

## Section 3 - Coding Questions

**Assumptions:** `<stdio.h>`, `<stdlib.h>`, `<string.h>`, and `<stddef.h>` are included. Functions that allocate memory should check for allocation failure.

### Question 1: Reverse an array

Write `void reverse(int *arr, size_t n)` that reverses an array of `n` ints **in place**.
 
- Use two pointers that move toward each other. Do not use `arr[i]` indexing.
- It must work for `n == 0` and `n == 1`.

Examples:
1. `{1, 2, 3, 4, 5}` becomes `{5, 4, 3, 2, 1}`.
2. `{6, 7, 8, 9}` becomes `{9, 8, 7, 6}`

### Question 2: Singly Linked List

```c
typedef struct Node {
    int val;
    struct Node *next;
} Node;
```
 
**(a)** Write `Node *push_back(Node *head, int v)`, which appends a new node to the end of the list and returns the (possibly new) head. It must work on an empty list (`head == NULL`).
 
**(b)** Write `Node *reverse_list(Node *head)`, which reverses the list **in place by relinking existing nodes**. Do not allocate new nodes. It returns the new head.

**(c)** Write `void free_list(Node *head)`, which frees an entire list.

 
Example: `1 -> 2 -> 3` becomes `3 -> 2 -> 1`.


### Question 3: Pointers as output parameters

Write `int *filter_evens(const int *arr, size_t n, size_t *out_count)`. It returns a newly allocated array containing only the even values, in their original order, and stores how many there are in `*out_count`. If there are none (or allocation fails), it returns `NULL` and sets `*out_count` to 0.

Example: `{3, 8, -2, 5, 10}` gives `{8, -2, 10}` with `*out_count == 3`.
 
#### Question 5: Stack

A fixed-size stack of ints is stored in an array:
 
```c
#define STACK_CAP 4
 
typedef struct {
    int data[STACK_CAP];
    int top;   // index of the top element; -1 when the stack is empty
} Stack;
```
 
A new stack is created with `Stack s = { {0}, -1 };`.
 
Write `int stack_push(Stack *s, int v)` and `int stack_pop(Stack *s, int *out)`. Both return 1 on success. `stack_push` returns 0 (and changes nothing) if the stack is full, and `stack_pop` returns 0 (and writes nothing) if the stack is empty.


### Question 6: Queue

A fixed-size queue of ints is stored in an array that **reuses freed slots** (a circular buffer):
 
```c
#define QCAP 5
 
typedef struct {
    int data[QCAP];
    size_t head;   // index of the front element
    size_t size;   // number of elements currently stored
} Queue;
```
 
A new queue is created with `Queue q = {0};`.
 
Write `int enqueue(Queue *q, int v)` and `int dequeue(Queue *q, int *out)`. Both return 1 on success. `enqueue` returns 0 (and changes nothing) if the queue is full, and `dequeue` returns 0 (and writes nothing) if it is empty. Use `%` to wrap indices.

### Question 7: Enum Lookup

```c
typedef enum { MON, TUE, WED, THU, FRI, SAT, SUN, DAY_COUNT } Day;
```
 
Write `const char *day_name(Day d)`, which returns the full name of the day (`"Monday"`, `"Tuesday"`, and so on).
 
- Use an array of strings indexed by the enum value.
- Return `"Invalid"` if `d` is outside the valid range.
Example: `day_name(WED)` returns `"Wednesday"`.

### Question 8: Tagged Unions

A `Value` holds either an int, a double, or a string, and the `type` field records which one is currently stored:
 
```c
typedef enum { VAL_INT, VAL_DOUBLE, VAL_STRING } ValType;
 
typedef struct {
    ValType type;
    union {
        int i;
        double d;
        const char *s;
    } as;
} Value;
```
 
Values can be created like this:
 
```c
Value a = { VAL_INT,    { .i = 5 } };
Value b = { VAL_DOUBLE, { .d = 3.5 } };
Value c = { VAL_STRING, { .s = "hi" } };
```
 
Write `double value_total(const Value *vals, size_t n)`, which returns the total of an array of `n` values, where:
 
- an int contributes its value,
- a double contributes its value, and
- a string contributes its **length** (a `NULL` string contributes 0).
Example: the array `{ a, b, c, a }` above totals `5 + 3.5 + 2 + 5 = 15.5`.

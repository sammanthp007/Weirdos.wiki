## Useful links
- [All of C operators](https://www.cs.auckland.ac.nz/references/unix/digital/AQTLTBTE/DOCU_059.HTM)

## On `extern`
1. Declaration can be done any number of times but definition only once. Declaration does not allocate memory, but definition allocates memory too.
2. `extern` keyword is used to extend the visibility of variables/functions().
3. By default, the declaration and definition of a C function have “extern” prepended with them. 
```
void foo()
# is the same as
extern void foo()
```

4. When extern is used with a variable, it’s only declared not defined.
```
int a # is variable definition
extern int a # is a variable declaration
```
5. As an exception, when an extern variable is declared with initialization, it is taken as definition of the variable as well.
```
extern int a = 0 # allocates memory too
```

## On Macros `#define`
- They are used to define constant values that are being used repeatedly in program.
```
#define MAX 10
```
- They provide text replacement at pre-processing time i.e. the values are substituted before compile time (i.e. inline)
- They can also accept parameters and return values.
```
#define SQUARE(x)        (x * x)
#define SWAP(a,b)        ({a ^= b; b ^= a; a ^= b})
#define ABS(x)           (((x) < 0) ? -(x) : (x))
#define MAX(a,b)         ((a < b) ?  (b) : (a))
#define BIGGEST(a,b,c)   ((MAX(a,b) < c) ?  (c) : (MAX(a,b)))
```
- One caveat: macros are substituted whole wherever they are used in a program: this is potentially a huge amount of code repetition.
- A second caveat: function calls cannot be used as macro parameters.
```
ABS (cos(36))           # this will not work
```

## On `#ifdef`
- Text inside an ifdef/endif or ifndef/endif pair will be left in or removed by the pre-processor depending on the condition.
```
#ifdef HAS_GLUCOSE
<controlled code/text here>
#endif /* HAS_GLUCOSE */
```

- You cannot start a conditional group in one file and end it in another
- Sometimes you wish to use some code if a macro is not defined. You can do this by writing `#ifndef` instead of `#ifdef`.
- The comment following the `#endif` is not required, but it is a good practice if there is a lot of controlled text, because it helps people match the `#endif` to the corresponding `#ifdef`.



## On `inline` functions
- It generally optimized function running by substituting the code of the function into its caller.
- Compiler interprets the inline keyword as a mere hint or request to substitute the code of function into its function call.
```
inline int max(int a, int b);
```
- There must be a definition in the same translation unit. The standard refers to this as an inline definition.
```
// a definition mentioning inline
inline int max(int a, int b) {
  return a > b ? a : b;
}
```
- The function won't be callable from other files; if another file has a definition that might be used instead.

## On `static`
- A static variable inside a function keeps its value between invocations.
- A static global variable or a function is "seen" only in the file it's declared in. Used as encapsulation, like a private keyword in JAVA.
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
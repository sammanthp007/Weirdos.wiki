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
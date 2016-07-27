# Functional wrapper around the try-catch-finally block

This little library is partially inspired by the Scala [Try](http://www.scala-lang.org/api/2.9.3/scala/util/Try.html) class, but has different approach. The main goal was to keep functional code as close as possible to its operator analogue.

Simple example:

Let's consider some simple Java code using exception handling
```java
...
try {
   double result = a/b;
} catch( ArithmeticException e) {
   System.out.prinltn("Arithmetic Exception: "+e.getMessage());
}
```

You can do the same thing using the ftry library
```java
Try t = new Try(()->{
   double result = a/b;
}).orCatch(ArithmeticException.class, (ArithmeticException e)->{
   System.out.prinltn("Arithmetic Exception: "+e.getMessage());
});

t.evaluator().eval();
```
 
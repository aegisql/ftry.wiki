# Functional wrapper around the try-catch-finally block

This little Java8 library is partially inspired by the Scala [Try](http://www.scala-lang.org/api/2.9.3/scala/util/Try.html) class, but has different approach. The main goal was 1) to keep functional code as close as possible to its operator analogue. 2) Provide tools to handle exceptions in Java lambdas. As you probably know, Java 8 lambdas cannot be used if they have unhandled checked exceptions.

Connect dependency to your project (Java 8 or higher):
```xml
<dependency>
    <groupId>com.aegisql</groupId>
    <artifactId>ftry</artifactId>
    <version>1.0.2</version>
</dependency>
```
Check the latest version: http://mvnrepository.com/artifact/com.aegisql/ftry

## Simple examples:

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
}).orCatch(ArithmeticException.class, e -> {
   System.out.prinltn("Arithmetic Exception: "+e.getMessage());
});

t.evaluator(Exception.class).eval();
```
As you can see, visually and semantically this code is very close to its operator prototype.

What benefits gives this approach? The first thing you may notice is lazy evaluation. Second,
orCatch method takes a [ExceptionBlock&lt;ArithmeticException&gt;](https://github.com/aegisql/ftry/blob/master/src/main/java/com/aegisql/util/function/ExceptionBlock.java), thus, you can provide inline code, as in example above, or you can
use any external method. But there are more. Lets look in some examples.

Let's modify our equation
```java
   Double result = Double.parseDouble(a)/b;
```
We now have three possibilities for failure

* NullPointerException - if a is null
* NumberFormatException - if a does not contain a parsable double.
* ArithmeticException - if b is zero.

There are two ways we can modify our functional code

1). Use more generic exception handling
```java
Try t = new Try(()->{
   Double result = Double.parseDouble(a)/b;
}).orCatch(RuntimeException.class, e -> {
   System.out.prinltn("Runtime Exception: "+e.getMessage());
});

t.evaluator(Exception.class).eval();
```
2) add more catch blocks
```java
Try t = new Try(()->{
   Double result = Double.parseDouble(a)/b;
}).orCatch(ArithmeticException.class, e -> {
   System.out.prinltn("Arithmetic Exception: "+e.getMessage());
}.orCatch(NullPointerException.class, e -> {
   System.out.prinltn("Null Pointer Exception: "+e.getMessage());
}.orCatch(NumberFormatException.class, e -> {
   System.out.prinltn("Number Format Exception: "+e.getMessage());
});

t.evaluator(Exception.class).eval();
```
3) Catch multiple exceptions in one error handler
```java
Try t = new Try(()->{
   Double result = Double.parseDouble(a)/b;
}).orCatch(ArithmeticException.class, e -> {
   System.out.prinltn("Arithmetic Exception: "+e.getMessage());
}.orCatch(NullPointerException.class, e -> {
   System.out.prinltn("Null Pointer Exception: "+e.getMessage());
}.orCatch(NumberFormatException.class, e -> {
   System.out.prinltn("Number Format Exception: "+e.getMessage());
});
```
You can add analogue of the final block
```java
Try t = new Try(()->{
   Double result = Double.parseDouble(a)/b;
}).orCatchOneOf(e -> {
   System.out.prinltn("Runtime Exception: "+e.getMessage());
},ArithmeticException.class,NullPointerException.class,NumberFormatException.class).withFinal(()->{
   System.out.println("Finished!")
});
```
## Evaluator
Functional Interface [Eval](https://github.com/aegisql/ftry/blob/master/src/main/java/com/aegisql/util/function/Eval.java)
fills the gap in Java8 functional interfaces. 
```java
@FunctionalInterface
public interface Eval <TH extends Throwable> {
   public boolean eval() throws TH;
...
}
```
Method eval() returns true on success, false on failure, and it can also throw a controlled exception, defined by generic type TH. In this case "success" means that code you passed as a parameter to the "orCatch" methods has never been evaluated. 

Class [Try](https://github.com/aegisql/ftry/blob/master/src/main/java/com/aegisql/util/function/Try.java) gives access to different evaluation scenarios. Most common method evaluatorBuilder() gives developers full control over the exception handling process, however, it is hard to use. So, we provided additional methods for most common exception handling use cases.

First you've already seen. 
```java
public void doSomething() throws SomeException {
//this method will throw the SomeException _________
//                                                  |
//                                                  V
boolean result = t.evaluator(SomeException.class).eval();
...
}
```
The most simple evaluator. This method has special application because of its excessive interface.
If you want to keep some type of exception unhandled and process it outside of the Try wrapper, then you should use this method. "SomeException" will be able to escape.
It can be also used as an intermediate evaluator followed by exception wrapper. Wrapper, as clear from its name, wraps any unhandled exception into exception of type you define. 
```java
boolean result = t.evaluator(Throwable.class).wrapThrowable(RuntimeException.class).eval();
```
In this example any Throwable that escaped the eval method will be wrapped into a RuntimeException  

```java
runtimeEvaluator()
```
This evaluator wraps all unhandled exceptions into a RuntimeException. It does exactly the same exception wrapping as in example above, but much easier to use.

```java
EvalStatus status = t.wrappedEvaluator().eval();

if( status.success() ) {
  System.out.println("Success!");
} else {
   System.out.println( status.error() );
}


```
This method provide a safe evaluator. It will never allow any exception be re-thrown or lost,
As you noticed, its eval method returns the [EvalStatus](https://github.com/aegisql/ftry/blob/master/src/main/java/com/aegisql/util/function/EvalStatus.java) which allows you to check status of evaluation safely and retrieve an exception object, if it happened.

###Introduction to the Tasks Library (v0.2)
So, we all know that we need to write asynchronous code for one reason or another (responsive UI, scalability of server side code, you name it). Consider a synchronous piece of code like this:
```java
private String getStuff(String name) throws IOException{
    String id = getPersonId(name);
    byte[] image= downloadPersonImage(id);
    String imagePath = makeImagePath(id);
    saveImageToDisk(image,imagePath);
    return imagePath;
}
```

Pretty straightforward. This is the way we used to write IO/network bound code. Now, let's try to make it asynchronous. To do that, we assume that the IO bound methods are replaced by async versions that take a callback parameter (note that for the sake of brevity and clarity, I use Java 8 syntax throughout this documentation).
```java
private String getStuffCallBackAsync(String name, final Callback<String> callback){
    asyncGetPersonId(name,id -> {
        asyncDownloadPersonImage(id, image -> {
            String imagePath = makeImagePath(name);
            asyncSaveToDisk(image, imagePath, () ->{
                callback.call(imagePath);
            }); 
        }); 
    });
}
```
Not too bad, you might say. Fair enough. Now let's add some error handling, shall we? (Note that in our synchronous code, we just let any exceptions pass through).
```java
    private void getPictureCallBackAsyncWithErrorHandling(final String name, final Callback<String> callback) {
        asyncGetPersonId(name, new Callback<String>() {
            @Override
            public void call(final String id) {
                asyncDownloadPersonImage(id, new Callback<byte[]>() {
                    @Override
                    public void call(byte[] image) {
                        final String imagePath = makeImagePath(name);
                        asyncSaveToDisk(image, new Callback<Void>() {
                            @Override
                            public void call(Void result) {
                                callback.call(imagePath);
                            }

                            @Override
                            public void error(Exception exception) {
                                callback.error(exception);
                            }
                        });
                    }

                    @Override
                    public void error(Exception exception) {
                        callback.error(exception);
                    }
                });
            }

            @Override
            public void error(Exception exception) {
                callback.error(exception);
            }
        });
    }
```
This time it doesn't look so nice, does it? What if we could write code that looked like the synchronous version? Maybe something like this:
```java
    private Task<String> getPictureAsync(String name) {
        return getPersonIdAsync(name)
                .then(id -> downloadPersonImageAsync(id))
                .then(image -> {
                    final String imagePath = makeImagePath(name);
                    return SaveToDiskAsync(image, imagePath)
                            .thenSync(__ -> return imagePath);
                });
    }
```
Well I've got good news, that's exactly the kind of code we can write with the Tasks library.

As you might have guessed, the generic `Task<T>` class sits at the heart of this library. You probably have realized that this class represents an operation that will finish at some point in the future (if all goes well) and produce a result of type T; OR it will crash and burn at some time in the future and produce an Exception. That's pretty much like a synchronous operation. For example if you have a method
` private Bar f (Object x) throws Exception{...}`
It will either give you a `Bar`, or throw an exception. Now, a `Task<Bar>` would do the same, except it would do it asynchronously.

####The geeky stuff
In computer science literature, these kinds of classes are also known as Futures, or Promises. There are a few libraries similar to this one for different languages and frameworks. As for the ones I got inspiration from, I point you to .Net's Task Parallel Library, and [the async/await feature in C# (and VB)](https://msdn.microsoft.com/en-us/library/hh191443.aspx); [F#'s awesome async workflows](https://msdn.microsoft.com/en-us/library/dd233250.aspx); and JavaScript's [When.js](https://github.com/cujojs/when) and [ECMAScript 6's promises](http://es6-features.org/#PromiseUsage).

While we are being nerdy, I would also like to point out that Task<T> is a [monadic type](http://en.wikipedia.org/wiki/Monad_%28functional_programming%29). The nice thing about monadic types (Task<T> included) is that it's pretty easy to compose them, and make chains or workflows using them. Monadic types have a bind operation of this signature:

```M<T> * (T -> M<U>) -> M<U>```. 

Task's bind operation is the then method, with this signature:
```java
public <U> Task<U> then(Function<T, Task<U>> continuation)
```
As you have seen, this method makes it quite easy to chain async operations and create new ones. Here is how it works. When you write
```java
getPersonIdAsync(name)
    .then(id -> downloadPersonImageAsync(id))
```
The then method takes a piece of code (in the form of a lambda here), which is called a *continuation*, and when the runs when the original Task completes successfully, passing the result of the original Task to it as the parameter. The continuation in turn returns another Task, so then() gives you a Task object which effectively has the same result as the Task returned by the continuation.

Monadic types also have another operation called unit, or return. The signature of unit is `T -> M<T>`. It simply takes a value and packages it inside the monadic type. Our equivalent operation is this method:
```java
public static <T> Task<T> fromResult(T result)
```
This method just creates a `Task<T>` object that is already done and has the given value. 

If you have been paying attention, you should have seen another method that I used in the example: `thenSync()`. It happens a lot that after an async operation you want to do something, but there is no asynchrony in that. To make writing these pieces of code a bit more convenient, you can use `thenSync()` (and other `*sync()` methods). This method just combines then and fromResult. So instead of writing
```java
blahAsync.then( x -> Task.fromResult(f(x)))
```
You can write
```java
blahAsync.thenSync( x -> f(x))
```

###Error handling
You might ask 'But what about error handling?' Take a look at this piece of code:
```java
    private Object foo(Object x) throws Exception{
        Object y = f(x);
        return g(y);
    }
```
In the above piece of code, if either f or g throws an exception, the exception passes through foo, so you can say that foo either (a) throws if f or g throws, or (b) returns the result it is supposed to return. Now consider the asyncified version of foo:
```java
    private Task<Object> fooAsync(Object x) {
        return fAsync(x)
                .then(y -> gAsync(y));
    }
```

Here, the situation is similar; if either `fAsync()` or `gAsync()` ends up with an exception, the Task object returned by `fooAsync()` completes with the same exception.

In addition, you except to be able to handle errors instead of just letting them propagate. For handling errors `Task<T>` has **`tryCatch()`** and **`tryCatchSync()`**. Continuing with the example above, suppose you want to fall back to a default value if `f()` fails.
```java
    private Object foo(Object x) throws Exception{
        Object y;
        try {
            y = f(x);
        } catch (Exception ex) {
            y = defaultY;
        }
        return g(y);
    }
```
The asyncified version would be
```java
    private Task<Object> fooAsync(Object x) {
        return fAsync(x)
                .tryCatchSync(ex -> {
                    return defaultY;
                })
                .then(y -> gAsync(y));
    }
```
Look at that, it is even more concise!


###Continuations in a nutshell
Here are all the methods for creating continuations for tasks:

Name | Signature | Description
:---|:---|:---
then|```javaTask<U> then(Function<T, Task<U>> continuation)```|The continuation runs upon successful completion of the task.|
tryCatch|```javaTask<T> tryCatch(Function<Exception, Task<T>> catchBody)```|The continuation runs if the task ends with an error. The resulting task gets the value of the original task if it completes successfully, otherwise it gets the value of the task returned by the continuation parameter.|
continueWith|```javaTask<U> continueWith(Function<Task<T>, Task<U>> continuation)```|The continuation runs when the task completes, either successfully or in error.|
tryFinally |```javaTask<T> tryFinally(Function<Void,Task<Void>> finallyBlock)```|The finally block runs when the task completes, either successfully or in error. The task returned by this method still has the state and value of the original task|

Again, all these methods have synchronous siblings for convenience.


###Querying a `Task<T>` object
In addition to using Task's methods for composing tasks, you can ask questions from a `Task<T>` object. A Task object can be in one of three states:
```java
    public enum State {
        NotDone,
        Succeeded,
        Failed,
    }
```


The states are pretty self explanatory, so I won't bloviate too much about them. You can get the (current) state of a `Task<T>` object by calling its `getState()` method. 

You can also get the result of a Task object. The `result()` method returns the result of a `Task<T>` object. But what if the task object isn't done yet, or what if it has Failed? This method has quite a bit of functionality built in, so in the case of a task not being done yet, it blocks until a result is provided. And in case of a task that is `Failed`, it throws the exception. 

There is also a `getException()` method, this method always returns immediately, meaning that it won't block execution waiting for the task to complete, so in case of a task that is not done yet, or a task that `Succeeded`, it returns null.


###Executors and threading
This is a freaking async library, so I am oficially obligated to talk about threading. 

When you write a piece of async code, sometimes you want to control where (on which thread) the continuations run, you can't just let them run wherever the heck they feel like it. Case in point: UI code.
```java
    private void uiExample() {
        getBalanceAsync()
                .thenSync(balance -> {
                    txtBalance.setText(String.format("Your balance: %d", balance));
                });
    }
```

Now you might not give a damn, but the UI framework it is really, really adament that the `setText(...)` line runs on the UI thread. How do you make that happen? 

The Tasks library has the concept of continuation executors. The continuation executor of a task tells it where (on which [Executor](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Executor.html)) it should schedule its continuations. Good, so how do you set a task's continuation executor? Well, you don't! Because task objects are sort of immutable, or maybe read-only I should say. What you do instead is get another Task object with the continuation executor that you want:
```java
    private void uiExample() {
        getBalanceAsync()
                .continueOn(TaskUtils.toExecutor(MyActivity.this))
                .thenSync(balance -> {
                    txtBalance.setText(String.format("Your balance: %d", balance));
                });
    }
```
The continueOn() method has this signature:
```java
public Task<T> continueOn(Executor continuationExecutor)
```
The task it returns is just like the task it was created from (the same result or exception), with the only difference being that it runs its continuations (the then()s and tryCatch()es and so on) on the given `Executor`; and they also get the same continuation executor, so the continuation executor propagates through the child tasks.


###Control flow constructs
The things I've talked about so far covers a good deal of situations in which you need to write async code. But some more remain. I'll cover a couple here, there are still more methods for writing async code that you should look up in the java doc.
 
The async code that you want to write might need to do the same thing on a bunch of objects, you know, like a for loop would. Take a look at this example:
```java
    private List<String> getPictures(List<String> names) throws Exception {
        final List<String> result = new ArrayList<>();
        for (String name : names) {
            result.add(getPicture(name));
        }
        return result;
    }
```
How do you convert it to to async code? Using Task's static `forEach()` method:

```java
    private Task<List<String>> getPicturesAsync(List<String> names) {
        final List<String> result = new ArrayList<>();
        return Task.forEach(names, name -> {
            return getPictureAsync(name).thenSync(path -> result.add(path));
        }).thenSync(__ -> {
            return result;
        });
    }
```
You can even do one better:
```java
    private Task<List<String>> getPicturesAsync2(List<String> names) {
        return Task.forEachGenerate(names, name -> {
            return getPictureAsync(name);
        });
    }
```

Now try writing this kind of code with callbacks! What? 'It's not very difficult' you say? Fine, throw in a bit of error handling too!


###When all else fails
Here is another fun scenario to consider: You want to get, say, weather info; and you have two weather services that you can call, one is AceWeather, the other BeInformed, but these services are a bit iffy, and they might go down from time to time, but hopefully not at the same time, so you think 'Ok, I ask them both for weather info'. Great idea! So let's write the code:
```java
    private Task<WeatherInfo> getWeatherAsync() {
        final Task<WeatherInfo> ta = getFromAceWeatherAsync();
        final Task<WeatherInfo> tb = getFromBeInformedAsync();

        return Task.whenAnySucceeds(ta, tb).then(t -> {
            return (t == ta) ? ta : tb;
        });
    }
```
Here, whenAnySucceeds returns a task that completes *when any* of its inputs completes *successfully*, with the completed task as its result.

Ok, while we are having fun, how about this scenario: after a while, you realize that AceWeather's results are more accurate, the problem is, AceWeather is sometimes just too slow to respond, so you decide that if it returns its result under 5 seconds, you get its result, otherwise you go with BeInformed. Armed with your infinite wisodom, you write:
```java
    private Task<WeatherInfo> getWeatherAsync2() {
        final Task<WeatherInfo> ta = getFromAceWeatherAsync();
        final Task<WeatherInfo> tb = getFromBeInformedAsync();

        return Task.whenAll(Task.whenAny(ta, Task.delay(5000)), Task.whenAnySucceeds(ta, tb)).thenSync(__ -> {
            return (ta.getState() == Task.State.Succeeded) ? ta.result() : tb.result();
        });
    }
```

As you have wisely realized on your own, `whenAll()`, returns a Task that completes *when all* its parameters have completed (either successfully or in error), and `whenAny()` returns a Task that completes *when any* of its parameters completes (again, either successfully or in error).


###Composing is great, how do I create Tasks in the first place?
So far, I have explained how to compose and combine task objects, but I always assumed that you could get your async operations as `Task` objects to begin with. But how do you do that? I mean, libraries don't use Tasks for their async operations. They usually take callback parameters instead.

####TaskBuilder
To create Tasks from nothing, there is the `TaskBuilder<T>` class. At the beginning of this documentation, we assumed that we had callback returning methods, for example for getting a person's id:
```java
void asyncGetPersonId(String name, Callback<String> callback)
```
Then to introduce the Tasks library, we assumed that we had a Task returning version of it. Let's now implement this Task returning version.
```java
    private Task<String> getPersonIdAsync(String name) {
        final TaskBuilder<String> taskBuilder = new TaskBuilder<>();
        asyncDownloadPersonImage(name, new Callback<String>(){
            @Override
            public void call(String result) { taskBuilder.setResult(result); }

            @Override
            public void error(Exception exception) { taskBuilder.setException(exception); }
        });
        return taskBuilder.getTask();
    }
```
The `TaskBuilder<T>` class is the way you can make `Task<T>` objects when you want to bring other, more pedestrian approaches to asynchrony to the world of Tasks. You can either say the Task was completed with a result by calling `TaskBuilder`'s `setResult()` method, or that the Task failed by calling `setException()` method on `TaskBuilder`. And of course you get the Task object by calling `getTask()`.

####Futures
Java has a (pretty terse) built in library for working with futures, based on its [`Future<T>`](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Future.html) interface; which isn't all that well designed if you ask me. Anyhow, it is possible to convert `Task`s to Java's `Future`s and vice versa using `Task` class' (Task class's? Task classss?) static `fromFuture()` and non-static `toFuture()` methods. Just beware that using these methods, especially `fromFuture()` isn't without caveats (Did I mention `Future<T>` wasn't well designed?). You can take a look at these methods' javadoc for more information.

####Rx
There is one more thing worth mentioning on the subject. The [RxJava](https://github.com/ReactiveX/RxJava/wiki) library, which is a library for [reactive programming](http://en.wikipedia.org/wiki/Reactive_programming) that is gaining popularity (I think), has the type `Observable<T>`. If you take `Task<T>` to be the async version of T, one way of thinking about observables is to take `Observable<T>` as the async version of `Iterable<T>`. The Tasks library has a sibling library called TasksRx, in that library there is a class called `TaskRx`. It has two static methods for converting Observable objects to Task objects and vice versa. So, if the library you use produces Observables (like [Retrofit](http://square.github.io/retrofit/)) or you use RxJava yourself, you can easily use `Task`s and `Observable`s together and go back and forth between them.

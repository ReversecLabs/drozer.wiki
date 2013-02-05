The Module @execute()@ method has seamless access to the Dalvik VM on the Android device, through reflection. This allows the module to instantiate and interact with Java objects as if they were available locally.

To instantiate an object, use the @new()@ method:

```python
my_object = self.new("some.package.MyClass")
```

You will have a handle for the instantiated object in @my_object@, which you can use like the Java object:

```python
my_object.some_field                #=> returns the value in some_field
my_object.aMethod()                 #=> invokes the aMethod() method, and returns the return value
my_object.aMethod("with arguments") #=> invokes the overloaded version of aMethod() that accepts a String
                                    #   argument
```

You may pass arguments to the constructor by appending them to the invocation of @new()@:

```python
my_object = self.new("some.package.MyClass", "with string")
```

You can also get a handle on a class to interact with static methods and fields, or to instantiate it manually:

```python
my_klass = self.klass("some.package.MyClass")
my_object = self.new(my_klass)
```

If you want to instantiate a static class, you must use its fully-qualified Java name. For instance, consider the following:

```java
package com.myapp.somepackage

class MyClass {

  public static class MyOtherClass { }

}
```

You must use @com.my.app.somepackage.MyClass$MyOtherClass@ to resolve the static class.

All class and object handles that your module collects are invalidated when the @execute()@ method returns.

h3. Dealing with Returned Types

When a reflected method or property returns a value, Mercury tries to handle it seamlessly as both a reflected and a native type.

h4. Objects

An Object can be used exactly as an object instantiated through reflection: its properties and methods can be accessed and invoked.

h4. Primitives

A primitive will be encapsulated as a @ReflectedPrimitive@ in your module. This _should_ behave exactly as the native type.

However, this feature is not perfect yet. If you have difficulty interacting with the @ReflectedPrimitive@ type, you can access its @_native@ property to get the raw Python datatype.

h4. Arrays

An array will be encapsulated as a @ReflectedArray@. This mirrors the interface of a native Python list, and allows you to iterate through the elements and use indices to access individual elements.

h3. Handling Exceptions

If the executed Java throws an exception, it will be propogated back into your module as a @ReflectionException@ (from the package @mwr.droidhg.reflection@).

If uncaught, the Mercury runtime will intercept this exception, print it to screen and terminate your module's execution.

When developing a module, it helps to pass the @--debug@ option to the console as you launch it, this will give you a full stack trace detailing where the exception was triggered.
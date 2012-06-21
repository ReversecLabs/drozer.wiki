# Using Reflection

Mercury now supports reflection, which allows java calls to be made dynamically at runtime from the python code.

## Reflection Basics

To get started, construct a Reflection object:

<pre><code>from merc.lib.reflect import Reflect

r = Reflect(session, debug)
</code></pre>

### Reflect class

The Reflect object then contains all the methods necessary to construct java objects on the server side, and call methods and retrieve fields.  During reflection, the idea is to construct java objects on the server, which are represented within python on the client as _ReflectedObjRef_ objects.  These objects are designed to keep track of the server side objects and proxy methods and field requests to them.

The reflection object has the following methods:

* **Resolve** - Takes a string representing a java object (such as "android.content.Intent") and returns a ReflectedObjRef that represents the java class object for that string.
* **Construct** - Calls the constructor on a java object and passes through any arguments.
* **Invoke** - Takes an object, a method name string and any arguments, and calls the method on the object with the arguments.
* **Setprop** - Takes an object, a property/field/attribute and a value and sets the property of the object to that value.
* **Getprop** - Takes an object and a property/field/attribute and returns the value of that object's field.
* **Delete** - Remove an object from the server store, so that it can be garbage collected.  ReflectedObjRefs for that object will no longer be valid.
* **DeleteAll** - Removes all objects from the server store, and all ReflectedObjRefs will be invalidated.

It also features three additional functions to help make reflecting easier:

* **New** - Takes a string and arguments, and calls resolve on the string and passes that and the arguments to construct. 
* **GetCtx** - Get the android application context.
* **Classload** - Allows for classloading, see below.

So, for example, to construct an intent object, you could use either of the following code snippets:

<pre><code>intentcls = r.resolve('android.content.Intent')
intent = r.construct(intentcls, 'android.provider.Telephony.SECRET_CODE')
</code></pre>

<pre><code>intent = r.new('android.content.Intent', 'android.provider.Telephony.SECRET_CODE')
</code></pre>

### Objects

Once the object is constructed, the object reference will proxy all methods and attribute requests into the appropriate reflection requests.  As such, the following code snippets are identical:

<pre><code>newintent = r.invoke(intent, 'getAction', r.getprop(intent, 'ACTION_VIEW'))
</code></pre>

<pre><code>newintent = intent.getAction(intent.ACTION_VIEW)
</code></pre>

### Primitives

The reflection code will attempt to convert primitives and strings from their native python into the closest Java equivalent.  However, for some circumstances this will not work.  In those instances, the appropriate ReflectedPrimitive object should be constructed, passing in the current reflection object, as follows:

<pre><code>newintent = intent.putExtra('Letter', ReflectedPrimitive('char', 'c', reflect = r))
</code></pre>

### Arrays

Arrays are addressable as expected, and will be automatically converted into the appropriate java array as necessary.

### Exceptions

Exceptions are thrown as python JavaReflectionException objects, with a message indicating the remote exception that occurred.

## Class Loading

Since reflection requires messages sent to and from the server for every method call, or field lookup, it can be quite time consuming, particularly for heavily iterative operations.  As an alternative, a _classloading_ function has been built into the reflection code.  This allows native code to be written, and then run as part of the mercury server dynamically.

### Creating the Java Code

To load a class, the class code must be generated.  This is done by creating a class for android (it can be in the default package) and compiling it.  Once the compiled .class file exists, it can be converted into an android jar/apk file using the dx command, which is part of the standard android development kit.  The command would look like:

<pre><code>dx --dex --output file.apk file.class
</code></pre>

### Loading the class

The classload function takes a base64 encoded jar/apk file and transmits it to the server.  This is then saved to disk, and used to instantiate a DexClassLoader class, as in this example:

<pre><code>import base64

...

f = open('file.apk', 'rb')
classbytes = f.read()
f.close()

classloader = r.classload(base64.b64encode(classbytes))
</code></pre>

### Calling methods in defined classes

The classloader then acts as any other construct java object, and can be used to construct the object contained within the class file:

<pre><code>cls = classloader.loadClass('ObjectName')
obj = r.construct(cls, argument1, argument2)
obj.function()
</code></pre>

### Caveats and further information

It should be noted that the java apk is always written to the cache directory (so that android has the option of cleaning it up once it's done), and the dex file is also cached locally.  Since these use a fixed filename, it's currently not clear that two separate packages can be loaded by the classloader, since the dex file for the second will likely overwrite the dex file for the first.  It is therefore not recommended to use more than one classloader call per module.

For further information, please see the *information.secretcodes* example module and associated java file.
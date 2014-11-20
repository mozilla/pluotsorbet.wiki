*This document describes the interaction between the J2ME compiler and the rest of the runtime system. NOTE: This is NOT how things are currently happening.*

## Object Model

Java class inheritance is modeled using JavaScript prototype chains. This gives us virtual dispatch for free and also lets us benefit from many of the optimizations in the JS engine that are tuned to common JS code patterns.

Consider the following class hierarchy:

```java
class A {
  static int baz = 1;
  static {
    // static initializer
  }
  static void foo(int x) {
    // ...
  }
  int car = 2;
  void bar(int x) {
    // ...
  }

}

class B extends A {
  static int cat;
  void bar(int x) {
    // ...
  }
}
```
This is mapped to JavaScript as:

```javascript

function A() {
  this.car = 0;
}
A.prototype.class = A;
A.foo = function () { ... };
A.prototype.bar = function () { ... };
A.staticConstructor = function () { this.baz = 1; };
A.initialize = function () {
  var a = A.bind(null); // The returned function can be used as a constructor and also to hold static fields. 
  A.staticConstructor.call(a);
  return a;
}

function B() {
  this.car = 0;
}
B.prototype.class = B;
B.prototype = Object.create(A.prototype, null);
B.prototype.bar = function () { ... };
```

## Class Initialization

The following Java function:
```java
void main() {
  A a = new A();
  a.bar(1);
  A.baz = 3;
  B b = new b();
  B.cat = 5;
}
```

is compiled to:
```javascript
function main() {
  var a = new $.A(); // Causes class initialization.
  a.init(); // Call default constructor.
  a.bar(1);
  $.A.baz = 3;
  var b = new $.B(); // Does not call class initialization.
  $.B.cat = 5;
}
```
## Creating Isolates

```javascript
global: {
  $: Current Isolate
}

// All classes are installed as getters on this object.
isolatePrototype: {
  get A {
    this.A <= A.initialize(this);
  }
}

$ = Object.create(isolatePrototype); // Creates a new Isolate whose prototype points to the isolate prototype.
```

When first accessing `A` on an isolate `$` (`$.A`), the getter in the isolate prototype runs and creates a new initialized class object on the current isolate. Subsequent accesses to `$.A` read the isolate class object.

## Compiler Feedback - TODO
The compiler notifies the runtime system about the symbols that it needs. The runtime system needs to make these available on the global object in case they are ever accessed.

## Calling Convention
The current isolate is available in a global property named `$`. Virtual methods can access the receiver using `this`. 

### Devirtualization
If the receiver is already initialized, the compiler can sometimes emit direct calls to virtual or static methods. So: instead of `A.foo(3)` the compiler emits `A_foo(3)`. This saves one property lookup, but the method needs to be available on the global object. The compiler notifies the runtime of which methods need to be available on the global object.

## Field Access
Instance fields are looked up on the object directly: `a.car`. Static fields are looked up on the class isolate object: `$.A`.

## Exceptions
Common exceptions like the `NullPointerExceptions` exception doesn't need to be explicitly checked. These kinds of checks are very common in Java and checking for them explicitly would be quite expensive. Instead, we simply ignore the checks and let the JS engine throw.

```javascript
var a = null;
a.foo();
```

This triggers a exception that is caught by the interpreter somewhere up the call stack. The interpreter translates the JS exception into a proper `NullPointerExceptions` Java exception and re-throws or handles it. Check casts, array bounds, etc. need explicit checks.

## Type Checks

### Class Type Checks
Class type checks are emitted as calls to two runtime methods: `classCheckCast(o, C)` and `classInstanceOf(o, C)`. These are implemented efficiently using a display table. Each class holds a table of its base classes and its depth in the class hierarchy. This table is created during class loading. The subtype check becomes a lookup in this table:

```javascript
function classInstanceOf(o, C) {
  var c = o.class;
  var i = c.depth - C.depth;
  if (i < 0) {
    return false;
  }
  return c.baseClasses[i] === C;
}
```

See [Fast Subtype Checking in the Hotspot JVM](http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0CC8QFjAC&url=http%3A%2F%2Fwww.researchgate.net%2Fprofile%2FCliff_Click%2Fpublication%2F221552851_Fast_subtype_checking_in_the_HotSpot_JVM%2Flinks%2F0a85e5384ab016d06e000000&ei=WdZqVPDfNsLciQK_lYCICQ&usg=AFQjCNFUoXPhEj0SlJ9Ho17jXPqQf1IsDQ&sig2=RkA49Ba78Pz_Q_g3KUsAqw&bvm=bv.79908130,d.cGE) for details.

### Interface Type Checks
Interface type checks are emitted as calls to two runtime methods: `interfaceCheckCast(o, C)` and `interfaceInstanceOf(o, C)`. These require linear scans and are considerably slower.
Whether the type check is for an interface or class is known at compile time.

## Yielding
The J2ME runtime supports multi-threading. This means that a thread may need to yield to another thread. Suspending and resuming threads is easy for the interpreter since it has full control of the stack, but more difficult for the compiler.

Methods that can potentially yield need to be annotated as such. The compiler performs a call graph analysis to determine what call sites yield and then for each such call site it emits code that saves the state of the current frame following the call site. Consider the following function that calls a method `y` that yields.

```java
int x() {
  int a = 1;
  int b = 2 + y(); 
  int c = 3;
  return a + b + c;
}
```

Method `x` is compiled as:
```javascript
function x() {
  var t = y(); 
  if (isYielding) {
    $.pushFrame([1, 0, 0], [2], 7); // pushFrame(<locals>, <stack>, bytecodePosition);
    return;
  }
  return t + 6;
}
```

The state of the Java frame at the `y` call site (bytecode position 7) is locals = `[1, 0, 0]`, stack = `[2]`.

```javascript
function y() {
  if (...) {
    isYielding = true; // Yield
    return;
  }
}
```

If `y` yields by setting the global flag `isYielding` to `true` then the code following the call to `y` saves its frame by calling `$.pushFrame` and returns. This unwinds the stack of compiled methods all the way up to an interpreter frame where a proper interpreter call stack can be built and saved. This is possible because the compiler keeps a mapping of live values at each call yielding call site. 

Yielding code is expensive, thus it's important that we only insert it when we really need to.

## Name Mangling
The compiler uses name mangling scheme uniquely encode references to class names, fields and methods. Names are hashed to 32-bit numbers and then encoded using variable encoding of the following 64 chars: `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789$_`, a combination of which happen to be valid identifier names.

### Class Names
Classes are mangled by hashing the package name and class name. 

### Method Names
Methods are mangled by hashing the method name and signature.

### Field Names
Field names are mangled by escaping invalid identifier characters and making sure they don't conflict with JS identifiers like `toString`, `class`, etc.

# Compiling Class Files

To compile methods, use the `shell.js` script in `opt/build/`. The command syntax is:

```js opt/build/shell.js -cp [jar-file, ...] [-d] [-r] [-f]```

-  `-d`: Include debug Information, comments usually.
-  `-r`: Enable release mode, no compile time assertions.
-  `-f`: Regexp class filter, `.*` by default.

```
js opt/build/shell.js -cp java/classes.jar tests/tests.jar -d -r -f "SimpleClass" 
```

## Compiler Output

The compiler emits all compiled code into one large object literal. This is to avoid having to execute anything when loading the code.

```javascript
// asteroids/Rocket.class
var CC = {
  // Mangled class name.
  GBSB3n4: {
    // Class instance initializer. Every field is initialized to its default value.
    initializer: function() {
      // java/lang/Object
      // asteroids/Mobile
      this.cos = null;
      this.sin = null;
      this.ratioNum = 0;
      this.ratioDenom = 0;
      this.width = 0;
      this.height = 0;
      this.x = 0;
      this.y = 0;
      this.vx = 0;
      this.vy = 0;
      this._x = 0;
      this._y = 0;
      this.xold = 0;
      this.yold = 0;
      // asteroids/Rocket
      this.angle = 0;
      this.rockets = null;
      this._rangex = 0;
      this._rangey = 0;
    },
    // Class methods, both instance and static.
    methods: {
      // <init>
      GB3WxVw: function anonymous($) {
        var v5;
        v5 = Fcbw4W.prototype.GB3WxVw.call(this, $);
        return undefined;
      },
      // init
      G$mAgYt: function anonymous($, b, c, d, e, f) {
        var v10, v14, v15, v20, v21, v25, v28, v31, v34;
        v10 = this.G_JPrzS($, b, c);
        v14 = Fcbw4W.cos;
        v15 = v14[d];
        v20 = Fcbw4W.sin;
        v21 = v20[d];
        v25 = this.GB0Fahg($, (v15 << 4) + e | 0, (v21 << 4) + f | 0);
        v28 = this.angle = d;
        v31 = this._rangex = 0;
        v34 = this._rangey = 0;
        return undefined;
      }
      // ... methods
    }
  }
  // ... classes
}
```

Minified, this looks like:

```javascript
var CC = {GBSB3n4:{initializer:function() { this.sin = this.cos = null; this.angle = this.yold = this.xold = this._y =
this._x = this.vy = this.vx = this.y = this.x = this.height = this.width = this.ratioDenom = this.ratioNum = 0;
this.rockets = null; this._rangey = this._rangex = 0; }, methods:{GB3WxVw:function(a) {
Fcbw4W.prototype.GB3WxVw.call(this, a); }, G$mAgYt:function(a, c, d, b, e, f) { this.G_JPrzS(a, c, d); this.GB0Fahg(a,
(Fcbw4W.cos[b] << 4) + e | 0, (Fcbw4W.sin[b] << 4) + f | 0); this.angle = b; this._rangey = this._rangex = 0; }}}};
```

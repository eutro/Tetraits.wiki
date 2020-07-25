Clojure calls itself a dynamic, general-purpose programming language.
It is a dialect of [Lisp](https://en.wikipedia.org/wiki/Lisp_(programming_language)), and thus the syntax is generally rather simple.

It is recommended that you familiarize yourself with the language first, before you start writing Traits or Capabilities,
and you can find many helpful tutorials by simply searching.

Disclaimer: I am by no means a Clojure expert, this is just a quick primer to understand some basic concepts.

**Basic Expressions**

Much like in other languages, so called "literals" just represent what you type.
When there is a `;`, the rest of the line is considered a comment. These are ignored and don't affect the program.
```clj
1     ; This is an integer, a whole number.
0.5   ; This is a floating-point value, a non-whole number.
"foo" ; This is a string, which is text.
\e    ; This is a character, a single letter.
true  ; This is a boolean, which can be either true or false.
nil   ; This is nil, or null, which refers to the absence of a value.
```

Unlike many other languages, though, Clojure (and other Lisp dialects) uses [Prefix Notation](https://en.wikipedia.org/wiki/Polish_notation).

First, an opening parenthesis: `(`. Then the operand: `+`. Then any parameters: ` 3 2`. And finally a closing parenthesis `)`.

In other words:
```clj
(2 + 1) ; Doesn't work!
(+ 3 2) ; 5
```

These are called s-expressions.

You can even put s-expressions within each other:
```clj
(+ (/ 6 2) (* 2 2))       ; 7
(if true (+ 2 2) (/ 1 0)) ; 4
```

The [`if`](https://clojuredocs.org/clojure.core/if) expression evaluates its first parameter (here, `true`).
If it is not `false` or `nil`, it evaluates its second parameter (here `(+ 2 2)`),
otherwise it evaluates the second expression (here, `(/ 1 0)`). If there is no second parameter, it just evaluates to `nil`.

**Functions and Variables**

[`def`](https://clojuredocs.org/clojure.core/def) and [`let`](https://clojuredocs.org/clojure.core/let) can be used to define variables.

```clj
(def x 10)
x ; 10

(let [x 20]
  x) ; 20

(let [y 10
      x 30]
  (+ y x)) ; 40

y ; Doesn't work, y was only defined in the let.
x ; 10, as that's how it was defined on the first line.
```

Functions, such as operands (`+`, `-`, `/`, etc.) can be variables as well,
and can even be the results or parameters of other functions too.

```clj
(let [operator +]
  (operator 2 2))

(rand) ; A number between 0 (inclusive) and 1 (exclusive)

(let [mystery-operator (if (< 0.5 (rand))
                           +
                           -)]
  (mystery-operator 2 2)) ; either 0 or 4
```

You can define your own functions with [`fn`](https://clojuredocs.org/clojure.core/fn). `defn <name> ...` is equivalent to `def <name> fn ...`.

```clj
(defn square [x]
  (* x x))

(square 5) ; 25

(let [cube (fn [x] (* x x x))]
  (cube 2)) ; 8
```

Do note that some functions are actually "macros", and cannot be passed around as such.

Sometimes, evaluating something has side effects. In fact, if you wish to perform any function, your functions will have to have side effects.

A simple example of this is [`println`](https://clojuredocs.org/clojure.core/println),
which will print some text to stdout (standard output). This will be `latest.log`, or the server console, if you are playing Minecraft.

[`do`](https://clojuredocs.org/clojure.core/do) is a special form that evaluates all its parameters, then returns the last value.
Note that `fn` and `let` also do the same.

```clj
(if (< 0.5 (rand))
    (do (println "Rand was greater than 0.5!")
        1)
    (do (println "Rand was less than 0.5!")
        0))
```

[**Java interop**](https://clojure.org/reference/java_interop)

Clojure, like Java, runs on the JVM. Clojure is able to access and work with Java objects.
It's even possible to write a mod in Clojure, if you so wish, but that is beside the point.

See the [official reference](https://clojure.org/reference/java_interop) for how this works.

---

When working with Tetraits, the easiest way to see what methods and members are available is with an
IDE. My personal choice is [IntelliJ IDEA](https://www.jetbrains.com/idea/), with the [Clojure-Kit](https://plugins.jetbrains.com/plugin/8636-clojure-kit) plugin, but you may find success with a number of different IDEs. Clone or download this repository, then open the folder in your IDE.
Import it as a Gradle project, and after a bit of time, all the (mapped) Minecraft classes will become available, letting you see what classes there are, and what they do.

It is encouraged that you look at other mods (a lot of them are open source) when you're trying to implement some kind of functionality.

Be careful, however. Minecraft is obfuscated, and the names of Minecraft objects will be different at runtime than when in the dev env.
It is encouraged that you use the helpers found in the [`TetraitsAPI`](https://github.com/eutropius225/Tetraits/tree/master/src/main/java/TetraitsAPI) package. If you find something is lacking, feel free to make an issue or a pull request.

If you're looking for examples in this context, look no further than [the scripts within these folders](https://github.com/eutropius225/Tetraits/tree/master/src/main/resources/tetraits/builtin), which will be copied to a `tetraits` folder in your game directory when first run.

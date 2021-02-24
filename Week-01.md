### Goal of the Week:

Word of the week: **scope**

1. Get Eclipse up and running (Install Java JDK)
2. Revise COMP1000 material (variables, loops, functions, arrays)
3. Resources
    - Workshop material: https://github.com/gaurav1780/comp1010practicalClassMaterial
    - Lecture notes: https://software-technology.herokuapp.com/programming/transition_to_java.html
    - COMP1000 revision: https://github.com/comp1010mq/comp1000_to_comp1010_transition_workshops

### Your First Java Program

Once Eclipse is installed, you can create a new project by choosing
```
File -> New ->  Java Project
```
Give it any name you want, click `Finish`, but when a new window pops us asking you to create
a module, click on **Don't Create**. Once the project is created, right-click on it, then choose
`New -> Class`. Give it a name, e.g. Test, and you should open an editor window with 
```
public class Test {
  public static void main(String[] args){
    System.out.println("Hello World!");
  }
}
```

At this point, you don't know what `public`, `class`, `static` and maybe `void` are, but we'll go through
them in the coming weeks. You are going to spend a couple of weeks on introduction to classes, and then the
rest of the semester is basically about you using classes. 

All you need to know for now is that if you want to write a code, you have to put inside the main
function (that's the whole `public static void main(String[] args`), you can write whatever you want
between the two curly brackets, and it will be executed when you run the program.

If you want to write another function, then you need to start with `public static` as well, e.g.

```
public class Test {
  public static void main(String[] args){
    anotherFunction(5);
    System.out.println("Hello World!");
  }

  public static void anotherFunction(int input){
    System.out.println(input);
  }
}
```

### Compilation

Hopefully you have heard the word 'compile' or 'compiling' when it comes to computer programming. 
It is the process where your (mostly) English code is translated to a machine language that looks
more like
```
0101000101001001000010100100000000010100010010100100000010010011110010
1100010101010001010000100000000000000000110000000000000111111001001001
```
i.e. it is something that we cannot understand. The file containing the code that you write is what we call
the **source code**. The compilation process creates **another** file which is a translation of your 
code, which we call the **executable** (or the binary). This process is hidden from you in Eclipse, so
you don't have to worry about it in COMP1010, but it's good to understand what's going on in the background.
Gaurav gave a short demonstration of this during the lecture in the first week, so go check out the recording
if you want to find out more.

Again, the most important takeaway here is that, you must understand that there are going to be (at least) two files:
one that you write yourself (the source code) and one that the compiler creates, to be run later (the executable). 

### Coding Exercises

In this unit, you are expected to code, and learning how to code is like learning a new language,
so the best way to learn coding is by doing it, a lot. 
The practice package should give you plenty of exercise, but if you want something quicker (no need for
Eclipse or the like), you can also go to [http://codingbat.com/java.](http://codingbat.com/java)

At this point, your focus is to familiarise yourself with coding again (after weeks of not doing anything). 
You need to revise conditionals (if/else), loops, functions and arrays again, and actually be good at it,
because we assume that you have done all these in COMP1000.

### Variables

In COMP1000, one of the first thing you were taught is variables, because I imagine you can't
do much programming without having variables. You were taught that variables have *types*, 
for example, to declare an integer, you can write
```
int i = 5;
```
Here `i` is the variable name, `int` is the type, and we assign it the value 5. Easy stuff, right?
Well, let's try to do the things that they tell you not to do. If I just write
```
int i;
```
what is the value of `i`? If I just print it out, what happens?

Java is nice enough to warn you from using a variable before you initialise it. It will even assign
a default value when you declare a variable (e.g. 0 for integers, 0.0 for floats), which may make you
wonder: why does Java do this when you can't use an uninitialised variable anyway?

Here is another question: let's say that you assign 5 into `i` as before. Is it possible for you
to set `i` to nothing? What is nothing anyway?

### The `=` sign

Still related to variables, we know that we use the `=` sign to assign values to variables. 
One thing you have to keep in mind is that `=` is done last, so when you see
```
int i = 7 * 3 + 5 / 2;
```
you can be sure that everything to the right of `=` will be performed first and then the end result will
be placed in `i`. It may sound obvious, but it can get a bit tricky, as Gaurav pointed out in the
weekly task:
```
float f = 7/2;
```
is NOT going to give you `f == 3.5`, why? Because everything on the right of the `=` sign will be performed
first, as integers, and `7/2` is `3`. We therefore assign `3` to `f`, not `3.5`. 

It can get a bit more tricky with more advanced notations like `+=` and `*=`. Hopefully you have seen them before:
```
i += 5;
```
is equivalent to
```
i = i + 1;
```
(ditto for `*=`, `-=`, and `/=`). I personally don't like using them. Anyway, imagine seeing something like
```
i += 5 * 7;
```
Do you know what the result will be? What about
```
i *= 5 + 7;
```

### Scope

Finally, here is something that a lot of students seem to struggle with when they first start programming.
Variables have a 'lifespan' (so to speak). They only exist within two curly brackets (`{` and `}`). 
If you have two functions:
```
public static void f1(){
   int i;
}
```
and 
``` 
public static void f2(){
   int i;
}
```
then the two `i` in those two different functions are different to each other. Why? Because they live in different
scopes (different curly brackets). You can even try writing this code:
```
public static void main(String args[]){
  int i = 5;
  { 
     int j = 5;
  }
  System.out.println(i+j);
}
```
and Java will complain that it doesn't know what `j` is. 

Here is a simple example that a lot of students get wrong:
```
public class Test{

  public static void main(String[] args){
    int i = 1;
    change(i);
    System.out.println(i);
  }

  public static void change(int i){
    i = 10;
  }
}
```
If you run the code, do you think you will get a 1 or a 10 as the output? Can you explain why?

You should see 1 on the screen, because there are TWO different variables, both called `i`, but they live
in different scopes. One is in the `main` function scope and the other in the `change` function scope. 
You see, when we call the `change` function, it actually creates a new integer variable called `i`. This is
the `i` that we change to 10, not the one in the `main` scope.

Now, with arrays, things may be a bit different:
```
public class Test{

  public static void main(String[] args){
    int a = {1,2,3,4,5};
    change(a);
    System.out.println(a[0]);
  }

  public static void change(int[] a){
    a[0] = 10;
  }
}
```
Give this a run and see what happens. We'll go through this next week.
### Goal of the Week:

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

### Compilation

Hopefully you have heard the word 'compile' or 'compiling' when it comes to computer programming. 
It is the process where your (mostly) English code is translated to a machine language that looks
more like
```
0101000101001001000010100100000000010100010010100100000010010011110010
1100010101010001010000100000000000000000110000000000000111111001001001
```
i.e. it is something that we cannot understand. The file containing the code that you write is what we call
the **source code**. The compilation process creates a **new** file which is a translation of your 
code, which we call the **executable** (or the binary). This process is hidden from you in Eclipse, so
you don't have to worry about it in COMP1010, but it's good to understand what's going on in the background.

### Coding Exercises

In this unit, you are expected to code, and learning how to code is like learning a new language,
so the best way to learn coding is by doing it, a lot. 
The practice package should give you plenty of exercise, but if you want something quicker (no need for
Eclipse or the like), you can also go to [http://codingbat.com/java.](http://codingbat.com/java)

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





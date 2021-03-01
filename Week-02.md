### Goal of the Week:

Word of the week: **reference**

1. Write a new Java program from scratch
2. Understand how arrays work in Java
3. Resources
    - Workshop material: https://github.com/gaurav1780/comp1010practicalClassMaterial
    - Lecture notes: https://software-technology.herokuapp.com/programming/transition_to_java.html
    - COMP1000 revision: https://github.com/comp1010mq/comp1000_to_comp1010_transition_workshops

### Arrays

Following from where we left off last week, let's discuss the following code in class:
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

We'll spend some time playing around with arrays, until hopefully you get used to the idea of
references. Hopefully you remember from last week that whenever we declare a variable, Java
will only make one 'box' for it. 

We'll also talk about primitive data types and non-primitive data types. 

### Understanding Java program

We'll discuss what `public static void main(String[] args)` really mean, with examples. 

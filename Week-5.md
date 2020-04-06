Here is a summary of what I discussed during the workshop, assuming I had time to do so. If not, then this may not make too much sense, but you can always ask me about it on the discussion forum.

Please note that the most important thing for you to do is to follow the lectures provided by Gaurav, because he would definitely have covered these materials. I am only repeating them, and in doing so, I won't be repeating the basics principle. These materials are here to hopefully reinforce what you already know.

As an aside, I enjoyed playing computer games in the past, in particular with RPG games. If you have experience with these kind of games, you know you can have different classes to choose from and then make a character of that class. Conceptually, that is how I see classes. I am an object of that class. I may be a rogue, or a paladin, or wizard. All rogues can do similar things, so can all paladins, they all have something in common within a class, but all characters made of that class are different. If you have played computer games, then you should understand what classes are already.

### Why classes?

Do you actually need classes to code something? If you don't, then why do we bother with classes? In order to appreciate classes, you have to understand why we use it, otherwise, it will never make sense. 

At the very basic level, you can think of classes as a way to group variables together, often because they represent an object in real life, e.g. a rectangle, a circle, a triangle. Later on they decided that maybe it's a good idea to also group together functions that should only work for these objects.

Examples:
```
public class LifeWithoutClasses {

	public static void main(String[] args) {
	
		// rectangle
		double length = 10;
		double width = 20;
		
		// triangle
		double base = 10;
		double height = 20;
		
		// cube 
		// I can't use width, length, height as names?
	}
	
	public static double computeAreaRectangle(double length, double width) {
		return length * width;
	}
	
	public static double computeAreaTriangle(double base, double height) {
		return 0.5 * base * height;
	}	
}
```

```
public class LifeWithClasses {

	public static void main(String[] args) {
		
		Rectangle a = new Rectangle(3,7);
		Rectangle b = new Rectangle(4,8);
		
		Cube c = new Cube(1,2,3);
	
		Triangle d = new Triangle(10,5);
	}
}
```

Real life example: Javascript code (on http://www.smh.com.au):
```
h = document.getElementsByTagName('h3')
h[0].innerText

h[0].getElementsByTagName('a')
document.URL
```

Here are some advantages of using classes, which will not be obvious to you in your early career:
1. Easier to find mistakes (because your code is separate into smaller components)
2. You can hide code, or even variables
3. You can reuse code (at least you can reuse variable and function names)

### Object or instance?

Gaurav should be disciplined enough to always use the word **instance** instead of **object**. 
One question you should ask is, if Java is an Object Oriented Programming Language (hopefully that is not
news to you), then why are they using 'instance' instead of 'object'?

In the general scheme of things, they don't matter that much unless you're into computer philosophy. 
To me **objects** and **instances** are the same thing, however, for COMP1010, you have to use and understand
what an instance is (instance of a class, instance variables). 

Another lingo you need to know is **methods** as opposed to **functions**. Again, these two are pretty much 
the same, although the term method is often used to describe a function of a class. 
You may also come across the term **attribute** later on, which roughly means the variable of a class. 

### Constructors 

To create an object, you must provide a method that tells you how to create that object. If you do not
provide this method, then Java will just construct an empty constructor for you. The basic example should be
enough, e.g. for a Rectangle class, we have a **parameterised constructor**:
```
 public Rectangle(int w, int h){
   width = Math.abs(w);
   height = Math.abs(h);
 }
```
You can also create a default constructor, that is, a constructor with no parameter:
```
 public Rectangle(){
   // umm, what should I do???
 }
```

One feature in Java is that, if you only declare a parameterised constructor, then you will not be able to
create an object without giving it the parameters. Basically, you are telling Java, if anyone wants to make
an object of this class, then they better give me some parameters, or else just ignore them. 
Java won't magically make a default constructor for you.

You can also have different constructors with different parameters, e.g.
```
  public Rectangle(int side) {
    width = Math.abs(side);
    height = Math.abs(side);
  }
```

### Getters and Setters

I'm not going to talk about these, but you should know what they are, and why they are used (go see the lectures!)

### References

I have also discussed references in depth for a couple of weeks now (remember how I mention that arrays are just
references). Every object of a class behaves similar to an array, in that, you store the value of the reference (the address, the location, etc) in the variable, and NOT the actual object. 

So, you should never write something like
```
  Rectangle a = new Rectangle(3,3);
  Rectangle b = new Rectangle(3,3);

  System.out.println(a == b);
```

### Question 4 (discussed in class)

Question 4 is probably one of the most important question for this week. Please give it a go. You can find
the answer in the lecture notes. You need to understand the difference between **calling object** and 
**parameter object** (and if you're feeling snarky, go ask Gaurav, why aren't they called 'calling instance' and
'parameter instance').

### Question 7 (discussed in class)

Question 7 is also important. Please understand that you have an array of references.

## More advanced topics:

### The keyword `this`

Hopefully by now you can treat any class you have defined as just another type in Java, so you can treat any **instance of a class** as just a **variable of a type**. The keyword **this** is a bit tricky. One way 
for you to understand is, the word **this** is used to refer to oneself within the class. 

I mean, if you're inside another class, and use a rectangle, for example, then you can do
```
  Rectangle a = new Rectangle(a,b);
  a.computeArea();
  a.length;
  a.width;
```
You are using the variable a to refer to that rectangle. 

However, if you're actually the object of the Rectangle class, you have access to the whole code. So, how
do you refer to yourself? This is the use for the keyword **this**, and you can see it being used in Question 4.

Here is an advanced use of this:
```
  public Rectangle(int side) {
    this(side,side);  
  }
```
I will discuss this in class.

### Passing instances of a class between methods

Something we can discuss if there is time. 


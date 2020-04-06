Here is a summary of what I discussed during the workshop, assuming I had time to do so. If not, then this may not make too much sense, but you can always ask me about it on the discussion forum.

Please note that the most important thing for you to do is to follow the lectures provided by Gaurav, because he would definitely have covered these materials. I am only repeating them, and in doing so, I won't be repeating the basics principle. These materials are here to hopefully reinforce what you already know.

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

 



### Object or instance?




### Constructors




### The keyword `this`

Hopefully by now you can treat any class you have defined as just another type in Java, so you can treat any **instance of a class** as just a **variable of a type**.
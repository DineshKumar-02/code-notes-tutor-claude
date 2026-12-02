Java is a strongly typed, object-oriented language.
Code compiles to bytecode and runs on the JVM.
It is widely used for backend and Android development.
public class Main {
public static void main(String[] args) {
System.out.println("Hello Java");
}
}
Java statements end with semicolons.
Code blocks use curly braces.
Every executable program needs a main method.
int age = 21;
System.out.println(age);
Variables store values.
Declare a type before the name.
Values can change unless declared final.
Java Study Notes
Java Introduction
Core idea
Example
Java Syntax
Core idea
Example
Java Variables
Core idea
int score = 90;
String name = "Arun";
Primitive types store simple values.
Common types: int, double, boolean, char.
Reference types store objects.
int age = 21;
double price = 99.5;
boolean isActive = true;
Casting converts one type to another.
Widening conversion is automatic.
Narrowing conversion needs explicit casting.
int number = (int) 9.8;
Arithmetic operators calculate values.
Comparison operators return boolean results.
Logical operators combine conditions.
Example
Java Data Types
Core idea
Example
Java Type Casting
Core idea
Example
Java Operators
Core idea
int remainder = 10 % 3;
boolean valid = age >= 18 && hasID;
Strings store text.
Strings are immutable.
Use String methods for text operations.
String name = "Dinesh";
System.out.println(name.toUpperCase());
Boolean stores true or false.
It controls conditions and loops.
Use meaningful variable names.
boolean isLoggedIn = false;
if runs code when a condition is true.
else if checks another condition.
else runs when no condition matches.
Example
Java Strings
Core idea
Example
Java Booleans
Core idea
Example
Java If Else
Core idea
if (score >= 90) {
System.out.println("Excellent");
} else if (score >= 50) {
System.out.println("Pass");
} else {
System.out.println("Fail");
}
switch compares one value with multiple cases.
Use break to prevent fall-through.
Modern Java supports arrow syntax.
switch (day) {
case 1 -> System.out.println("Monday");
default -> System.out.println("Other day");
}
Loops repeat code.
for is best for known counts.
while runs while a condition is true.
for (int i = 1; i <= 5; i++) {
System.out.println(i);
}
Example
Java Switch
Core idea
Example
Java Loops
Core idea
Example
Java Arrays
Arrays store multiple values of the same type.
Index starts at 0.
Array size is fixed after creation.
int[] marks = {80, 90, 70};
System.out.println(marks[0]);
Methods group reusable code.
Parameters accept inputs.
return sends a value back.
static int add(int a, int b) {
return a + b;
}
Overloading uses the same method name with different parameters.
The compiler selects the matching version.
Return type alone is not enough.
static int add(int a, int b) { return a + b; }
static double add(double a, double b) { return a + b; }
Core idea
Example
Java Methods
Core idea
Example
Java Method Overloading
Core idea
Example
Recursion is a method calling itself.
Every recursion needs a base case.
Without a base case, it causes infinite calls.
static int factorial(int n) {
if (n <= 1) return 1;
return n * factorial(n - 1);
}
OOP organizes code around objects.
Core principles: encapsulation, inheritance, polymorphism, abstraction.
Classes are blueprints; objects are instances.
class Student {
String name;
}
A class defines properties and behavior.
An object is created with new.
Fields hold object data.
class Student {
String name;
}
Java Recursion
Core idea
Example
Java OOP
Core idea
Example
Java Classes and Objects
Core idea
Example
Student s = new Student();
s.name = "Arun";
Constructors initialize objects.
They share the class name.
Java provides a default constructor when needed.
class Student {
String name;
Student(String name) {
this.name = name;
}
}
Encapsulation hides internal data.
Use private fields and public getters/setters.
It protects object state.
class Student {
private int marks;
public int getMarks() {
return marks;
}
}
Java Constructors
Core idea
Example
Java Encapsulation
Core idea
Example
Java Inheritance
Inheritance lets a class reuse another class.
Use extends for inheritance.
Child classes can override methods.
class Animal {
void speak() {
System.out.println("Sound");
}
}
class Dog extends Animal {
@Override
void speak() {
System.out.println("Bark");
}
}
Polymorphism lets one interface have many forms.
Method overriding is runtime polymorphism.
Method overloading is compile-time polymorphism.
Animal animal = new Dog();
animal.speak();
Abstraction hides implementation details.
Abstract classes cannot be instantiated.
They define required behavior for subclasses.
Core idea
Example
Java Polymorphism
Core idea
Example
Java Abstraction
Core idea
abstract class Shape {
abstract double area();
}
Interfaces define a contract.
Classes implement interfaces with implements.
They support multiple inheritance of type.
interface Drawable {
void draw();
}
class Circle implements Drawable {
public void draw() {
System.out.println("Circle");
}
}
Exceptions handle runtime errors.
try contains risky code.
catch handles the error.
finally always runs.
try {
int result = 10 / 0;
} catch (ArithmeticException e) {
System.out.println("Cannot divide by zero");
}
Example
Java Interfaces
Core idea
Example
Java Exceptions
Core idea
Example
Files store persistent data.
Use FileWriter to write and BufferedReader to read.
Close resources using try-with-resources.
try (FileWriter writer = new FileWriter("notes.txt")) {
writer.write("Hello");
}
Collections store and manage groups of objects.
List keeps order and allows duplicates.
Set prevents duplicates.
Map stores key-value pairs.
List<String> names = new ArrayList<>();
names.add("Arun");
ArrayList is a resizable array.
It keeps insertion order.
Random access is fast.
ArrayList<String> items = new ArrayList<>();
items.add("Java");
Java File Handling
Core idea
Example
Java Collections
Core idea
Example
Java ArrayList
Core idea
Example
HashMap stores key-value pairs.
Keys must be unique.
Lookup is generally fast.
HashMap<String, Integer> scores = new HashMap<>();
scores.put("Arun", 90);
Generics add type safety.
Use angle brackets for type parameters.
They reduce casting errors.
List<String> names = new ArrayList<>();
Threads run code concurrently.
Extend Thread or implement Runnable.
Coordinate shared data carefully.
Thread task = new Thread(() -> System.out.println("Running"));
task.start();
Java HashMap
Core idea
Example
Java Generics
Core idea
Example
Java Threads
Core idea
Example
Lambdas are short anonymous functions.
They work with functional interfaces.
Useful for collections and callbacks.
Runnable task = () -> System.out.println("Hello");
Optional represents a value that may be absent.
It helps avoid null-pointer issues.
Use isPresent(), orElse(), and ifPresent().
Optional<String> name = Optional.of("Arun");
name.ifPresent(System.out::println);
Java Lambda
Core idea
Example
Java Optional
Core idea
Example
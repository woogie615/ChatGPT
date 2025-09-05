What is a class in JavaScript?
In JavaScript, a class is a blueprint for creating objects with shared properties and methods. Classes help organize and structure code, especially in object-oriented programming.
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hello, my name is ${this.name}`);
  }
}
Explanation:

class Person – defines a new class named Person.

constructor(name, age) – a special method called automatically when a new object is created from the class.

this.name and this.age – assign the values to the instance.

greet() – a method that will be available to all instances of Person.
const person1 = new Person("Alice", 30);
person1.greet(); // Output: Hello, my name is Alice
Key Points:

Classes are syntactic sugar over JavaScript’s existing prototype-based inheritance.

You can use extends to create subclasses and super() to call the parent class constructor.
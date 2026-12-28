* #### **Inheritance Code**

**// Parent class**

**class Instructor {**

&#x20;   **String name = "Sejal Kalekar";**



&#x20;   **void teach() {**

&#x20;       **System.out.println(name + " teaches students.");**

&#x20;   **}**

**}**



**// Child class inherits Instructor**

**class JavaInstructor extends Instructor {**



&#x20;   **void teachJava() {**

&#x20;       **System.out.println(name + " teaches Java programming.");**

&#x20;   **}**

**}**



**// Main class**

**public class Main {**

&#x20;   **public static void main(String\[] args) {**



&#x20;       **JavaInstructor instructor = new JavaInstructor();**



&#x20;       **instructor.teach();**

&#x20;       **instructor.teachJava();**

&#x20;   **}**

**}**





* #### **Polimosphism Code**

class Animal {



&#x20;   void sound() {

&#x20;       System.out.println("Animal makes a sound");

&#x20;   }

}



class Dog extends Animal {



&#x20;   @Override

&#x20;   void sound() {

&#x20;       System.out.println("Dog barks");

&#x20;   }

}



class Cat extends Animal {



&#x20;   @Override

&#x20;   void sound() {

&#x20;       System.out.println("Cat meows");

&#x20;   }

}



public class Main {

&#x20;   public static void main(String\[] args) {



&#x20;       Animal animal1 = new Dog();

&#x20;       Animal animal2 = new Cat();



&#x20;       animal1.sound();

&#x20;       animal2.sound();

&#x20;   }

}





* #### **contructor Code**

class Instructor {

&#x20;   String name;

&#x20;   String subject;



&#x20;   // Constructor

&#x20;   Instructor(String instructorName, String instructorSubject) {

&#x20;       name = instructorName;

&#x20;       subject = instructorSubject;

&#x20;   }



&#x20;   void displayDetails() {

&#x20;       System.out.println("Instructor Name: " + name);

&#x20;       System.out.println("Subject: " + subject);

&#x20;   }



&#x20;   public static void main(String\[] args) {

&#x20;       Instructor instructor =

&#x20;           new Instructor("Sejal Kalekar", "Java");



&#x20;       instructor.displayDetails();

&#x20;   }

}



* #### **Instance Method**

class Student {



&#x20;   void displayMessage() {

&#x20;       System.out.println("This is an instance method.");

&#x20;   }



&#x20;   public static void main(String\[] args) {

&#x20;       Student student = new Student();



&#x20;       student.displayMessage();

&#x20;   }

}



* #### **Static Method**

class Calculator {



&#x20;   static void addNumbers() {

&#x20;       int a = 10;

&#x20;       int b = 20;

&#x20;       int sum = a + b;



&#x20;       System.out.println("Sum: " + sum);

&#x20;   }



&#x20;   public static void main(String\[] args) {

&#x20;       Calculator.addNumbers();

&#x20;   }

}


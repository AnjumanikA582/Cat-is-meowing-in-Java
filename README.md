# Cat-is-meowing-in-Java
public class Cat {

    // properties (attributes)
    
    String name;
    int age;
    String color;

    //Constructor
    Cat(String name, int age, String color) {
        this.name = name;
        this.age = age;
        this.color = color;
    }

    //Method(Behaviour)
    public void meow(){
        System.out.println(name+ "says: Meow meow!");

    }
    public void eat() {
        System.out.println(name + " is eating.");
    }

    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Color: " + color);
    }

    // Main method
    public static void main(String[] args) {
        Cat myCat = new Cat("Jebu", 2, "White");

        myCat.displayInfo();
        myCat.meow();
        myCat.eat();
    }
}

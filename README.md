# 🧠# 🧠 BasicInheritancePractice, Method Overriding & Employee Payroll System

## 📘 Tujuan Pembelajaran
Latihan ini bertujuan untuk memahami konsep dasar:
- **Inheritance (Pewarisan)**
- **Method Overriding**
- **Polymorphism**
- Penerapannya dalam **Employee Payroll System** berbasis OOP.

---

## 🔹 1. Basic Inheritance Practice

### 💡 Konsep
**Inheritance** adalah mekanisme di mana sebuah kelas (subclass/child) dapat mewarisi atribut dan metode dari kelas lain (superclass/parent).

Tujuannya:
- Menghindari duplikasi kode.
- Meningkatkan efisiensi dan keterbacaan.
- Mempermudah pengembangan sistem besar.

### 📄 Contoh Kode
```java
// Superclass
class Employee {
    String name;
    double salary;

    void showInfo() {
        System.out.println("Name: " + name);
        System.out.println("Salary: " + salary);
    }
}

// Subclass
class Manager extends Employee {
    double bonus;

    void showManagerInfo() {
        showInfo();
        System.out.println("Bonus: " + bonus);
    }
}
 BasicInheritancePractice, Method Overriding & Employee Payroll System

## 📘 Tujuan Pembelajaran
Latihan ini bertujuan untuk memahami konsep dasar:
- **Inheritance (Pewarisan)**
- **Method Overriding**
- **Polymorphism**
- Penerapannya dalam **Employee Payroll System** berbasis OOP.

---

## 🔹 1. Basic Inheritance Practice

### 💡 Konsep
**Inheritance** adalah mekanisme di mana sebuah kelas (subclass/child) dapat mewarisi atribut dan metode dari kelas lain (superclass/parent).

Tujuannya:
- Menghindari duplikasi kode.
- Meningkatkan efisiensi dan keterbacaan.
- Mempermudah pengembangan sistem besar.

### 📄 Contoh Kode
```java
// Superclass
class Employee {
    String name;
    double salary;

    void showInfo() {
        System.out.println("Name: " + name);
        System.out.println("Salary: " + salary);
    }
}

// Subclass
class Manager extends Employee {
    double bonus;

    void showManagerInfo() {
        showInfo();
        System.out.println("Bonus: " + bonus);
    }
}

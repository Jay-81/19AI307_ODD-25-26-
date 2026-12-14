# Ex.No:5(C) FILE HANDLING USING JAVA

## QUESTION:
Write a Java program to perform **file handling operations** and count the number of words in a file.


## AIM:
To write a Java program to demonstrate **file handling using FileWriter and BufferedReader** and count the number of words in a file.
# Ex.No:5(D) THREAD PRIORITY

## QUESTION:
Write a Java program to implement a extending thread class

## AIM:
To write a Java program that demonstrates multithreading by creating a user-defined thread class that extends Thread and executes its own run() method.

## ALGORITHM :
1. Create a class MyThread that extends the Thread class.

2. Override the run() method to print numbers from 1 to 5.

3. In the main() method: Print a message indicating the main thread execution.

4. Create an instance of MyThread.

5. Call the start() method to begin execution in a separate thread.

6. Allow the thread to run independently from the main thread.





## PROGRAM:
 ```
/*
Program to implement a Thread Priority Concept using Java
## Developed by :SAIPRASATH P
## RegisterNumber: 212224230238
*/
```

## SOURCE CODE:
```
public class MyThread extends Thread {
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Thread: " + i);
        }
       
    }

    public static void main(String[] args) {
        System.out.println("Main thread finished");
        MyThread t = new MyThread();
        t.start();
    }
}
```


## OUTPUT:
<img width="612" height="355" alt="image" src="https://github.com/user-attachments/assets/b583e00e-99ec-4ea3-b48f-e1305b42e783" />



## RESULT:
Therefore the program successfully creates a separate thread by extending Thread and executes the overridden run() method.






## ALGORITHM :
1. Start the program.  
2. Import the necessary packages `java.io` and `java.util`.  
3. Create a class `Main`.  
4. Inside the `main()` method create a `Scanner` object.  
5. Read a string input from the user.  
6. Create a `FileWriter` object and write the input into a file (`sample.txt`).  
7. Close the file after writing.  
8. Open the file using `FileReader` and wrap it with `BufferedReader`.  
9. Initialize a variable `count` to 0.  
10. Read the file line by line using `readLine()`.  
11. Split each line into words using `split(" ")`.  
12. Count the number of words and store in `count`.  
13. Close the file after reading.  
14. Display the total number of words.  
15. Stop the program.


## PROGRAM:

```java
/*
Program to implement File Handling using Java
## Developed by : JAYANI K
## RegisterNumber: 212224040134
*/

import java.io.*;
import java.util.Scanner;

public class Main{
    public static void main(String[] args) throws Exception{

        Scanner sc = new Scanner(System.in);

        String text = sc.nextLine();
        
        FileWriter fw = new FileWriter("sample.txt");
        fw.write(text);
        fw.close();
        
        BufferedReader br = new BufferedReader(new FileReader("sample.txt"));

        int count = 0;
        
        while((text = br.readLine()) != null){
            String[] words = text.split(" ");
            count += words.length;
        }
        
        br.close();
        
        System.out.println("Number of words in the file: " + count);
    }
}
```


## SOURCE CODE:

Compile the program using

```
javac Main.java
```

Run the program using

```
java Main
```

---

## OUTPUT:

<img width="947" height="229" alt="image" src="https://github.com/user-attachments/assets/0d385bd9-50d5-495d-8614-7cc7159f88c1" />


---

## RESULT:

Thus, the Java program to demonstrate **file handling and word count using FileWriter and BufferedReader** was executed successfully and the output was verified.

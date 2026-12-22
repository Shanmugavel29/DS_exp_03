# DATA STRUCTURES PRACTICAL – EXPERIMENT 3
**Student Name:** SHANMUGAVEL RM  
**Register Number:** 212222230142  
**Experiment Date:** 20/11/2026

## TITLE: IMPLEMENTATION OF LINEAR QUEUE USING ARRAY

## AIM
To implement a linear queue using an array and perform enqueue, dequeue and display operations.

## SOFTWARE REQUIRED
- Java Development Kit (JDK)
- Java IDE or text editor (Eclipse, IntelliJ IDEA, VS Code or Notepad)
- Command Prompt / Terminal

## PROCEDURE
1. Create an array and initialize front and rear to -1.
2. Implement enqueue() to insert an element at the rear.
3. Implement dequeue() to remove an element from the front.
4. Implement display() to show elements from front to rear.
5. Check overflow and underflow, then compile and run.

## PROGRAM
```java
class LinearQueue {
    private int[] queue;
    private int front = -1, rear = -1;

    LinearQueue(int size) { queue = new int[size]; }

    void enqueue(int value) {
        if (rear == queue.length - 1) {
            System.out.println("Queue Overflow");
            return;
        }
        if (front == -1) front = 0;
        queue[++rear] = value;
        System.out.println("Enqueue: " + value);
    }

    int dequeue() {
        if (front == -1) {
            System.out.println("Queue Underflow");
            return -1;
        }
        int value = queue[front++];
        if (front > rear) front = rear = -1;
        return value;
    }

    void display() {
        if (front == -1) { System.out.println("Queue is empty"); return; }
        System.out.println("Queue elements (front to rear):");
        for (int i = front; i <= rear; i++) System.out.print(queue[i] + " ");
        System.out.println();
    }

    public static void main(String[] args) {
        LinearQueue q = new LinearQueue(5);
        System.out.println("===== LINEAR QUEUE USING ARRAY =====");
        q.enqueue(10); q.enqueue(20); q.enqueue(30);
        q.display();
        System.out.println("Dequeued element: " + q.dequeue());
        q.display();
        System.out.println("Front element: " + q.queue[q.front]);
    }
}
```

## OUTPUT
<img width="1280" height="382" alt="exp3-queue" src="https://github.com/user-attachments/assets/f7e7cc63-31e3-4736-83f1-c2a55d010edd" />


## RESULT
Thus, the Java program to implement a linear queue using an array and perform enqueue, dequeue and display operations was written and executed successfully.

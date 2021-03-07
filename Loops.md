## For Loop

- A for statement should have the following form:

```java
for (initialization; condition; update) {
    statements;
}  
```

- An empty for statement (one in which all the work is done in the initialization, condition, and update clauses) should have the following form:

```java
for (initialization; condition; update);
```

When using the comma operator in the initialization or update clause of a for statement, avoid the complexity of using more than three variables. If needed, use separate statements before the for loop (for the initialization clause) or at the end of the loop (for the update clause).



## While Loop

- A while statement should have the following form:

```java
while (condition) {
    statements;
}
```

- An empty while statement should have the following form:

```java
while (condition);
```

## Do While Loop

- A do-while statement should have the following form:

```java
do {
    statements;
} while (condition);
```

## try-catch Statements

- A try-catch statement should have the following format:

```java
try {
    statements;
} catch (ExceptionClass e) {
     statements;
}
```

- A try-catch statement may also be followed by finally, which executes regardless of whether or not the try block has completed successfully.

```java
try {
    statements;
} catch (ExceptionClass e) {
    statements;
} finally {
    statements;
}
```









































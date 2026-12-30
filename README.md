# Voting Eligibility Checker

A beginner-friendly C program that asks for your age and tells you whether you can vote.

## How It Works

- If the age is **18 or above**, it prints `You can vote!`
- Otherwise, it prints `You are too young to vote.`

## Concepts Used

- `printf()` and `scanf()` for output and input
- `if-else` conditional statement
- Relational operator `>=`
- `getchar()` to keep the console window open until you press Enter

## How to Run

You need a C compiler such as GCC. Save the code as `voting_eligibility.c`, then compile it:

```bash
gcc voting_eligibility.c -o voting_eligibility
```

Run it on Linux or macOS:

```bash
./voting_eligibility
```

Run it on Windows (Command Prompt):

```bash
voting_eligibility.exe
```

## Sample Output

```
Enter your age: 20
You can vote!
```

```
Enter your age: 15
You are too young to vote.
```

## Limitations

The program does not validate input. Entering letters or a negative number will give unreliable or meaningless results.

## Author

Shivam Sharma

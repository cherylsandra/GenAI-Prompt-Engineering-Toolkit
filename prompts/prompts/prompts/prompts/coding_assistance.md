# AI Coding Assistance and Debugging Workflow

## Objective
To use Generative AI for identifying programming errors, explaining code and suggesting corrections.

## Prompt Template

Act as an experienced Python programming assistant.

**Context:**  
A beginner Python student is learning list operations.

**Task:**  
Identify and debug the error in the following code.

**Code:**

```python
numbers = [10, 20, 30]
print(numbers[3])
```

**Requirements:**
1. Identify the error.
2. Explain why it occurs.
3. Provide the corrected code.
4. Explain the correction in simple English.

**Output Format:**
1. Error
2. Explanation
3. Corrected Code

## Example Output

**Error:** IndexError: list index out of range.

**Explanation:** Python list indexing starts at 0. The list contains three elements, so valid indexes are 0, 1 and 2.

**Corrected Code:**

```python
numbers = [10, 20, 30]
print(numbers[2])
```

## Key Learning

Generative AI can help programmers identify errors, understand their causes and improve their coding skills. AI-generated corrections should always be tested before use.

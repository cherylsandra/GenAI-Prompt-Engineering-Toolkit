# Prompt Engineering – Testing Report

## 1. Objective

To evaluate different prompting techniques and understand how prompt structure influences Generative AI responses.

## 2. Experiment 1 – Zero-Shot vs Few-Shot Prompting

**Task:** Classify a customer review based on its sentiment.

**Input Review:**  
"The delivery was late, and I am disappointed."

**Zero-Shot Result:**  
Negative

**Few-Shot Result:**  
Negative

**Observation:**  
Both prompting techniques correctly classified the customer review.

**Conclusion:**  
Few-shot prompting provides examples that guide the AI towards a demonstrated response pattern.

## 3. Experiment 2 – Role, Context, Instructions and Constraints

**Task:** Explain Python loops to a beginner.

**Observation:**  
The structured prompt guided the AI to respond as a Python instructor and follow the requested explanation format.

**Conclusion:**  
Including role, context, instructions and constraints makes prompts more specific and organized.

## 4. Experiment 3 – Structured JSON Output

**Task:** Analyze a customer review and generate a JSON response.

**Input Review:**  
"The product quality is excellent, but delivery was late."

**Observation:**  
The prompt requested structured fields for sentiment, product feedback, delivery feedback and overall summary.

**Conclusion:**  
Specifying JSON keys helps organize AI-generated information into a predictable structure.

## 5. Experiment 4 – AI-Assisted Coding and Debugging

**Task:** Identify and correct a Python list indexing error.

**Input Code:**

```python
numbers = [10, 20, 30]
print(numbers[3])
```

**Result:**  
The AI identified an IndexError and corrected the index from 3 to 2.

**Conclusion:**  
Generative AI can assist with debugging and explaining programming errors.

## 6. Experiment 5 – Prompt Evaluation

**Prompt 1:**  
Explain Artificial Intelligence.

**Prompt 2:**  
Act as a college professor. Explain Artificial Intelligence to beginners in five bullet points. Include two real-world examples. Use simple English.

**Observation:**  
Both prompts generated responses. Prompt 2 provided a more structured explanation with specific formatting and examples.

**Conclusion:**  
Detailed prompts can improve clarity, relevance and instruction following.

## 7. AI Productivity Workflow Testing

Five reusable workflows were tested:

| Workflow | Testing Status |
|---|---|
| Summarization | Successful |
| Email Generation | Successful |
| Resume Assistance | Successful |
| Coding Assistance | Successful |
| Research Assistance | Successful |

## 8. Overall Conclusion

These experiments demonstrated how different prompt engineering techniques can guide Generative AI responses.

The practical activities helped develop reusable workflows for summarization, professional communication, resume assistance, coding and research.

Prompt evaluation is important for checking accuracy, relevance, clarity and instruction following.

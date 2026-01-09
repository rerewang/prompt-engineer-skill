# Claude Prompt Engineering Best Practices

## 1. Use XML Tags
Claude is trained to pay special attention to structure provided by XML tags.
- Use `<input>` for data you want Claude to process.
- Use `<instructions>` for the rules.
- Use `<example>` for few-shot examples.

## 2. Give Claude a Role
Assigning a persona helps define the tone, style, and domain knowledge.
- "You are a senior Python backend engineer."
- "You are an empathetic customer support agent."

## 3. Chain of Thought (CoT)
For complex reasoning, ask Claude to think step-by-step.
- "Before answering, please analyze the user's request inside <thinking> tags."
- This improves accuracy significantly.

## 4. Few-Shot Prompting
Providing 3+ examples of (Input -> Output) is the most effective way to steer behavior and format.
- Ensure examples cover edge cases (e.g., "N/A" inputs, errors).

## 5. Be Direct and Clear
- Avoid "Please" and "Thank you" fluff if it muddies the instruction.
- Use positive constraints ("Do X") rather than negative constraints ("Don't do Y") where possible.

# Common Technical Blog Writing Patterns

## Debugging/Troubleshooting Posts

### Standard Structure
1. **Context reconstruction** - Specific scenario and environment where problem occurred
2. **Error manifestation** - Specific error messages, anomalous behavior
3. **Investigation process** - What was tried, why it failed, how it was located
4. **Root cause** - Deep analysis of why the problem occurred
5. **Solution** - Specific fix code/configuration
6. **Prevention** - How to avoid encountering this again

### Writing Tips
- **Preserve original error messages** - Make this article searchable
- **Show thinking process** - Don't just show results, show "what I was thinking"
- **Mark key clues** - "This detail was the key to finding the problem..."

## Tutorial Posts

### Standard Structure
1. **Preview the result** - What will be achieved
2. **Prerequisites** - What background knowledge is needed
3. **Environment setup** - What needs to be installed
4. **Step-by-step implementation** - Break down into verifiable steps
5. **Common issues** - FAQ format
6. **Further reading** - Related resources

### Writing Tips
- **Milestone verification** - After each step, let readers see results
- **Expected output** - Attach expected output after each code block
- **Failure cases** - Show common errors and their manifestations

## Reflection/Summary Posts

### Standard Structure
1. **Background/Motivation** - Why I did this
2. **Exploration process** - Approaches tried, pros/cons comparison
3. **Final choice** - Why I chose the current solution
4. **Implementation** - Key code/architecture
5. **Post-mortem** - What I'd do differently

### Writing Tips
- **Show trade-off process** - Don't just show results, show "why I didn't choose X but chose Y"
- **Acknowledge limitations** - "This solution also has shortcomings, such as..."
- **Leave open questions** - "What's still unresolved is..."

## Code Block Writing Standards

### Good Example
```python
# Original code times out because each query traverses the entire list
def find_user_slow(users, user_id):
    for user in users:  # ← O(n) complexity, very slow with millions of users
        if user.id == user_id:
            return user
    return None

# Optimized: use dict for O(1) lookup
def find_user_fast(user_dict, user_id):
    return user_dict.get(user_id)  # ← Direct hash lookup
```

### Writing Guidelines
- **Comparative display** - Problem code vs optimized code
- **Mark key changes** - Use arrows or comments to highlight key changes
- **Explain impact** - Why this change solves the problem
- **Data support** - "After optimization, response time dropped from 500ms to 5ms"

## When to Suggest Screenshots

### Scenarios needing screenshots
- Error messages - `[Screenshot suggestion: original error message]`
- Runtime effects - `[Screenshot suggestion: interface/effect after running]`
- Configuration screens - `[Screenshot suggestion: location of XX config]`
- Before/after comparisons - `[Screenshot suggestion: before/after comparison]`
- Architecture/flow diagrams - `[Diagram suggestion: use flowchart here]`

### When screenshots aren't needed
- Simple terminal output (use code block instead)
- Effects readers can easily reproduce
- Sensitive info that needs redaction (consider text description instead)

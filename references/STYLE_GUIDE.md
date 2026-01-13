# Blog Style Guide

## Characteristics of Popular Medium/Zhihu Articles

### Title Patterns

**Problem-Based** - Directly address reader pain points
- "How I solved X with Y: The complete process"
- "After three days of debugging, I finally understood X"
- "What the official documentation didn't tell me about X"

**Number-Based** - Set clear expectations
- "5 steps to master X"
- "3 common misconceptions about X"
- "From zero to one: How I built X from scratch"

**Contrast-Based** - Create cognitive dissonance
- "Everyone says X is hard, but actually..."
- "Why I abandoned Y for X"

### Opening Patterns (First 100 words)

**Scenario Immersion**
```
Last week we encountered a strange issue in production: users reported
occasional 404 errors, but nothing appeared in the logs. After two days
of investigation, I discovered it was an edge case in the caching layer...
```

**Data/Results First**
```
With this optimization, our API response time dropped from 500ms to 50ms.
No code refactoring was needed—just adjusting database indexes. Here's
exactly how I did it...
```

**Question-Based**
```
Ever had code that works locally but fails in production? I spent a week
debugging this type of issue and developed a systematic approach...
```

### Ending Patterns

**Call to Action**
```
If you encounter similar issues, check X and Y first.
If that doesn't help, leave a comment with your specific scenario...
```

**Open Discussion**
```
This approach works well for our team, but I know there are alternatives.
If you have a better solution, let's discuss...
```

**Tease Next Article**
```
This covers the basics. In the next post, I'll share how to handle more
complex scenarios, like combining X with Y...
```

## Language Style Guidelines

### Common Issues in Technical Blogs

| Issue | Example | Fix |
|-------|---------|-----|
| Excessive English mixed in | "这个feature很core" | "这个功能是核心" |
| Translation tone | "Let's..." | Get straight to the point |
| Clichés | "As we all know..." | Delete, say it directly |
| Over-modesty | "笔者不才..." | Delete, express confidently |
| Punctuation chaos | Mixed Chinese/English | Use consistent punctuation (Chinese outside code) |

### Code-to-Explanation Ratio

- **Beginner articles**: 70% explanation, 30% code
- **Intermediate articles**: 50% explanation, 50% code
- **Deep analysis**: 60% explanation, 40% code

Core principle: Code serves the explanation. Don't write code just to show code.

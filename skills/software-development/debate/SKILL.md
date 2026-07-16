---
name: debate
description: "Enhance review process and combat bias/sycophancy by creating structured debates between sub-agents with different perspectives."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [debate, discussion, bias-reduction, critical-thinking, multi-agent, consensus]
    related_skills: [after-decision-review, requesting-code-review, systematic-debugging]
---

# Debate Skill

## Overview
This skill creates structured debates between multiple sub-agents to examine topics from different perspectives, reduce bias and sycophancy, and reach more robust conclusions. It limits the number of exchanges to prevent infinite conversations and incorporates mediator roles when appropriate.

## When to Use
- When reviewing complex decisions or implementations where bias might be present
- When seeking to challenge assumptions and explore alternative viewpoints
- When evaluating trade-offs between different approaches
- When you want to ensure decisions are based on thorough consideration of multiple angles
- As a supplement to other review processes (like after-decision-review)

**Skip for:**
- Simple factual queries with clear, unambiguous answers
- When time is extremely limited and rapid decision is needed
- When you have already thoroughly considered multiple perspectives yourself

## How to Use
Invoke the skill with a topic or question for debate. The skill will:
1. Create sub-agents with different perspectives
2. Facilitate a structured exchange of ideas
3. Limit exchanges to prevent infinite loops
4. Provide a summary of key points and areas of agreement/disagreement

### Basic Usage
```
Please debate: [your topic or question here]
```

The skill will default to:\n- 3 agents: two debaters with opposing views, one mediator\n- 7 exchanges per agent (21 total for 3 agents)\n- Focus on factual, evidence-based arguments\n- Goal: reach consensus on most correct/effective solution\n\n### Configuration Options\nYou can explicitly specify when invoking the skill:\n\n#### Number of Agents\n```\nPlease debate: [topic] with 5 agents\n```\n- Minimum: 2 agents (pure debate)\n- Maximum: 5 agents (to maintain manageable complexity)\n- Default: 3 agents\n\n#### Agent Perspectives\n```\nPlease debate: [topic] with agents: optimist, pessimist, realist, traditionalist, innovator\n```\n- Provide a comma-separated list of perspectives/roles\n- If not specified, the skill will assign logical opposing views\n- With 3+ agents, at least one will be designated as mediator\n- Perspectives should represent genuinely different viewpoints on the topic\n\n#### Exchange Limits\n```\nPlease debate: [topic] max exchanges 25\n```\n- Sets maximum total exchanges in the debate (approximately 7-8 per agent for 3 agents)\n- Default: 21 exchanges (7 per agent for 3 agents)\n- Minimum: 4 exchanges (2 per agent for 2 agents)\n- Maximum: 30 exchanges (10 per agent for 3 agents)

### Examples
1. **Default 3-agent debate:**
   ```
   Please debate: Should we use microservices architecture for our new service?
   ```

2. **Specified number of agents:**
   ```
   Please debate: Should we use microservices architecture? with 5 agents
   ```

3. **Specified perspectives:**
   ```
   Please debate: Should we use microservices architecture? with agents: developer, devops, security, business, architect
   ```

4. **Custom exchange limit:**
   ```
   Please debate: Should we use microservices architecture? max exchanges 10
   ```

5. **Full specification:**
   ```
   Please debate: Should we use microservices architecture? with 4 agents: developer, devops, security, business max exchanges 8
   ```

## Debate Process
1. **Initialization**: Agents are created with assigned perspectives
2. **Opening Statements**: Each agent presents their initial viewpoint (1-2 sentences)
3. **Exchange Rounds**: Agents respond to each other in turn, building on previous points
4. **Mediator Intervention** (if applicable): Mediator summarizes points, identifies common ground, and guides discussion
5. **Closing Statements**: Each agent summarizes their final position and any concessions
6. **Consensus Building**: Identification of areas of agreement and remaining disagreements
7. **Summary Report**: Structured output of the debate process and outcomes

## Output Format
The skill returns a structured summary including:
- **Topic**: The question or issue being debated
- **Participants**: List of agents and their assigned perspectives
- **Exchange Log**: Chronological record of points made (with speaker labels)
- **Areas of Agreement**: Points where consensus was reached
- **Areas of Disagreement**: Points where perspectives diverged
- **Key Insights**: Notable observations or novel combinations of ideas
- **Recommendation**: Suggested path forward based on discussion (if consensus emerges)
- **Unresolved Questions**: Issues that require further investigation

## Configuration
- No external configuration required
- Uses built-in delegate_task functionality to create sub-agents
- Each sub-agent receives only the information necessary for their role
- Debate context is isolated from main conversation to prevent contamination

## Common Pitfalls
- **Too many agents**: More than 5 agents can make discussion unfocused and hard to follow
- **Too few exchanges**: Less than 2 exchanges per agent pair may not allow sufficient exploration
- **Unclear perspectives**: Perspectives that are too similar don't provide meaningful contrast
- **Emotional vs. factual debates**: The skill works best when focused on evidence and logic rather than values or preferences
- **Expecting complete consensus**: Sometimes the goal is to clarify disagreements rather than eliminate them

## Verification Checklist (for the skill itself)
- [ ] The skill can be loaded without error via `/skill debate`
- [ ] When invoked with a topic, it creates the specified number of sub-agents
- [ ] Agents receive appropriate perspective instructions
- [ ] The debate respects the exchange limit
- [ ] With 3+ agents, at least one agent functions as mediator
- [ ] Output includes all required sections: topic, participants, exchange log, agreement/disagreement, insights
- [ ] The skill handles edge cases (2 agents, maximum agents, minimum/maximum exchanges)
- [ ] Debate remains focused on the topic and encourages factual, respectful discourse

---
*Tip: For complex technical decisions, consider using this skill in conjunction with `after-decision-review` - use the debate to explore options, then use the review to evaluate the chosen implementation.*
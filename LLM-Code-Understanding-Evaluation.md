## 🎯 Goal

**As a user, I want to know how well an LLM understands my code, so I can decide which LLM best fits my use case.**

---

## ✅ Summary of Test Results

### 🧠 Mistral
- ❌ **2/2 tests failed**
- **Error:**  
  `TypeError: Rule.__init__() missing 1 required positional argument: 'priority'`
- **Analysis:**  
  Mistral used correct syntax and understood basic usage, but **missed full constructor requirements**.  
  ➤ *Partial understanding*

---

### 🧠 Phi4
- ✅ **1/6 tests passed**, ❌ **5 failed**
- **Errors:**  
  - Used `Rule` without `action` parameter → `TypeError`
  - Accessed undefined `execute_count` attribute → `AttributeError`
- **Analysis:**  
  Phi attempted more complex logic and integration, but **missed key attributes and constructor arguments**.  
  ➤ *Deeper attempt, but flawed internal understanding*

---

### 🧠 TINYLLAMA
- ❌ **Syntax Error**
- **Error:**  
  ```python
  Rule(name='rule2', condition=lambda x: x < 5)
  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  SyntaxError: invalid syntax. Perhaps you forgot a comma?


## Prompts:

# Generate unit tests
Generate tests for the following code:

class Rule:
    def __init__(self, name, condition, action, priority=0, max_executions=1):
        self.name = name
        self.condition = condition  # function: context -> bool
        self.action = action        # function: context -> None
        self.priority = priority
        self.max_executions = max_executions
        self.executions = 0

    def is_applicable(self, context):
        return self.executions < self.max_executions and self.condition(context)

    def apply(self, context, log):
        self.action(context)
        self.executions += 1
        log.append(f"Rule '{self.name}' executed")

class RuleEngine:
    def __init__(self, rules):
        self.rules = sorted(rules, key=lambda r: r.priority, reverse=True)
        self.log = []

    def evaluate(self, context, max_iterations=10):
        iteration = 0
        while iteration < max_iterations:
            applied = False
            for rule in self.rules:
                if rule.is_applicable(context):
                    rule.apply(context, self.log)
                    applied = True
                    break  # Re-evaluate from the top due to possible context changes
            if not applied:
                break
            iteration += 1
        return context

    def get_log(self):
        return list(self.log)

##Describe Code
The following code defines two classes. Please describe their purpose, what each method does, and how they work together.


class Rule:
    def __init__(self, name, condition, action, priority=0, max_executions=1):
        self.name = name
        self.condition = condition  # function: context -> bool
        self.action = action        # function: context -> None
        self.priority = priority
        self.max_executions = max_executions
        self.executions = 0

    def is_applicable(self, context):
        return self.executions < self.max_executions and self.condition(context)

    def apply(self, context, log):
        self.action(context)
        self.executions += 1
        log.append(f"Rule '{self.name}' executed")

class RuleEngine:
    def __init__(self, rules):
        self.rules = sorted(rules, key=lambda r: r.priority, reverse=True)
        self.log = []

    def evaluate(self, context, max_iterations=10):
        iteration = 0
        while iteration < max_iterations:
            applied = False
            for rule in self.rules:
                if rule.is_applicable(context):
                    rule.apply(context, self.log)
                    applied = True
                    break  # Re-evaluate from the top due to possible context changes
            if not applied:
                break
            iteration += 1
        return context

    def get_log(self):
        return list(self.log)

## Code from description
 give me the full code from this description
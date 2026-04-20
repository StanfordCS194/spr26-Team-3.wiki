# Original old idea: Ringfence

<img width="300" height="150" alt="ringfence logo" src="https://github.com/user-attachments/assets/333a4373-42ab-4769-8497-5df745abbadb" />

# Synopsis

Ringfence lets security teams test their employees against real-world vishing (voice phishing) attacks before actual attackers do. Using AI-generated voices and dynamic conversation flows, the platform autonomously calls employees and attempts to socially engineer them into revealing sensitive information. Every call is logged, scored, and surfaced in a dashboard so security teams can see exactly who is vulnerable and why.

The goal is to make human risk as measurable. Most phishing simulations stop at email, but phone calls remain one of the most effective attack vectors and one of the least tested. Ringfence closes that gap by simulating the full range of pretexting scenarios, from fake IT support to impersonated executives, giving organizations a clear picture of their social engineering exposure without waiting for a real breach to find out.

# Another idea: RLang: A DSL for RL Environments

We were debating between RLang and WorldScan, settling on the latter due to broader scope, more complexity, and being a full-stack application.

# Synopsis

RLang is a domain-specific language for defining reinforcement learning environments declaratively and compiling them into JAX-compatible Python code with Gymnasium-compatible bindings. It is designed for researchers who need the iteration speed of config-like environment definitions without learning functional JAX programming patterns. Instead of hand-writing custom environments in Python or JAX, users specify layout, entities, rewards, observations, and termination logic in a concise DSL; the compiler generates optimized JAX code automatically.


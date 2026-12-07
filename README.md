![Maven Central Version](https://img.shields.io/maven-central/v/io.github.mangila/ensure4j)
[![Test](https://github.com/mangila/ensure4j/actions/workflows/test.yml/badge.svg)](https://github.com/mangila/ensure4j/actions/workflows/test.yml)
[![MegaLinter](https://github.com/mangila/ensure4j/actions/workflows/mega-linter.yml/badge.svg)](https://github.com/mangila/ensure4j/actions/workflows/mega-linter.yml)
[![Release and Upload Pages](https://github.com/mangila/ensure4j/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/mangila/ensure4j/actions/workflows/release.yml)
[![Hits](https://hits.sh/github.com/mangila/ensure4j.svg)](https://hits.sh/github.com/mangila/ensure4j/)

# ensure4j

Ensure4j is an implementation of the precondition pattern in Java. It's a lightweight library with no external
dependencies.

<https://mangila.github.io/ensure4j/>

There is also support for functional programming pipelines and Java Streams.

- Requires Java 17+
- Built with JDK 25 and compiled with --release 17
- [Javadocs](https://mangila.github.io/ensure4j/apidocs)
- [Test Code Coverage](https://mangila.github.io/ensure4j/jacoco/)

> [!NOTE]
> Using Ensure4j with vibe coding is a great way to safeguard the integrity of your code. This library will help the agent
to act more defensively. See [Agent Skill](#agent-skill-for-ai-coding-assistants) for adding Ensure4j instructions to your AI assistant.

## Get started

To get **Ensure4j**, you have two options:

- Add a dependency to Ensure4j to your project.

- Build Ensure4j yourself.

And, if you want, you can also run the Ensure4j examples.

If you’re building your project using Maven, you can add the following dependency to the `pom.xml`:

```xml

<dependency>
    <groupId>io.github.mangila</groupId>
    <artifactId>ensure4j</artifactId>
    <version>x.x.x</version>
</dependency>
```

If your project is built using another build tool that uses the Maven Central repository, translate this dependency into
the format used by your build tool.

Check out the artifact
in [Central-Sonatype Overview](https://central.sonatype.com/artifact/io.github.mangila/ensure4j/overview)

## What is Preconditions?

Preconditions is a design pattern that helps prevent invalid method calls by ensuring that the method arguments meet
certain criteria.

## Why use Preconditions?

- **Robust and Predictable**: It forces a method to define the minimum acceptable state of the data and environment
  before it runs. This prevents the method from executing with invalid inputs, leading to fewer runtime errors and a
  more predictable system state.

- **Easier to Debug**: By failing fast and throwing an exception immediately at the entry point of a method (a bug in
  the caller), the root cause of the problem is localized instantly. This saves time tracing errors through complex
  internal logic.

- **Clearer API/Interface**: It acts as living documentation. When a developer sees the preconditions (often implemented
  by Guard Clauses), they immediately know exactly what is required to call the method successfully, reducing guesswork
  and misuse.

- **Simplified Core Logic**: By putting validation checks at the start, the primary business logic that follows can be
  written without continually checking for nulls or invalid values. This makes the core logic flatter and cleaner (
  lowering the indentation level).

You most likely already use preconditions in your code. If you have heard about _Look Before You Leap_ (LBYL), it's the
same
mechanism, but preconditions are leaning more towards a contract-based approach.

And of course, **postconditions** can be used also to ensure that the method has completed its task successfully.

It's a great and simple way to ensure that your code is in a predictable state.

Here's a basic example of what usage of preconditions can look like in the wild:

```java

public void placeOrder(Order order) {
    if (order == null) {
        throw new IllegalArgumentException("Order cannot be null");
    }
    if (order.getAmount() <= 0) {
        throw new IllegalArgumentException("Order amount must be positive");
    }
    // do business logic
}
```

Here's what the same code looks like with Ensure4j:

```java
import io.github.mangila.ensure4j.Ensure;

public void placeOrder(Order order) {
    Ensure.notNull(order, "Order cannot be null");
    Ensure.positive(order.getAmount(), "Order amount must be positive");
    // do business logic
}
```

With the exception that Ensure4j throws an `EnsureException` instead of an `IllegalArgumentException`.

Ensure4j has supplier functions that can be used to provide a custom exception suited for the application or use case
need.

```java
import io.github.mangila.ensure4j.Ensure;

// other class members

public void placeOrder(Order order) {
  Ensure.notNull(order, () -> new OrderException("Order cannot be null"));
  Ensure.positive(order.getAmount(), () -> new OrderException("Order amount must be positive"));
  Ensure.notEmpty(order.getItems(), () -> new OrderException("Order items cannot be empty"));
  // do business logic
}
```

Predefined exception messages are builtin in the library if you don't want to provide a custom one.

> [!WARNING]
> Use well-defined exception messages. They should be self-explanatory and provide enough context to help
understand the problem. The default ones might not be enough for your use case.

```java
import io.github.mangila.ensure4j.Ensure;

// other class members

// throws EnsureException with message:
public void placeOrder(Order order) {
  Ensure.notNull(order); // object must not be null
  Ensure.positive(order.getAmount()); // value must be positive - %s
  Ensure.notEmpty(order.getItems()); // collection must not be empty or null
  // do business logic
}
```

We have fewer if statements (less cognitive load) and more readable code and also reusable preconditions checks
throughout the whole codebase.

There is some library support for preconditions already in Java, but they are not as comprehensive and direct as
Ensure4j. Since this is a precondition-only library.

Libs with preconditions support:

- [Guava's Preconditions](https://github.com/google/guava/wiki/PreconditionsExplained)
- [Apache Commons 'Validate' class](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/Validate.html)
- [Java SE 'Objects' class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Objects.html)
- [Spring's 'Assert' class](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/util/Assert.html)

Using a precondition/postcondition library is a great way to save time. However, with a library there are always drawbacks like a
performance penalty that might waste some CPU cycles/stack frames.

And of course, you can always roll your own or do explicit checks, and I have done that in the past; that's why I
created Ensure4j.

## Agent Skill for AI Coding Assistants

Ensure4j provides a [`SKILL.md`](SKILL.md) skill file for AI coding agents (such as JetBrains Junie, Claude Code, Cursor, GitHub Copilot, Windsurf, Roo Code, etc.). Adding the skill file to your project guides AI agents to use Ensure4j for precondition checks, defensive programming, and parameter validation.

### Adding the Skill to Your Project

Depending on the AI tool used in your project, you can install the skill file as follows:

#### JetBrains Junie
Add the skill to your project's `.junie/skills` directory:

```bash
mkdir -p .junie/skills/ensure4j
curl -sSL https://raw.githubusercontent.com/mangila/ensure4j/main/SKILL.md -o .junie/skills/ensure4j/SKILL.md
```

#### Claude Code
Add the skill to your project's `.claude/skills` directory:

```bash
mkdir -p .claude/skills/ensure4j
curl -sSL https://raw.githubusercontent.com/mangila/ensure4j/main/SKILL.md -o .claude/skills/ensure4j/SKILL.md
```

#### Cursor
Add the skill as a Cursor rule in `.cursor/rules/ensure4j.mdc` or reference `SKILL.md` in your `.cursorrules`:

```bash
mkdir -p .cursor/rules
curl -sSL https://raw.githubusercontent.com/mangila/ensure4j/main/SKILL.md -o .cursor/rules/ensure4j.mdc
```

#### GitHub Copilot & General Agents
Copy `SKILL.md` or reference it in your project's agent instruction file (such as `.github/copilot-instructions.md` or `AGENTS.md`):

```bash
mkdir -p .agents/skills/ensure4j
curl -sSL https://raw.githubusercontent.com/mangila/ensure4j/main/SKILL.md -o .agents/skills/ensure4j/SKILL.md
```

## Example usage

See the [examples](examples) project

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## Release

See [RELEASE.md](RELEASE.md)

## Licence

This project is under [MIT license](LICENSE).

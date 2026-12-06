# Lab 1 -- Comparing Two Implementations for Cognitive Load
## Instructor Notes

> **Course:** Clean Code: Software Craftsmanship
> **Module:** I. Craftsmanship Defined
> **Not for distribution to students**

---

## Purpose and Design

Module I is conceptual, so this lab gives students evidence for its central claims rather than practice in a technique. The design choices that make it work:

- **Behavior is held constant.** One contract test suite runs against both implementations. Students can see that every difference is structural, which is the two-values-of-software point (I.G) made concrete.
- **The essential complexity is identical.** Both implementations encode the same nine rules. The PMD sums come out nearly equal (about 14 and 13) while the maximums differ sharply (about 14 and 5). This is the strongest single moment in the lab for the essential versus accidental distinction (I.F). Make sure it is discussed.
- **Implementation A is realistic, not a straw man.** It is short, correct and passes every test. Students have all seen code like it. Do not let the discussion turn into "A was written by a bad programmer". The debt quadrant task is there to move the conversation from blame to decisions.
- **Implementation B is good, not perfect.** It is open to critique from both schools (I.E): `expressAtStandardPrice` is shallow by Ousterhout's standard, and Martin might split `shipping`. Encourage this critique. It shows that craftsmanship is about trade-offs, not rules.
- **The change request contains a planted unknown unknown.** In A, `t != 2` silently means "not GOLD" and is preceded by a wrong comment. Fixing the array crash is not enough. In B, exhaustive switch expressions turn two of the three required changes into compiler errors.

---

## Verify on the Lab Image Before the Course

The lab was written in an environment without access to Maven Central, so it was not built with Maven. What was verified:

- All production and test code compiles and runs on JDK 21 with `javac`, using a minimal stand-in for the JUnit API.
- The 16 contract tests pass for both implementations (32 runs) on the starter code.
- After the Exercise 3 changes in the solution, all 40 runs pass.
- Adding `PLATINUM` produces exactly two compile errors, both in `OrderPricerB`, at lines 50 and 74.
- With only `PCT` extended in A, the four PLATINUM tests fail with the wrong shipping amounts, as described in the lab.
- The Exercise 1 answers were computed by running both implementations.

Check these on the lab image:

- **`mvn test` on the starter project** reports `Tests run: 32, Failures: 0`.
- **JUnit 6.0.0 BOM** (`org.junit:junit-bom:6.0.0`) resolves. Any later 6.x release works and can replace it.
- **Java 25 compile.** The code uses only Java 21 features. `maven-compiler-plugin` 3.14.0 with `release` 25 should be fine.
- **`mvn compile pmd:check` output.** Confirm that the console shows one `PMD Failure` line per method for `CognitiveComplexity` and `CyclomaticComplexity`, and that the build succeeds. If the console output is hard to read, students can use `target/pmd.xml`.
- **PMD scores.** The solution gives hand-calculated cognitive complexity using the SonarSource definition: about 14 for A's `price`, and 1, 3, 1, 2, about 5 and 1 for B's methods. Replace these with the actual PMD output in the solution file if they differ by more than one or two.
- **`targetJdk` 21 in the PMD configuration** is deliberate. `maven-pmd-plugin` 3.26.0 bundles a PMD 7 release that may not parse Java 25 as a language level. Parsing as 21 avoids that, and the code contains no Java 22+ syntax. If you move to a plugin version whose PMD supports Java 25, you can remove the line.
- **The compiler error text in Task 3.1.** The lab quotes `the switch expression does not cover all possible input values` with line and column numbers. Confirm the format Maven prints on the image and adjust the quoted text if needed.

---

## Timing

| Part | Minutes |
|---|---|
| Setup (starter project provided) | 3 to 5 |
| Setup (students paste files) | 10 to 12 |
| Exercise 1 -- First read | 10 |
| Exercise 2 -- Measurement | 12 |
| Exercise 3 -- Change request | 20 |
| Exercise 4 -- Debt | 8 |

Providing the starter project on the VMs saves most of the setup time and is recommended. If the group is behind, Exercise 4 can be done as a whole-class discussion instead of individually.

---

## Running Exercise 1

- Enforce the 4-minute limit. The point is to feel the load, not to finish.
- **Counter the order effect.** Ask half the room to read B first (Task 1.2 before Task 1.1). Collect times and correct-answer counts for both orders on a whiteboard. If B is still faster for the group that read it first, the result is much more convincing.
- Expect some students to get A1 wrong. The most common errors are applying the 5% discount instead of the $10.00 promo, and giving the GOLD rule to SILVER.

---

## Running Exercise 3

- Make sure students commit after Task 3.1. Otherwise `git diff --stat` mixes the shared change with each implementation's change.
- Some students will "fix" A by rewriting it in B's style. Remind them that Task 3.3 measures the cost of a change to A as it is. The refactoring question belongs to Exercise 4.
- Some will use `default` in B's new switch. Ask what happens when the next tier is added. This is a good small discussion about making the compiler work for you.
- Students who finish early can be asked to add a fifth tier to both implementations. The gap widens.

---

## Suggested Debrief (10 to 15 minutes, after the lab)

1. **Collect numbers.** Put the class's Exercise 1 and Exercise 3 times on the board for A and B. Ask for the PMD sums and maximums.
2. **The sums.** Ask why the sums are nearly equal. Lead to: essential complexity cannot be removed, only organized. Accidental complexity can be removed.
3. **Lines changed.** Ask who had a bigger diff in B than in A. Use it to challenge "lines of code" as a measure of effort or cost.
4. **The schools.** Ask whether B's methods are too small or about right. Let students who prefer *Clean Code* and students who prefer *A Philosophy of Software Design* argue it out, then point out that both would reject A.
5. **The quadrant.** Ask where students placed A and what they would need to know to be sure. Connect to the economics in I.I: the cost of A is paid on every read and every change, by people who did not write it.
6. **Close.** Ask several students to read their one-sentence definition of well-crafted code from the final reflection.

---

## Common Problems

| Symptom | Likely cause | Fix |
|---|---|---|
| `release version 25 not supported` | Maven is running on an older JDK | Check `mvn -v` shows Java 25; set `JAVA_HOME` to the JDK 25 folder |
| `Tests run: 0` | Test files in the wrong folder or package | Tests must be in `src/test/java/com/example/orders` with `package com.example.orders;` |
| `pmd:check` fails with an unsupported language version | `targetJdk` removed from the PMD configuration, or a different PMD version | Restore `<targetJdk>21</targetJdk>` |
| No `PMD Failure` lines | `mvn -q` used, which hides them, or `cognitive-load-rules.xml` not in the project folder | Run without `-q` from the folder that contains `pom.xml`; or open `target/pmd.xml` |
| `git commit` fails with "Please tell me who you are" | Git name and email not set | See **Before You Start** |
| `mvn test -Dtest=OrderPricerBTest` reports no tests | Typo in the class name | The value is case-sensitive |
| A still fails `platinumPaysStandardShippingPriceForExpress` after extending `PCT` | Expected; this is the hidden rule | Find `t != 2`; let students find it themselves before hinting |
| Compile errors in `OrderPricerContractTest` in Task 3.1 | The PLATINUM tests were pasted before `PLATINUM` was added to the enum, or outside the class | Add the enum constant first; paste the tests above the `price` helper, inside the class |

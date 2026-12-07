# KodeKloud CKAD Mock Exam Solutions

A practice companion for the **KodeKloud Certified Kubernetes Application Developer (CKAD) Mock Exams**.

This repository is designed to help you learn while working through a mock exam—not just check your answers after completing the entire exam.

**The idea is simple: attempt a question, check that question when you need help, understand the solution, and continue practising.**

## Why Use This Repository?

During a timed mock exam, you may get stuck on a particular Kubernetes task. You do not need to wait until you finish the whole mock exam to review it.

Each exam Markdown file organizes questions into collapsible sections. You can expand only the question you are currently working on and refer to its task, solution, and evaluation checklist where available.

This approach helps you:

- Find help for the current task without searching through the entire exam.
- Learn relevant `kubectl` commands and Kubernetes YAML structures while practising.
- Compare your implementation with the provided solution.
- Understand the evaluation criteria and identify missing requirements.
- Continue with the next question after understanding the current one.

## Recommended Way to Practise

1. **Start the mock exam in KodeKloud.** Read the task carefully. Note the required cluster context, namespace, resource names, images, ports, labels, volumes, and other constraints.
2. **Try to solve it yourself first.** Use the terminal and your own knowledge. Avoid opening the solution immediately.
3. **Open the matching question below when you need help.** Each question is inside a collapsible section in its exam file. Expand only the question you are practising.
4. **Use the solution as a reference.** Understand the command or manifest and why it works. Do not just copy it and move on.
5. **Check the evaluation details.** Use the checklist, where provided, to verify the important requirements in your cluster.
6. **Return to the mock exam and continue.** Repeat the process question by question. You do not need to wait until the whole exam is completed to learn from a difficult task.

> **Suggested practice rule:** Make a genuine attempt before opening the solution. After reviewing it, close the section and try to reproduce the answer yourself. This makes the repository a learning aid rather than simply an answer sheet.

## Available Mock Exam Solutions

| Mock Exam | Questions and Solutions |
|---|---|
| Exam 01 | [Open exam-01.md](./exam-01.md) |
| Exam 02 | [Open exam-02.md](./exam-02.md) |
| Exam 03 | [Open exam-03.md](./exam-03.md) |
| Exam 04 | [Open exam-04.md](./exam-04.md) |
| Exam 05 | [Open exam-05.md](./exam-05.md) |
| Exam 06 | [Open exam-06.md](./exam-06.md) |
| Exam 08 | [Open exam-08.md](./exam-08.md) |

## How the Exam Files Are Organized

On GitHub, select a question heading to expand or collapse its section. A question may include:

- **Task:** The mock exam requirement you need to complete.
- **Solution:** The provided commands, YAML manifest, or explanation.
- **Details / Evaluation Checklist:** The checks or criteria used to assess whether the task was completed.

The exact labels and content may vary between exam files because the source material and formatting differ. Where evaluation details are available, use them to validate your work.

## Important Notes

- These files are a **practice and learning reference**, not a replacement for attempting the mock exams.
- The solutions are based on the available exam material. Review commands and manifests in your practice environment, especially where cluster contexts and namespaces are involved.
- Some tasks may have more than one valid solution. Treat the supplied solution as a reference implementation and make sure your result satisfies the task requirements.
- The evaluation checklist is a guide to the stated checks; it may not cover every possible validation.
- The repository currently contains Exams 01–06 and Exam 08. Exam 07 is not included at the moment.

## Official Practice Resource

[**KodeKloud — Ultimate Certified Kubernetes Application Developer (CKAD) Mock Exam Series**](https://kodekloud.com/courses/ultimate-certified-kubernetes-application-developer-ckad-mock-exam-series)

---

**Practise actively, use the solutions question by question, understand the checks, and build confidence with Kubernetes.**

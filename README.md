# DocFlow Integrity System

Most organizations don’t fail because they lack documents — they fail because documents are **expired, inconsistent, or logically invalid** without anyone noticing.

DocFlow Integrity System is built to solve that exact problem.

---

## ❗ The Problem

In real workplaces, common but serious issues occur:

- Employees remain active after contracts expire
- Resigned employees still appear “valid” in records
- Internship or certificate dates overlap incorrectly
- Probation periods end with no confirmation documents
- Contracts exist without insurance coverage

These issues are rarely caught early because traditional systems only **store files** — they don’t **reason about them**.

---

## 💡 The Solution

DocFlow is a C# GUI-based system that **cross-checks employee and company documents**, validates timelines, detects conflicts, enforces dependencies, and exposes risks visually through a dashboard.

Instead of asking *“Is the file uploaded?”*, DocFlow asks:
> “Does this document make sense in context?”

---

## 🧠 Smart Logic (What Makes It Different)

### Timeline Validation
- Contract duration vs employment status
- Document expiry vs active employment
- Certificate dates vs job start dates

### Conflict Detection
- Overlapping contracts
- Employment without contracts
- Expired IDs with active contracts

### Dependency Rules
- Contract exists → insurance required
- Probation ended → confirmation letter required
- Complaint exists → investigation report required

Violations are automatically flagged and logged.

---

## 📊 Risk Awareness & Insights

All detected issues contribute to department-level and system-wide risk metrics, allowing the dashboard to show:

- Frequent problem types
- High-risk departments or responsibilities
- Whether issues are improving or worsening over time

---

## 🖥️ Technology Stack

- **C#**
- **Windows Forms / WPF**
- **SQLite / LocalDB**
- Built-in .NET chart controls

---

## 📌 Project Status

This system is designed to be **fully completed within the current semester**, with structured enhancements planned for the next.

---

## 🎓 Why This Project Matters

DocFlow demonstrates real-world problem solving, logical validation, and system thinking — not just file storage or CRUD operations.

It models how software should **prevent problems**, not just record them.


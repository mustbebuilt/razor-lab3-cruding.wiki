# Lab 3: CRUD Operations in ASP.NET Core Razor Pages

Welcome to the **Lab 3 Tutorial Wiki**! This lab guides you step-by-step through implementing full **CRUD (Create, Read, Update, Delete)** data operations in an ASP.NET Core Razor Pages web application backed by Entity Framework Core (EF Core) and an SQLite database (`Data/staff.db`).

Building upon the data querying and details routes established in Lab 2, you will learn how to create HTML forms, handle HTTP POST submissions, enforce data validation rules, modify records safely, and prevent duplicate submissions using modern web architecture best practices.

---

## Learning Objectives

By the end of this lab, you will be able to:
- **CRUD Operations & HTTP Semantics**: Distinguish between safe, idempotent HTTP GET requests (retrieving forms and lists) and state-mutating HTTP POST requests (creating, modifying, or deleting records).
- **The Post-Redirect-Get (PRG) Pattern**: Understand how returning redirects after POST operations eliminates duplicate form submissions and prevents browser "Confirm Form Resubmission" warnings.
- **Model Binding & Form Tag Helpers**: Use `[BindProperty]`, `<form method="post">`, `asp-for`, `asp-validation-for`, and hidden inputs to bind browser form data to C# page models.
- **Data Annotations & Validation**: Protect data integrity using model attributes (`[Required]`, `[StringLength]`, `[EmailAddress]`, `[Range]`) and validate submissions with `ModelState.IsValid` alongside client-side scripts.
- **Insert Functionality (Create)**: Build a dedicated create page to collect employee information, add entities with `_context.Staff.Add()`, and save them to SQLite with `SaveChangesAsync()`.
- **Update Functionality (Edit)**: Fetch existing records using parameterized route templates (`@page "{id:int}"`), preserve entity IDs with hidden inputs, and track modifications using EF Core entity states.
- **Safe Deletion Workflow (Delete)**: Explain why data deletion must never execute from an HTTP GET hyperlink, implement a two-step confirmation page, and remove records using `_context.Staff.Remove()`.
- **User Feedback with TempData**: Pass flash messages across redirects to inform users when records are successfully created, updated, or deleted.

---

## Prerequisites & Starter Code

Before beginning, ensure you have:
1. Completed **Lab 2** (EF Core SQLite setup, `ApplicationDbContext`, `Staff` model, staff directory, and details view).
2. **.NET 10 SDK** (or .NET 8.0+) installed on your machine.
3. Cloned the **Starter Repository**:

```bash
git clone https://github.com/mustbebuilt/razor-lab3-cruding.git
cd razor-lab3-cruding
```

To run the application locally, execute:

```bash
dotnet run
```

For automatic hot-reloading during development, you can alternatively use:

```bash
dotnet watch run
```

---

## Lab Tutorial Overview

Follow through the step-by-step guides in sequence:

| Step | Tutorial Page | Key Topics |
|:---:|:---|:---|
| **01** | **[[01.-CRUD-Overview-and-the-PRG-Pattern]]** | CRUD concepts, HTTP GET vs POST, the Post-Redirect-Get (PRG) pattern, and starter setup. |
| **02** | **[[02.-Inserting-Data-Creating-Records]]** | Create `Pages/Staff/Create.cshtml`, form Tag Helpers, `[BindProperty]`, and `_context.Staff.Add()`. |
| **03** | **[[03.-Form-Validation-and-Data-Annotations]]** | Add Data Annotations to `Staff.cs`, `ModelState.IsValid`, error spans, and client-side validation. |
| **04** | **[[04.-Editing-Data-Updating-Records]]** | Build `Pages/Staff/Edit.cshtml`, route template `{id:int}`, hidden ID field, and EF Core `Modified` state. |
| **05** | **[[05.-Deleting-Data-Safe-Deletion]]** | Web safety: why GET must never delete data, two-step confirmation page, and `_context.Staff.Remove()`. |
| **06** | **[[06.-User-Feedback-and-UI-Polish]]** | Flash notifications with `TempData`, directory UI action buttons, and Soft vs Hard delete concepts. |

---

### Reference & Supplementary Guides

| Topic | Guide | Description |
|:---|:---|:---|
| **EF Core State & Concurrency** | **[[90.-EF-Core-State-and-Concurrency]]** | Deep dive into `EntityState`, the `ChangeTracker`, connected vs disconnected entity updates, and concurrency conflict handling. |
| **CRUD Reference Cheat Sheet** | **[[91.-CRUD-Cheat-Sheet]]** | Comprehensive lookup table for routes, HTTP verbs, Tag Helpers, PageModel handlers, and EF Core methods. |

---

## 🗄 Database Resources

The starter repository includes the SQLite database pre-configured in `Data/staff.db` and seed scripts in `resources/`:
- **`resources/staff-sqlite.sql`**: SQLite table schema and sample staff records.
- **`resources/staff-mssql.sql`**: Microsoft SQL Server equivalent script for enterprise database environments.

---

> [!TIP]
> **Starter Project Tip**: The starter project already has the `staff.db` SQLite database configured and the Read views (`/Staff/Index` and `/Staff/Details/{id}`) ready. If you ever need to reset the database to its pristine state, simply run:
> ```bash
> sqlite3 Data/staff.db < resources/staff-sqlite.sql
> ```

[➡️ Start Tutorial: Step 01 - CRUD Overview & PRG Pattern](01.-CRUD-Overview-and-the-PRG-Pattern)

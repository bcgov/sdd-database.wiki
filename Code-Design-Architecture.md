Summarized below is the code design/architecture followed in this project repo:

1. **`src/app/page.tsx`**
   * Overall JSX (and layout) of the application

2. **Custom Hooks (`src/hooks/`)**
   * Abstracts out business logic and state management from the main `page.tsx`
   * `useEmployeeActions.ts`

3. **Actions Layer (`src/actions/`)**
   * Thin intermediary layer between UI (, business logic) and Database layer
   * Most of them are server actions
   * `employees.ts`
   * `offices.ts`
   * `search.ts`

4. **Database Layer (`src/prisma-db.ts`)**
   * Directly interacts with the database using prisma

5. **Components (`src/components`)**
   * Search
   * SearchResult
   * ModalDialog: Reusable
   * EditModal
   * DeleteAlertDialog
   * EmployeeForm: Reusable
   * OfficeForm

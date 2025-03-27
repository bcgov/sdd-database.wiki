Summarized below is the code design/architecture followed in this project repo:

1. **`src/app/page.tsx`**
   * Overall JSX (and layout) of the application

2. **Custom Hooks (`src/hooks/`)**
   * Abstracts out business logic and state management from the main `page.tsx`
   * `useEmployeeActions.ts`

3. **Actions Layer (`src/actions/`)**
   * Thin intermediary layer between UI (, business logic) and Database layer
   * Server Actions
      * `employees.ts`
      * `offices.ts`
   * Utility functions/files
      * `search.ts`

4. **Database Layer (`src/prisma-db.ts`)**
   * Directly interacts with the database using prisma

5. **Components (`src/components`)**
   * `/Search`
      * Search
      * FilterTags
      * SearchResultsList
      * SearchResultItem: _Represents each individual search result card_
   * `/Enitity_Forms`
      * EmployeeForm: _Used for both add new employee and edit employee_
      * OfficeForm
   * ModalDialog: _Used for both add and edit modals_
   * EditModal: _Used for both offices and employees_
   * DeleteAlertDialog

6. **Types**
   * `Entity.ts`
     
     ```
     (Employee & {
         type: "employee"
     }) | (Office & {
         type: "office"
     })
     ```

   * Employee

     Employee type isn't explicitly defined. We use the Model Employee available from `@prisma/client`

     ``` 
     {
         employee_id: string
         first_name: string
         middle_name: string | null
         last_name: string
         office_number: string
         notes: string | null
     } | undefined
     ```

   * Office

     Office type isn't explicitly defined. We use the Model Office available from `@prisma/client`

     ``` 
     {
         office_number: string
         notes: string | null
         office_name: string
         postal_code: string
     } | undefined
     ```

   * selectedSearchResult

     ```
     (
         {
             employee_id: string;
             first_name: string;
             middle_name: string | null;
             last_name: string;
             office_number: string;
             notes: string | null;
             type: "employee";
         }
         |
         {
             office_number: string;
             notes: string | null;
             office_name: string;
             postal_code: string;
             type: "office";
          }
      )
      | undefined
    ```
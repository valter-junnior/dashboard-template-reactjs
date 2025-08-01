<h1 align="center"><strong>📊 Dashboard Template with Custom Components</strong></h1>

<p align="center">
  <a href="#objective">🎯 Objective</a> • 
  <a href="#features">🧠 Features</a> • 
  <a href="#tech">🛠 Technologies</a> • 
  <a href="#structure">📁 Project Structure</a> • 
  <a href="#usage">🖼 Example Usage</a> • 
  <a href="#scripts">📦 Scripts</a> • 
  <a href="#final-thoughts">💡 Final Thoughts</a>
</p>

<p align="center">
  This project presents a practical, reusable, and modern approach to building dashboards in React using a few encapsulated components. The idea is to provide a clean and extensible structure, ideal for administrative systems with CRUDs, filters, and validated forms.
</p>

<p align="center">
    <img src=".github/image1.png" alt="Image Example" width="400px">
    <img src=".github/image2.png" alt="Image Example" width="400px">
</p>

---

## 🎯 Objective

The main goal is to showcase a **simplified approach to dashboard creation** based on REST resources, where most of the logic is contained in **reusable components** like:

* `<AppDataTableFetch />`: paginated table with automatic actions
* `<AppForm />`: dynamic form with Zod validation
* `<AppModal />`: customizable modal with external control
* `<AppDeleteModal />`: delete confirmation modal with feedback
* `<AppResource />`: main orchestrator for CRUD + layout integration

---

## 🧠 Features

* ✅ **Full CRUD in minutes** with `<AppResource />`
* 🔁 **Pagination and search integration** via React Query
* ⚙️ **Dynamic forms with validation** (Zod + configurable fields)
* 🧼 **Decoupled, reusable components**
* 🎯 **Responsive design** using TailwindCSS + Radix UI
* 🔐 **Encapsulation of core logic**: fetching, submitting, modals, feedback

---

## 🛠 Technologies

* **React 19**
* **TypeScript**
* **Zustand** (lightweight alternative to Redux)
* **React Query** for async data management
* **TailwindCSS** for styling
* **Radix UI** for accessible UI primitives
* **Lucide Icons** for modern icons
* **Sonner** for toast notifications
* **Zod** for schema-based form validation
* **Vite** as the build tool

> ⚠️ Even though Redux is installed, the project suggests using [Zustand](https://github.com/pmndrs/zustand) as a more lightweight and intuitive alternative — especially suitable for small to medium apps.

---

## 📁 Project Structure

```
├── app
│   ├── config          # Global configs (e.g., React Query)
│   ├── hooks           # Reusable hooks
│   ├── providers       # App-wide providers (e.g., breadcrumbs)
│   ├── routes          # Route definitions
│   ├── services        # API layer (REST)
│   ├── store           # Zustand or Redux config (optional)
│   ├── utils           # Utility functions (e.g., buildGrid)
├── features
│   ├── resources       # Main features using AppResource
│   └── other_modules   # Auxiliary modules
├── hooks               # Shared hooks across features
├── lib                 # UI utilities (e.g., `cn()`)
```

---

## 🖼 Example Usage

```tsx
<AppResource
  label="User"
  breadcrumbs={["Admin", "Users"]}
  endpoint="/api/users"
  resourceKey="users"
  columns={[
    { label: "Name", key: "name" },
    { label: "Email", key: "email" },
  ]}
  fields={[
    { name: "name", label: "Name", type: "text" },
    { name: "email", label: "Email", type: "email" },
  ]}
  updateSchema={zodSchema}
  createSchema={zodSchema}
/>
```

---

## 📦 Scripts

```bash
npm install     # Install dependencies
npm run dev     # Start development server
npm run build   # Build for production
npm run lint    # Lint your code
```

---

## 💡 Final Thoughts

This template was built with a focus on **developer agility** and **consistent visual/behavioral patterns**. It’s ideal for admin systems, CRMs, ERPs, control panels, and internal dashboards.

Feel free to customize, extend, or modularize even further to suit your needs!

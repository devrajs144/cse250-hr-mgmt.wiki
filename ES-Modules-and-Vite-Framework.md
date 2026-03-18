<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ES Modules and Vite Framework - Assignment Submission</h1>
<p><strong>Group:</strong> HRM Management<br>
<strong>Project:</strong> CSE250 - Database Management Systems<br>

<hr>
<h2>1. INTRODUCTION</h2>
<p>ES Modules and Vite are modern JavaScript technologies used to organize code and speed up development.</p>
<p><strong>ES Modules:</strong> A way to split code into separate files that import and export from each other.</p>
<p><strong>Vite:</strong> A tool that makes development super fast (instant updates when you save code).</p>
<hr>
<h2>2. WHAT ARE ES MODULES?</h2>
<h3>2.1 Simple Definition</h3>
<p>Instead of putting all code in one file, you split it into logical files:</p>
<ul>
<li>File 1: Handle API calls</li>
<li>File 2: Handle UI components</li>
<li>File 3: Handle utilities</li>
<li>Main file: Brings everything together</li>
</ul>
<p>Each file says:</p>
<ul>
<li>"I provide these things" (export)</li>
<li>"I need these things from other files" (import)</li>
</ul>
<h3>2.2 Export (Share Code)</h3>
<pre><code class="language-javascript">// math.js - This file provides math functions
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
</code></pre>
<h3>2.3 Import (Use Code)</h3>
<pre><code class="language-javascript">// app.js - This file uses math functions
import { add, subtract } from './math.js';

console.log(add(5, 3));      // 8
console.log(subtract(10, 5)); // 5
</code></pre>
<h3>2.4 Default Export (One Main Thing)</h3>
<pre><code class="language-javascript">// User.js
class User {
  constructor(name) {
    this.name = name;
  }
}

export default User;
</code></pre>
<pre><code class="language-javascript">// app.js
import User from './User.js';

const person = new User('John');
console.log(person.name); // John
</code></pre>
<hr>
<h2>3. WHY USE ES MODULES?</h2>
<h3>Before ES Modules (Problems)</h3>
<pre><code class="language-html">&lt;script src="helpers.js"&gt;&lt;/script&gt;
&lt;script src="api.js"&gt;&lt;/script&gt;
&lt;script src="app.js"&gt;&lt;/script&gt;
</code></pre>
<p><strong>Issues:</strong></p>
<ul>
<li>Order matters (if wrong order = crash)</li>
<li>All variables global (conflicts)</li>
<li>Hard to know what each file needs</li>
<li>Can't reuse in other projects</li>
</ul>
<h3>After ES Modules (Benefits)</h3>
<pre><code class="language-html">&lt;script type="module" src="app.js"&gt;&lt;/script&gt;
</code></pre>
<p><strong>Benefits:</strong></p>
<ul>
<li>✓ Clear what each file needs</li>
<li>✓ No global variables</li>
<li>✓ Order doesn't matter</li>
<li>✓ Reusable code</li>
<li>✓ Industry standard</li>
</ul>
<hr>
<h2>4. REAL EXAMPLE: TODO APP</h2>
<h3>File Structure</h3>
<pre><code>project/
├── index.html
├── main.js
└── modules/
    ├── todo.js
    └── todoUI.js
</code></pre>
<h3>Code - modules/todo.js</h3>
<pre><code class="language-javascript">// Create and manage todo items
export class Todo {
  constructor(id, title) {
    this.id = id;
    this.title = title;
    this.done = false;
  }

  complete() {
    this.done = true;
  }
}

export class TodoList {
  constructor() {
    this.todos = [];
    this.nextId = 1;
  }

  add(title) {
    const todo = new Todo(this.nextId++, title);
    this.todos.push(todo);
  }

  remove(id) {
    this.todos = this.todos.filter(t =&gt; t.id !== id);
  }

  complete(id) {
    const todo = this.todos.find(t =&gt; t.id === id);
    if (todo) todo.complete();
  }

  getAll() {
    return this.todos;
  }
}
</code></pre>
<h3>Code - modules/todoUI.js</h3>
<pre><code class="language-javascript">// Display todos on screen
export function render(todoList, containerId) {
  const container = document.getElementById(containerId);
  
  const html = todoList.getAll().map(todo =&gt; `
    &lt;div class="todo-item" data-id="${todo.id}"&gt;
      &lt;span&gt;${todo.done ? '✓' : '○'} ${todo.title}&lt;/span&gt;
      &lt;button class="delete-btn"&gt;Delete&lt;/button&gt;
    &lt;/div&gt;
  `).join('');
  
  container.innerHTML = html;
  
  // Handle clicks
  container.addEventListener('click', (e) =&gt; {
    const item = e.target.closest('.todo-item');
    if (!item) return;
    
    const id = parseInt(item.dataset.id);
    
    if (e.target.matches('.delete-btn')) {
      todoList.remove(id);
      render(todoList, containerId);
    }
  });
}
</code></pre>
<h3>Code - main.js</h3>
<pre><code class="language-javascript">// Main application file
import { TodoList } from './modules/todo.js';
import { render } from './modules/todoUI.js';

const todoList = new TodoList();

// Add sample todos
todoList.add('Learn ES Modules');
todoList.add('Build a project');
todoList.add('Deploy it');

// Display on screen
render(todoList, 'todos-container');

// Handle add form
document.getElementById('todo-form').addEventListener('submit', (e) =&gt; {
  e.preventDefault();
  const input = document.getElementById('todo-input');
  todoList.add(input.value);
  input.value = '';
  render(todoList, 'todos-container');
});
</code></pre>
<h3>Code - index.html</h3>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt;Todo App&lt;/title&gt;
  &lt;style&gt;
    .todo-item { padding: 10px; margin: 5px 0; border: 1px solid #ccc; }
    .delete-btn { float: right; }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;h1&gt;My Todos&lt;/h1&gt;
  
  &lt;form id="todo-form"&gt;
    &lt;input id="todo-input" type="text" placeholder="Add todo..." required /&gt;
    &lt;button type="submit"&gt;Add&lt;/button&gt;
  &lt;/form&gt;
  
  &lt;div id="todos-container"&gt;&lt;/div&gt;
  
  &lt;!-- Load app with ES Module --&gt;
  &lt;script type="module" src="main.js"&gt;&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<hr>
<h2>5. WHAT IS VITE?</h2>
<h3>5.1 Simple Explanation</h3>
<p>Vite is a tool that makes web development fast.</p>
<p><strong>Without Vite:</strong></p>
<pre><code>You save code
    ↓ (wait 8 seconds)
Bundler recreates entire bundle
    ↓
Browser reloads
    ↓
Your testing state is lost
</code></pre>
<p><strong>With Vite:</strong></p>
<pre><code>You save code
    ↓ (instant &lt; 50ms)
Browser updates only that file
    ↓
Testing state preserved
</code></pre>
<h3>5.2 Key Features</h3>
<ol>
<li><strong>Instant Server Start</strong> - &lt; 1 second</li>
<li><strong>Hot Module Replacement (HMR)</strong> - Changes appear instantly</li>
<li><strong>Optimized Builds</strong> - Production code is tiny and fast</li>
</ol>
<h3>5.3 How It Works</h3>
<p><strong>Development:</strong></p>
<ul>
<li>Browser loads ES Modules directly</li>
<li>No bundling (saves time)</li>
<li>Only changed files sent to browser</li>
</ul>
<p><strong>Production:</strong></p>
<ul>
<li>Bundles and optimizes code</li>
<li>Minifies (reduces size)</li>
<li>Removes unused code</li>
</ul>
<hr>
<h2>6. SETUP VITE</h2>
<h3>Step 1: Create Project</h3>
<pre><code class="language-bash">npm create vite@latest my-app -- --template vanilla
cd my-app
npm install
</code></pre>
<h3>Step 2: File Structure</h3>
<pre><code>my-app/
├── index.html
├── src/
│   ├── main.js
│   └── style.css
└── vite.config.js (optional)
</code></pre>
<h3>Step 3: Start Development</h3>
<pre><code class="language-bash">npm run dev
</code></pre>
<p>Then open browser to <code>http://localhost:5173</code></p>
<h3>Step 4: Make Changes</h3>
<p>Edit <code>src/main.js</code> and save. Browser updates instantly!</p>
<h3>Step 5: Build for Production</h3>
<pre><code class="language-bash">npm run build
</code></pre>
<p>Creates optimized <code>dist/</code> folder.</p>
<hr>
<h2>7. HOW TO USE IN YOUR PROJECT</h2>
<h3>Current Problem</h3>
<pre><code>frontend/
├── index.html
├── api.js (everything mixed)
├── products.js
├── form.js
└── main.js (everything mixed)
</code></pre>
<h3>Better Structure</h3>
<pre><code>frontend/
├── index.html
├── main.js
└── modules/
    ├── api.js
    ├── products.js
    └── form.js
</code></pre>
<h3>Implementation</h3>
<p><strong>index.html:</strong></p>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt;Textile Quotation&lt;/title&gt;
  &lt;link rel="stylesheet" href="style.css"&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;div id="app"&gt;&lt;/div&gt;
  &lt;script type="module" src="main.js"&gt;&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p><strong>modules/api.js:</strong></p>
<pre><code class="language-javascript">// All API calls here
export async function getProducts() {
  const res = await fetch('/api/products');
  return res.json();
}

export async function createQuotation(data) {
  const res = await fetch('/api/quotations', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
  });
  return res.json();
}
</code></pre>
<p><strong>modules/products.js:</strong></p>
<pre><code class="language-javascript">// Display products on screen
export async function showProducts(api) {
  const products = await api.getProducts();
  
  const html = products.map(p =&gt; `
    &lt;div class="product" data-id="${p.id}"&gt;
      &lt;h3&gt;${p.name}&lt;/h3&gt;
      &lt;p&gt;₹${p.price}&lt;/p&gt;
      &lt;button&gt;Select&lt;/button&gt;
    &lt;/div&gt;
  `).join('');
  
  document.getElementById('products').innerHTML = html;
}
</code></pre>
<p><strong>modules/form.js:</strong></p>
<pre><code class="language-javascript">// Handle quotation form
export function setupForm(api) {
  document.getElementById('form').addEventListener('submit', async (e) =&gt; {
    e.preventDefault();
    
    const data = {
      product_id: document.getElementById('product_id').value,
      quantity: document.getElementById('quantity').value,
      customer_name: document.getElementById('customer_name').value
    };
    
    const result = await api.createQuotation(data);
    alert('Quotation created!');
  });
}
</code></pre>
<p><strong>main.js:</strong></p>
<pre><code class="language-javascript">// Bring everything together
import * as api from './modules/api.js';
import { showProducts } from './modules/products.js';
import { setupForm } from './modules/form.js';

// Initialize app
async function start() {
  await showProducts(api);
  setupForm(api);
  console.log('App ready!');
}

start();
</code></pre>
<hr>
<h2>8. KEY DIFFERENCES</h2>
<h3>ES Modules vs Old Way</h3>

Aspect | Old Way | ES Modules
-- | -- | --
Multiple scripts | <script src="a.js"></script> | <script type="module" src="main.js"></script>
Dependencies | Hidden, hard to find | Clear in import statements
Global variables | All leak globally | Each file has its own scope
Order matters | Yes, fragile | No, auto-resolved
Reuse code | Difficult | Easy


<hr>
<h2>9. COMMON MISTAKES</h2>
<h3>❌ Mistake 1: Forgetting .js Extension</h3>
<pre><code class="language-javascript">// WRONG
import { helper } from './utils';

// CORRECT
import { helper } from './utils.js';
</code></pre>
<h3>❌ Mistake 2: Exporting Inside Function</h3>
<pre><code class="language-javascript">// WRONG
function setup() {
  export function helper() { }
}

// CORRECT
export function helper() { }
</code></pre>
<h3>❌ Mistake 3: Mixing Module Styles</h3>
<pre><code class="language-javascript">// WRONG - Don't mix both
const express = require('express');
import { helper } from './utils.js';

// CORRECT - Use one style
import express from 'express';
import { helper } from './utils.js';
</code></pre>
<hr>
<h2>10. WHAT WE LEARNED</h2>
<h3>ES Modules Provides:</h3>
<p>✓ Code organization<br>
✓ Clear dependencies<br>
✓ No global pollution<br>
✓ Code reusability<br>
✓ Industry standard</p>
<h3>Vite Provides:</h3>
<p>✓ Fast development (HMR)<br>
✓ Instant startup<br>
✓ Optimized production builds<br>
✓ Simple setup<br>
✓ Better developer experience</p>
<h3>Together They:</h3>
<p>✓ Make code professional<br>
✓ Speed up development<br>
✓ Follow industry standards<br>
✓ Easy to maintain<br>
✓ Easy to extend</p>
<hr>
<h2>11. QUICK REFERENCE</h2>
<h3>Export Types</h3>
<pre><code class="language-javascript">// Named export
export function myFunc() { }
export const myVar = 5;

// Default export
export default MyClass;

// Both
export default config;
export const version = "1.0";
</code></pre>
<h3>Import Types</h3>
<pre><code class="language-javascript">// Named import
import { func1, func2 } from './file.js';

// Default import
import MyClass from './file.js';

// Everything
import * as module from './file.js';

// Both
import Config, { setting } from './file.js';
</code></pre>
<h3>Vite Commands</h3>
<pre><code class="language-bash"># Create
npm create vite@latest my-app -- --template vanilla

# Development
npm run dev

# Build
npm run build

# Preview
npm run preview
</code></pre>
<hr>
<h2>12. SUMMARY</h2>
<p><strong>What:</strong> ES Modules splits code into organized files. Vite makes development fast.</p>
<p><strong>Why:</strong> Better code organization, faster development, industry standard.</p>
<p><strong>How:</strong></p>
<ol>
<li>Create separate files for different purposes</li>
<li>Use <code>export</code> to share code</li>
<li>Use <code>import</code> to use code from other files</li>
<li>Use Vite for instant updates while developing</li>
</ol>
<p><strong>Result:</strong> Professional, maintainable code with fast development experience.</p>
<hr>

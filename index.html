<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kanban - Projeto de Software</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;
            background-color: #f8fafc;
            color: #1e293b;
            display: flex;
            min-height: 100vh;
        }

        /* Sidebar */
        .sidebar {
            width: 240px;
            background-color: white;
            border-right: 1px solid #e2e8f0;
            padding: 24px 16px;
            overflow-y: auto;
            position: fixed;
            left: 0;
            top: 0;
            height: 100vh;
        }

        .sidebar-logo {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 32px;
            font-weight: 600;
            color: #0f172a;
        }

        .sidebar-logo-icon {
            width: 32px;
            height: 32px;
            background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 700;
        }

        .sidebar-nav {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .sidebar-nav-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 10px 12px;
            border-radius: 6px;
            cursor: pointer;
            color: #64748b;
            font-size: 14px;
            transition: all 0.2s;
            border: none;
            background: none;
            width: 100%;
            text-align: left;
        }

        .sidebar-nav-item:hover {
            background-color: #f1f5f9;
            color: #0f172a;
        }

        .sidebar-nav-item.active {
            background-color: #dbeafe;
            color: #2563eb;
            font-weight: 500;
        }

        .sidebar-nav-icon {
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .sidebar-section {
            margin-top: 32px;
            padding-top: 16px;
            border-top: 1px solid #e2e8f0;
        }

        .sidebar-section-title {
            font-size: 12px;
            font-weight: 600;
            color: #94a3b8;
            text-transform: uppercase;
            margin-bottom: 12px;
            padding: 0 12px;
        }

        .team-member {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 8px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 13px;
            color: #0f172a;
            transition: background-color 0.2s;
        }

        .team-member:hover {
            background-color: #f1f5f9;
        }

        .avatar {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            font-weight: 600;
            flex-shrink: 0;
        }

        /* Main Content */
        .main {
            margin-left: 240px;
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        /* Header */
        .header {
            background-color: white;
            border-bottom: 1px solid #e2e8f0;
            padding: 16px 24px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 24px;
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 16px;
            flex: 1;
        }

        .project-selector {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 8px 12px;
            background-color: #dbeafe;
            color: #2563eb;
            border-radius: 6px;
            font-weight: 500;
            cursor: pointer;
            border: none;
            font-size: 14px;
        }

        .search-box {
            flex: 1;
            max-width: 400px;
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 8px 12px;
            background-color: #f1f5f9;
            border-radius: 6px;
            border: 1px solid #e2e8f0;
        }

        .search-box input {
            flex: 1;
            border: none;
            background: none;
            outline: none;
            font-size: 14px;
            color: #0f172a;
        }

        .search-box input::placeholder {
            color: #94a3b8;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .icon-btn {
            width: 36px;
            height: 36px;
            border-radius: 6px;
            border: 1px solid #e2e8f0;
            background-color: white;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
            font-size: 16px;
        }

        .icon-btn:hover {
            background-color: #f1f5f9;
        }

        .btn-new-task {
            background-color: #2563eb;
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 6px;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: background-color 0.2s;
        }

        .btn-new-task:hover {
            background-color: #1d4ed8;
        }

        /* Content Area */
        .content {
            flex: 1;
            padding: 24px;
            overflow-y: auto;
        }

        /* Kanban Board */
        .board {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 20px;
            height: fit-content;
        }

        @media (max-width: 1024px) {
            .board {
                grid-template-columns: 1fr;
            }
            .sidebar {
                width: 200px;
            }
            .main {
                margin-left: 200px;
            }
        }

        @media (max-width: 768px) {
            .sidebar {
                position: absolute;
                left: -240px;
                width: 240px;
                height: 100vh;
                z-index: 1000;
                transition: left 0.3s;
            }
            .sidebar.open {
                left: 0;
            }
            .main {
                margin-left: 0;
            }
            .board {
                grid-template-columns: 1fr;
            }
        }

        /* Column */
        .column {
            background-color: #f8fafc;
            border-radius: 8px;
            padding: 16px;
            display: flex;
            flex-direction: column;
            max-height: calc(100vh - 200px);
        }

        .column-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 16px;
        }

        .column-title {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .column-title h2 {
            font-size: 16px;
            font-weight: 600;
            color: #0f172a;
        }

        .column-count {
            background-color: #e2e8f0;
            color: #64748b;
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 500;
        }

        .column-menu {
            background: none;
            border: none;
            cursor: pointer;
            color: #94a3b8;
            font-size: 18px;
            padding: 0;
        }

        .tasks-list {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 12px;
            overflow-y: auto;
            padding-right: 4px;
        }

        .tasks-list::-webkit-scrollbar {
            width: 4px;
        }

        .tasks-list::-webkit-scrollbar-track {
            background: transparent;
        }

        .tasks-list::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 2px;
        }

        .tasks-list.drag-over {
            background-color: #dbeafe;
            border-radius: 4px;
            padding: 12px;
        }

        .empty-state {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 200px;
            color: #cbd5e1;
            font-size: 14px;
        }

        .add-task-btn {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 8px 12px;
            color: #2563eb;
            background: none;
            border: none;
            cursor: pointer;
            font-size: 14px;
            margin-top: 8px;
            transition: color 0.2s;
        }

        .add-task-btn:hover {
            color: #1d4ed8;
        }

        /* Task Card */
        .task-card {
            background-color: white;
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            padding: 12px;
            cursor: move;
            transition: all 0.2s;
        }

        .task-card:hover {
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            border-color: #cbd5e1;
        }

        .task-card.dragging {
            opacity: 0.5;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
        }

        .task-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 8px;
            gap: 8px;
        }

        .task-title {
            font-weight: 500;
            color: #0f172a;
            flex: 1;
            word-break: break-word;
            font-size: 14px;
        }

        .task-actions {
            display: flex;
            gap: 4px;
            opacity: 0;
            transition: opacity 0.2s;
        }

        .task-card:hover .task-actions {
            opacity: 1;
        }

        .task-btn {
            background: none;
            border: none;
            cursor: pointer;
            padding: 4px;
            border-radius: 4px;
            font-size: 14px;
            transition: background-color 0.2s;
        }

        .task-btn:hover {
            background-color: #f1f5f9;
        }

        .task-btn-delete:hover {
            background-color: #fee2e2;
        }

        .task-description {
            font-size: 12px;
            color: #64748b;
            margin-bottom: 8px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .task-meta {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 8px;
        }

        .priority-badge {
            font-size: 11px;
            padding: 3px 8px;
            border-radius: 4px;
            font-weight: 500;
            display: inline-block;
        }

        .priority-alta {
            background-color: #fee2e2;
            color: #991b1b;
        }

        .priority-media {
            background-color: #fef3c7;
            color: #92400e;
        }

        .priority-baixa {
            background-color: #dcfce7;
            color: #166534;
        }

        .due-date {
            font-size: 11px;
            padding: 3px 8px;
            border-radius: 4px;
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .due-date-normal {
            background-color: #dbeafe;
            color: #1e40af;
        }

        .due-date-overdue {
            background-color: #fee2e2;
            color: #991b1b;
        }

        .task-footer {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .responsible-avatar {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10px;
            font-weight: 600;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(0, 0, 0, 0.5);
            z-index: 2000;
            align-items: center;
            justify-content: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background-color: white;
            border-radius: 8px;
            padding: 24px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 20px 25px rgba(0, 0, 0, 0.15);
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-header {
            margin-bottom: 20px;
        }

        .modal-header h2 {
            font-size: 20px;
            font-weight: 600;
            color: #0f172a;
        }

        .form-group {
            margin-bottom: 16px;
        }

        .form-group label {
            display: block;
            font-size: 14px;
            font-weight: 500;
            margin-bottom: 6px;
            color: #0f172a;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            font-size: 14px;
            font-family: inherit;
            color: #0f172a;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 80px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .modal-footer {
            display: flex;
            gap: 12px;
            justify-content: flex-end;
            margin-top: 24px;
            padding-top: 16px;
            border-top: 1px solid #e2e8f0;
        }

        .btn {
            padding: 8px 16px;
            border-radius: 6px;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            border: none;
            transition: all 0.2s;
        }

        .btn-primary {
            background-color: #2563eb;
            color: white;
        }

        .btn-primary:hover {
            background-color: #1d4ed8;
        }

        .btn-secondary {
            background-color: white;
            color: #0f172a;
            border: 1px solid #e2e8f0;
        }

        .btn-secondary:hover {
            background-color: #f8fafc;
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #0f172a;
            color: white;
            padding: 12px 16px;
            border-radius: 6px;
            font-size: 14px;
            z-index: 3000;
            animation: slideIn 0.3s ease-out;
        }

        .toast.success {
            background-color: #16a34a;
        }

        .toast.error {
            background-color: #dc2626;
        }

        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        @keyframes slideOut {
            from {
                transform: translateX(0);
                opacity: 1;
            }
            to {
                transform: translateX(400px);
                opacity: 0;
            }
        }

        .toast.hide {
            animation: slideOut 0.3s ease-out;
        }
    </style>
</head>
<body>
    <!-- Sidebar -->
    <div class="sidebar" id="sidebar">
        <div class="sidebar-logo">
            <div class="sidebar-logo-icon">K</div>
            <span>Kanban</span>
        </div>

        <nav class="sidebar-nav">
            <button class="sidebar-nav-item active">
                <span class="sidebar-nav-icon">📊</span>
                Overview
            </button>
            <button class="sidebar-nav-item">
                <span class="sidebar-nav-icon">📋</span>
                Board
            </button>
            <button class="sidebar-nav-item">
                <span class="sidebar-nav-icon">📅</span>
                Calendar
            </button>
            <button class="sidebar-nav-item">
                <span class="sidebar-nav-icon">📈</span>
                Reports
            </button>
            <button class="sidebar-nav-item">
                <span class="sidebar-nav-icon">📁</span>
                Files
            </button>
        </nav>

        <div class="sidebar-section">
            <div class="sidebar-section-title">Project Team</div>
            <div class="team-member">
                <div class="avatar">GH</div>
                <span>Gustavo H.</span>
            </div>
            <div class="team-member">
                <div class="avatar" style="background: linear-gradient(135deg, #7c3aed 0%, #6d28d9 100%);">LS</div>
                <span>Luana S.</span>
            </div>
        </div>
    </div>

    <!-- Main Content -->
    <div class="main">
        <!-- Header -->
        <div class="header">
            <div class="header-left">
                <button class="project-selector">
                    📁 E-Commerce Platform ▼
                </button>
                <div class="search-box">
                    <span>🔍</span>
                    <input type="text" id="searchInput" placeholder="Search tasks...">
                </div>
            </div>
            <div class="header-right">
                <button class="icon-btn">🔽</button>
                <button class="icon-btn">⋯</button>
                <button class="btn-new-task" onclick="openModal()">
                    <span>+</span>
                    New Task
                </button>
            </div>
        </div>

        <!-- Content -->
        <div class="content">
            <div class="board">
                <!-- Backlog Column -->
                <div class="column">
                    <div class="column-header">
                        <div class="column-title">
                            <h2>Backlog</h2>
                            <span class="column-count" id="count-backlog">0</span>
                        </div>
                        <button class="column-menu">⋯</button>
                    </div>
                    <div class="tasks-list" id="column-backlog" ondragover="handleDragOver(event)" ondrop="handleDrop(event, 'Backlog')" ondragleave="handleDragLeave(event)">
                        <div class="empty-state">No tasks yet</div>
                    </div>
                    <button class="add-task-btn" onclick="openModal()">+ Add Task</button>
                </div>

                <!-- Development Column -->
                <div class="column">
                    <div class="column-header">
                        <div class="column-title">
                            <h2>Development</h2>
                            <span class="column-count" id="count-desenvolvimento">0</span>
                        </div>
                        <button class="column-menu">⋯</button>
                    </div>
                    <div class="tasks-list" id="column-desenvolvimento" ondragover="handleDragOver(event)" ondrop="handleDrop(event, 'Desenvolvimento')" ondragleave="handleDragLeave(event)">
                        <div class="empty-state">No tasks yet</div>
                    </div>
                    <button class="add-task-btn" onclick="openModal()">+ Add Task</button>
                </div>

                <!-- Done Column -->
                <div class="column">
                    <div class="column-header">
                        <div class="column-title">
                            <h2>Done</h2>
                            <span class="column-count" id="count-concluido">0</span>
                        </div>
                        <button class="column-menu">⋯</button>
                    </div>
                    <div class="tasks-list" id="column-concluido" ondragover="handleDragOver(event)" ondrop="handleDrop(event, 'Concluído')" ondragleave="handleDragLeave(event)">
                        <div class="empty-state">No tasks yet</div>
                    </div>
                    <button class="add-task-btn" onclick="openModal()">+ Add Task</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal -->
    <div class="modal" id="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="modal-title">New Task</h2>
            </div>

            <form id="taskForm" onsubmit="handleSaveTask(event)">
                <div class="form-group">
                    <label for="title">Title *</label>
                    <input type="text" id="title" placeholder="Enter task title" required>
                </div>

                <div class="form-group">
                    <label for="description">Description</label>
                    <textarea id="description" placeholder="Enter task description (optional)"></textarea>
                </div>

                <div class="form-row">
                    <div class="form-group">
                        <label for="priority">Priority</label>
                        <select id="priority">
                            <option value="Média">Medium</option>
                            <option value="Alta">High</option>
                            <option value="Baixa">Low</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label for="dueDate">Due Date</label>
                        <input type="date" id="dueDate">
                    </div>
                </div>

                <div class="form-group">
                    <label for="responsible">Responsible</label>
                    <input type="text" id="responsible" placeholder="Enter responsible person">
                </div>

                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" onclick="closeModal()">Cancel</button>
                    <button type="submit" class="btn btn-primary">Save</button>
                </div>
            </form>
        </div>
    </div>

    <script>
        const STORAGE_KEY = "kanban-tasks";
        const COLUMNS = ["Backlog", "Desenvolvimento", "Concluído"];
        let tasks = [];
        let editingId = null;
        let draggedTaskId = null;
        let filteredTasks = [];

        // Initialize
        document.addEventListener("DOMContentLoaded", () => {
            loadTasks();
            renderTasks();
            setupSearch();
        });

        // Load tasks from localStorage
        function loadTasks() {
            const stored = localStorage.getItem(STORAGE_KEY);
            if (stored) {
                try {
                    tasks = JSON.parse(stored);
                } catch (e) {
                    console.error("Error loading tasks:", e);
                    tasks = [];
                }
            }
        }

        // Save tasks to localStorage
        function saveTasks() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
        }

        // Setup search
        function setupSearch() {
            const searchInput = document.getElementById("searchInput");
            searchInput.addEventListener("input", (e) => {
                const query = e.target.value.toLowerCase();
                if (query) {
                    filteredTasks = tasks.filter(t => 
                        t.title.toLowerCase().includes(query) ||
                        t.description.toLowerCase().includes(query) ||
                        t.responsible.toLowerCase().includes(query)
                    );
                } else {
                    filteredTasks = [];
                }
                renderTasks();
            });
        }

        // Open modal
        function openModal(taskId = null) {
            const modal = document.getElementById("modal");
            const form = document.getElementById("taskForm");
            const title = document.getElementById("modal-title");

            form.reset();
            editingId = null;

            if (taskId) {
                const task = tasks.find(t => t.id === taskId);
                if (task) {
                    editingId = taskId;
                    title.textContent = "Edit Task";
                    document.getElementById("title").value = task.title;
                    document.getElementById("description").value = task.description;
                    document.getElementById("priority").value = task.priority;
                    document.getElementById("dueDate").value = task.dueDate;
                    document.getElementById("responsible").value = task.responsible;
                }
            } else {
                title.textContent = "New Task";
                document.getElementById("priority").value = "Média";
            }

            modal.classList.add("active");
        }

        // Close modal
        function closeModal() {
            const modal = document.getElementById("modal");
            modal.classList.remove("active");
            editingId = null;
        }

        // Save task
        function handleSaveTask(event) {
            event.preventDefault();

            const title = document.getElementById("title").value.trim();
            if (!title) {
                showToast("Title is required", "error");
                return;
            }

            const taskData = {
                title,
                description: document.getElementById("description").value,
                priority: document.getElementById("priority").value,
                dueDate: document.getElementById("dueDate").value,
                responsible: document.getElementById("responsible").value,
            };

            if (editingId) {
                const task = tasks.find(t => t.id === editingId);
                if (task) {
                    Object.assign(task, taskData);
                    showToast("Task updated successfully!", "success");
                }
            } else {
                const newTask = {
                    id: Date.now().toString(),
                    ...taskData,
                    status: "Backlog",
                };
                tasks.push(newTask);
                showToast("Task created successfully!", "success");
            }

            saveTasks();
            renderTasks();
            closeModal();
        }

        // Delete task
        function deleteTask(id) {
            tasks = tasks.filter(t => t.id !== id);
            saveTasks();
            renderTasks();
            showToast("Task deleted!", "success");
        }

        // Drag and Drop
        function handleDragStart(event, taskId) {
            draggedTaskId = taskId;
            event.target.classList.add("dragging");
        }

        function handleDragEnd(event) {
            event.target.classList.remove("dragging");
        }

        function handleDragOver(event) {
            event.preventDefault();
            event.currentTarget.classList.add("drag-over");
        }

        function handleDragLeave(event) {
            event.currentTarget.classList.remove("drag-over");
        }

        function handleDrop(event, status) {
            event.preventDefault();
            event.currentTarget.classList.remove("drag-over");

            if (draggedTaskId) {
                const task = tasks.find(t => t.id === draggedTaskId);
                if (task) {
                    task.status = status;
                    saveTasks();
                    renderTasks();
                    showToast(`Task moved to ${status}`, "success");
                }
            }
            draggedTaskId = null;
        }

        // Render tasks
        function renderTasks() {
            const displayTasks = filteredTasks.length > 0 ? filteredTasks : tasks;

            COLUMNS.forEach(column => {
                const columnId = `column-${column.toLowerCase()}`;
                const countId = `count-${column.toLowerCase()}`;
                const container = document.getElementById(columnId);
                const countElement = document.getElementById(countId);

                const columnTasks = displayTasks.filter(t => t.status === column);
                countElement.textContent = columnTasks.length;

                if (columnTasks.length === 0) {
                    container.innerHTML = '<div class="empty-state">No tasks yet</div>';
                    return;
                }

                container.innerHTML = columnTasks.map(task => {
                    const initials = task.responsible.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2);
                    return `
                        <div class="task-card" draggable="true" ondragstart="handleDragStart(event, '${task.id}')" ondragend="handleDragEnd(event)">
                            <div class="task-header">
                                <div class="task-title">${escapeHtml(task.title)}</div>
                                <div class="task-actions">
                                    <button class="task-btn" onclick="openModal('${task.id}')" title="Edit">✏️</button>
                                    <button class="task-btn task-btn-delete" onclick="deleteTask('${task.id}')" title="Delete">🗑️</button>
                                </div>
                            </div>
                            ${task.description ? `<div class="task-description">${escapeHtml(task.description)}</div>` : ''}
                            <div class="task-meta">
                                <span class="priority-badge priority-${task.priority.toLowerCase()}">${task.priority}</span>
                                ${task.dueDate ? `<span class="due-date ${isOverdue(task.dueDate) ? 'due-date-overdue' : 'due-date-normal'}">📅 ${formatDate(task.dueDate)}</span>` : ''}
                            </div>
                            ${task.responsible ? `
                                <div class="task-footer">
                                    <div class="responsible-avatar" title="${task.responsible}">${initials}</div>
                                </div>
                            ` : ''}
                        </div>
                    `;
                }).join('');
            });
        }

        // Utilities
        function isOverdue(dueDate) {
            if (!dueDate) return false;
            return new Date(dueDate) < new Date();
        }

        function formatDate(dateString) {
            const date = new Date(dateString);
            return date.toLocaleDateString("en-US", { month: 'short', day: 'numeric' });
        }

        function escapeHtml(text) {
            const div = document.createElement("div");
            div.textContent = text;
            return div.innerHTML;
        }

        // Toast
        function showToast(message, type = "success") {
            const toast = document.createElement("div");
            toast.className = `toast ${type}`;
            toast.textContent = message;
            document.body.appendChild(toast);

            setTimeout(() => {
                toast.classList.add("hide");
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        // Close modal when clicking outside
        document.getElementById("modal").addEventListener("click", (event) => {
            if (event.target.id === "modal") {
                closeModal();
            }
        });
    </script>
</body>
</html>

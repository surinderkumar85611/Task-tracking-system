<template>

    <Head title="Project" />
    <div class="dashboard" :class="theme.themeClass">

        <Sidebar />

        <main class="main-content">

            <header class="header">
                <div>
                    <h1>Project Workspace</h1>
                    <p>Manage initiatives, assign operational targets, and track milestones inline.</p>
                </div>

                <div class="header-right">
                    <button class="theme-btn" @click="theme.toggleTheme">
                        {{ theme.isDark ? "☀️" : "🌙" }}
                    </button>

                    <input type="text" placeholder="Search boards..." v-model="search" />

                    <div class="notification-bell-container"
                        v-click-outside="() => notificationStore.showBellDropdown = false">
                        <button class="icon-btn"
                            @click="notificationStore.showBellDropdown = !notificationStore.showBellDropdown">
                            🔔
                            <span v-if="bellCount > 0" class="bell-alert-badge-dot">
                                {{ bellCount }}
                            </span>
                        </button>

                        <div v-if="notificationStore.showBellDropdown" class="notification-dropdown-panel">
                            <div class="notification-dropdown-header">
                                <h3>Urgent Task Alerts</h3>
                            </div>
                            <div class="notification-dropdown-body">
                                <div v-for="task in notificationStore.activeUrgentTasks" :key="task.id"
                                    class="notification-alert-item">
                                    <div class="alert-item-indicator">⚠️</div>
                                    <div class="alert-item-details">
                                        <p class="alert-task-title">{{ task.title }}</p>
                                        <p class="alert-task-time-left"
                                            :style="{ color: notificationStore.getLiveTaskMetrics(task).color }">
                                            Only {{ notificationStore.getLiveTaskMetrics(task).string }} left!
                                        </p>
                                    </div>
                                </div>

                                <div v-for="n in extensionNotifications" :key="n.id" class="notification-alert-item"
                                    style="cursor: pointer;" @click="openFromNotification(n)">
                                    <div class="alert-item-indicator">📩</div>
                                    <div class="alert-item-details">
                                        <p class="alert-task-title">{{ n.message }}</p>
                                    </div>
                                </div>

                                <div v-if="notificationStore.activeUrgentTasks.length === 0 && extensionNotifications.length === 0"
                                    class="notification-empty-state">
                                    🎉 No urgent deadlines right now. Everything is under control!
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="profile-container">
                        <img src="https://i.pravatar.cc/100" class="avatar"
                            @click.stop="showProfileMenu = !showProfileMenu" />
                        <div v-if="showProfileMenu" class="profile-dropdown">
                            <button @click="logout">
                                Logout
                            </button>
                        </div>
                    </div>
                </div>
            </header>

            <section class="stats-grid">
                <div class="stat-card">
                    <h3>In Progress</h3>
                    <h1>{{ getProjectStatusCount('In Progress') }}</h1>
                </div>

                <div class="stat-card">
                    <h3>Completed</h3>
                    <h1>{{ getProjectStatusCount('Completed') }}</h1>
                </div>

                <div class="stat-card">
                    <h3>Planning</h3>
                    <h1>{{ getProjectStatusCount('Planning') }}</h1>
                </div>
            </section>

            <div class="global-actions-bar">
                <button class="monday-btn-primary" @click="openCreateProjectModal">
                    <span class="icon">＋</span> New Project
                </button>

                <!-- <select v-model="selectedActiveProjectFilter" class="project-view-selector">
                    <option :value="null">📁 All Project Folders</option>
                    <option v-for="project in projects" :key="project.id" :value="project.id">
                        {{ project.name }}
                    </option>
                </select> -->
            </div>

            <div class="monday-board-container">
                <div v-if="filteredProjects.length === 0" class="empty-board-state">
                    <h3>No projects found matching current parameters</h3>
                    <button class="monday-btn-secondary" @click="openCreateProjectModal">Create your first
                        board</button>
                </div>

                <div v-for="project in filteredProjects" :key="project.id" class="monday-project-group">

                    <div class="monday-group-header">
                        <div class="group-title-pane">
                            <span class="collapse-arrow">▼</span>
                            <h2 :style="{ borderLeft: `6px solid ${getGroupColor(project.status)}` }">
                                {{ project.name }}
                            </h2>

                            <span class="project-deadline-label">
                                Deadline: {{ formatDateOnly(project.deadline) || 'Not Set' }}
                            </span>
                            <button class="extension-bell-btn" :class="{ pending: project.pending_extension_request }"
                                :title="project.pending_extension_request ? 'Review extension request' : 'No pending extension request'"
                                @click="openExtensionReview(project.id)">
                                🔔<span v-if="project.pending_extension_request" class="ext-badge">1</span>
                            </button>
                           <span class="group-status-tag">{{ getProjectStatus(project) }}</span>

                                <span
                                    v-if="getProjectStatus(project) === 'Completed' && project.deadline"
                                    class="project-completed-date"
                                >
                                    {{ formatDateOnly(project.deadline) }}
                                </span>

                                <p class="group-desc-inline">
                                    — {{ project.description || 'No description added' }}
                                </p>
                        </div>

                        <div class="group-control-actions">
                            <button class="export-btn" @click="exportProject(project)"
                                :disabled="exportingId === project.id">
                                {{ exportingId === project.id ? 'Exporting...' : '📤 Export' }}
                            </button>
                            <button class="monday-btn-primary" @click="openImportModal(project)">
                                📥 Import
                            </button>
                            <button class="action-icon-btn" title="Edit Project Config"
                                @click="openEditProjectModal(project)">✏️ Edit</button>
                            <button class="action-icon-btn delete" title="Drop Project"
                                @click="openDeleteModal(project.id)">🗑️ Delete</button>
                        </div>
                    </div>

                    <div class="monday-table-wrapper"
                        :class="{ 'project-deadline-locked': isProjectDeadlinePassed(project) }"
                        @click.capture="guardProjectDeadline(project, $event)">
                        <table class="monday-editable-table">
                            <thead>
                                <tr>
                                    <th class="col-task">Task Name</th>
                                    <th class="col-updates">Updates</th>
                                    <th class="col-member">Member</th>
                                    <th class="col-status">Status</th>
                                    <th class="col-priority">Priority</th>
                                    <th class="col-duration">Allocated Duration</th>
                                    <th class="col-timer-started">Start Time</th>
                                    <th class="col-due">Due Date</th>
                                    <th class="col-action">Action</th>
                                </tr>
                            </thead>
                            <tbody :disabled="isProjectDeadlinePassed(project)">
                                <tr v-for="task in project.tasks" :key="task.id"
                                    :class="{ 'completed-task-row': task.status === 'Completed' }">
                                    <td class="cell-task">
                                        <input type="text" v-model="task.title" placeholder="Type task description..."
                                            @change="syncTaskRow(task)" class="monday-input-cell" />
                                    </td>
                                    <td class="cell-updates" style="text-align: center; vertical-align: middle;">
                                        <button class="monday-update-icon-btn"
                                            :class="{ 'has-notes': task.notes && task.notes.length > 0 }"
                                            @click="openUpdatesSidebar(task, project)" title="Open task updates">
                                            💬
                                            <span v-if="task.notes && task.notes.length > 0 && !task.is_read"
                                                class="update-indicator-dot"></span>
                                        </button>
                                    </td>
                                    <td class="cell-member" style="position: relative; padding: 0;">

                                        <div class="monday-owner-cell-trigger"
                                            @click.stop="toggleAssigneeDropdown(task.id, $event)">
                                            <div v-if="task.member_id && task.member_id.length > 0"
                                                class="avatar-overlap-stack">
                                                <div v-for="(mId, idx) in task.member_id" :key="mId"
                                                    class="monday-circle-avatar" :style="{ zIndex: 10 - idx }"
                                                    :title="getMemberFullName(project, mId)">
                                                    {{ getMemberInitials(project, mId) }}
                                                </div>
                                            </div>
                                            <div v-else class="avatar-placeholder-blank">
                                                <div class="blank-avatar-icon">👤</div>
                                            </div>
                                        </div>

                                        <div v-if="activeAssigneeDropdownTaskId === task.id"
                                            class="monday-popup-modal-panel"
                                            :style="{ top: dropdownPosition.top, left: dropdownPosition.left }"
                                            v-click-outside="closeAssigneeDropdown">

                                            <div class="modal-pills-row">
                                                <div v-for="mId in task.member_id" :key="mId" class="member-pill-badge">
                                                    <span class="pill-avatar-dot">{{ getMemberInitials(project, mId)
                                                    }}</span>
                                                    <span class="pill-name-text">{{ getMemberFirstNameOnly(project, mId)
                                                    }}</span>
                                                    <span class="pill-remove-btn"
                                                        @click.stop="toggleMemberAssignment(task, mId)">×</span>
                                                </div>
                                                <div v-if="!task.member_id || task.member_id.length === 0"
                                                    class="no-assignees-hint">
                                                    No owners assigned
                                                </div>
                                            </div>

                                            <div class="modal-search-wrapper">
                                                <span class="search-magnifier-icon">🔍</span>
                                                <input type="text" v-model="memberSearchQuery"
                                                    placeholder="Search names, roles or teams"
                                                    class="modal-search-input" @click.stop />
                                                <span class="search-info-bubble">ℹ️</span>
                                            </div>

                                            <div class="modal-section-title">Suggested people</div>
                                            <div class="modal-list-scrollway">
                                                <div v-for="member in filterScopeMembers(project)" :key="member.id"
                                                    class="modal-user-row-item"
                                                    :class="{ 'is-already-selected': isMemberAssigned(task, member.id) }"
                                                    @click.stop="toggleMemberAssignment(task, member.id)">

                                                    <div class="row-user-avatar">
                                                        {{ member.first_name?.charAt(0).toUpperCase() || 'M' }}
                                                    </div>
                                                    <div class="row-user-info">
                                                        <span class="row-fullname">{{ member.first_name }} {{
                                                            member.last_name }}</span>
                                                    </div>
                                                    <div v-if="isMemberAssigned(task, member.id)"
                                                        class="row-selection-checkmark">
                                                        ✓
                                                    </div>
                                                </div>
                                                <div v-if="filterScopeMembers(project).length === 0"
                                                    class="empty-search-fallback">
                                                    No matching members found
                                                </div>
                                            </div>

                                            <div class="modal-action-footer">
                                                <div class="footer-notification-info">
                                                    <span class="footer-bell-icon">🔔</span>
                                                    <span class="footer-alert-text">Assignees will be notified</span>
                                                </div>
                                                <button class="footer-mute-action-btn" @click.stop>Mute</button>
                                            </div>
                                        </div>
                                    </td>
                                    <td class="cell-status" :class="getStatusLabelClass(task.status)">
                                        <select v-model="task.status" @change="syncTaskRow(task)"
                                            class="monday-status-dropdown">
                                            <option value="Todo">Todo</option>
                                            <option value="In Progress">In Progress</option>
                                            <option value="Completed">Completed</option>
                                        </select>
                                    </td>
                                    <td class="cell-priority" :class="getPriorityLabelClass(task.priority)">
                                        <select v-model="task.priority" @change="syncTaskRow(task)"
                                            class="monday-priority-dropdown">
                                            <option value="Low">Low</option>
                                            <option value="Medium">Medium</option>
                                            <option value="High">High</option>
                                        </select>
                                    </td>
                                    <td class="cell-duration">
                                        <select v-model="task.allocated_duration"
                                            @change="handleTimerDurationChange(task)" class="table-duration-dropdown">
                                            <option :value="null">None</option>
                                            <option :value="15">15 Mins</option>
                                            <option :value="30">30 Mins</option>
                                            <option :value="60">1 Hour</option>
                                            <option :value="120">2 Hours</option>
                                            <option :value="240">4 Hours</option>
                                            <option :value="480">8 Hours</option>
                                        </select>
                                    </td>
                                    <td class="cell-start">
                                        <div class="timer-cell-wrapper">
                                            <div v-if="task.status !== 'Completed' && task.allocated_duration && task.timer_started_at"
                                                class="timer-active-container">
                                                <div class="table-progress-track">
                                                    <div class="table-progress-fill" :style="{
                                                        width: getTimerMetrics(task).percentage + '%',
                                                        backgroundColor: getTimerMetrics(task).color
                                                    }"></div>
                                                </div>
                                                <span class="table-countdown-text"
                                                    :style="{ color: getTimerMetrics(task).color }">
                                                    ⏳ {{ getTimerMetrics(task).string }}
                                                </span>
                                            </div>
                                            <div v-else class="timer-empty-label">
                                                {{ task.status === 'Completed' ? '✅ Completed' : '—' }}
                                            </div>
                                        </div>
                                    </td>

                                    <td class="cell-due">
                                        <input type="date" v-model="task.due_date" @change="syncTaskRow(task)"
                                            class="monday-date-cell" />
                                    </td>
                                    <td class="cell-action">
                                        <button v-if="task.status !== 'Completed'"
                                            @click="removeTaskRow(task.id, project)" title="Delete task">
                                            🗑
                                        </button>

                                        <button v-else-if="!task.review || !task.review.trim()" class="review-btn"
                                            @click.stop="openReviewModal(task)">
                                            Review
                                        </button>

                                        <button v-else class="reviewed-btn" @click.stop="openReviewModal(task)">
                                            ✓ Reviewed
                                        </button>

                                    </td>
                                </tr>

                                <tr class="append-fast-row"
                                    :class="{ 'deadline-locked-row': isProjectDeadlinePassed(project) }">
                                    <td colspan="9">
                                        <div class="add-row-placeholder" @click="appendNewEmptyTask(project)">
                                            <span class="plus-sign">
                                                {{ isProjectDeadlinePassed(project) ? '🔒' : '＋' }}
                                            </span>

                                            {{
                                                isProjectDeadlinePassed(project)
                                                    ? 'Project deadline reached — update deadline to continue'
                                                    : 'Add a new task to this project...'
                                            }}
                                        </div>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <div v-if="showCreateProjectModal" class="modal-overlay" @click.self="showCreateProjectModal = false">
                <div class="monday-modal">
                    <div class="modal-head">
                        <h2>Create Project Board</h2>
                        <button class="close-modal-x" @click="showCreateProjectModal = false">✕</button>
                    </div>

                    <div class="modal-body-form">
                        <div class="monday-field-group">
                            <label>Project Title</label>
                            <input v-model="form.name" type="text" placeholder="e.g., Login Page Redesign" />
                        </div>

                        <div class="monday-field-group">
                            <label>Status</label>
                            <select v-model="form.status">
                                <option>Planning</option>
                                <option>In Progress</option>
                                <option>Completed</option>
                            </select>
                        </div>

                        <div class="monday-field-group">
                            <label>Target Deadline</label>
                            <input v-model="form.deadline" type="date" />
                        </div>

                        <div class="monday-field-group">
                            <label>Assign Team Leader</label>
                            <select v-model="form.team_leader_id">
                                <option value="">Select Team Leader</option>
                                <option v-for="leader in teamLeaders" :key="leader.id" :value="leader.id">
                                    {{ leader.first_name }} {{ leader.last_name }} ({{ leader.team_members?.length || 0
                                    }} Members)
                                </option>
                            </select>
                        </div>

                        <div class="monday-field-group full-row">
                            <label>Description Brief</label>
                            <textarea v-model="form.description" placeholder="Summarize goals..."></textarea>
                        </div>
                    </div>

                    <div class="monday-modal-footer">
                        <button class="btn-flat-cancel" @click="showCreateProjectModal = false">Cancel</button>
                        <button class="monday-btn-primary" @click="handleCreateProject">Save Board</button>
                    </div>
                </div>
            </div>

            <div v-if="showEditModal" class="modal-overlay" @click.self="showEditModal = false">
                <div class="monday-modal">
                    <div class="modal-head">
                        <h2>Modify Board Settings</h2>
                        <button class="close-modal-x" @click="showEditModal = false">✕</button>
                    </div>

                    <div class="modal-body-form" v-if="editingProject">
                        <div class="monday-field-group">
                            <label>Board Title</label>
                            <input v-model="editingProject.name" />
                        </div>
                        <div class="monday-field-group">
                            <label>Status Flag</label>
                            <select v-model="editingProject.status">
                                <option>Planning</option>
                                <option>In Progress</option>
                                <option>Completed</option>
                            </select>
                        </div>
                        <div class="monday-field-group">
                            <label>Target Delivery Date</label>
                            <input type="date" v-model="editingProject.deadline" />
                        </div>
                        <div class="monday-field-group full-row">
                            <label>Description Brief</label>
                            <textarea v-model="editingProject.description"></textarea>
                        </div>
                    </div>

                    <div class="monday-modal-footer">
                        <button class="btn-flat-cancel" @click="showEditModal = false">Dismiss</button>
                        <button class="monday-btn-primary" @click="updateProject">Apply Adjustments</button>
                    </div>
                </div>
            </div>

            <div v-if="showDeleteModal" class="modal-overlay" @click.self="closeDeleteProjectModal">
                <div class="monday-modal confirmation-variant">
                    <h3>Confirm Board Deletion</h3>
                    <p>
                        Are you absolute in your intent to drop this project tracking sheet? This operation will
                        instantly clear any nested task matrix records permanently.
                    </p>

                    <div class="delete-verification-wrapper" style="margin: 16px 0; text-align: left;">
                        <label style="color: #e1e3e7; font-size: 13px; display: block; margin-bottom: 6px;">
                            Type <strong style="color: #ef4444; user-select: none;">{{ selectedProjectName }}</strong>
                            to confirm:
                        </label>
                        <input type="text" v-model="confirmProjectName" placeholder="Enter exact project name"
                            style="background-color: #151521; border: 1px solid #4a4e69; color: #ffffff; border-radius: 4px; padding: 8px 12px; font-size: 13px; width: 100%; outline: none;"
                            @keyup.enter="isDeleteMatching && deleteProject()" />
                    </div>

                    <div class="monday-modal-footer">
                        <button class="btn-flat-cancel" @click="closeDeleteProjectModal">Cancel</button>
                        <button class="monday-btn-danger" :disabled="!isDeleteMatching"
                            :style="{ opacity: isDeleteMatching ? 1 : 0.4, cursor: isDeleteMatching ? 'pointer' : 'not-allowed' }"
                            @click="deleteProject">
                            Confirm
                        </button>
                    </div>
                </div>
            </div>

            <div class="updates-sidebar-overlay" :class="{ 'open': showUpdatesSidebarPane }"
                @click="closeUpdatesSidebar">
                <div class="updates-sidebar-panel" @click.stop>
                    <div class="sidebar-panel-header">
                        <div class="panel-header-left">
                            <span class="panel-task-icon">📋</span>
                            <div>
                                <h2>{{ activeTaskForUpdates?.title || 'Task Updates' }}</h2>
                                <p class="panel-subtitle">Project: {{ activeProjectForUpdates?.name }}</p>
                            </div>
                        </div>
                        <button class="close-panel-btn" @click="closeUpdatesSidebar">✕</button>
                    </div>

                    <div class="sidebar-panel-body">
                        <div class="notes-display-box">
                            <label>📌 Updates Timeline</label>

                            <div ref="messagesContainer"
                                v-if="activeTaskForUpdates?.notes && activeTaskForUpdates.notes.length > 0"
                                class="messages-thread-wrapper">

                                <div v-for="(note, index) in activeTaskForUpdates.notes" :key="note.id || index"
                                    class="chat-message" :class="{ 'has-reply': note.reply_to }">

                                    <div class="chat-bubble-meta">

                                        <span class="chat-bubble-author">

                                            <span class="monday-circle-avatar chat-variant">
                                                {{ note.sender ? note.sender.charAt(0).toUpperCase() : 'A' }}
                                            </span>

                                            <span class="chat-author-name">
                                                {{ note.sender || 'System User' }}
                                            </span>

                                        </span>

                                        <span class="chat-bubble-time">
                                            {{ formatDate(note.created_at) }}
                                        </span>

                                    </div>

                                    <div v-if="note.reply_to" class="reply-reference">

                                        <div class="reply-box">

                                            <template v-if="getReplyMessage(note.reply_to)">

                                                <div class="reply-author">
                                                    {{ getReplyMessage(note.reply_to).sender }}
                                                </div>

                                                <div class="reply-text"
                                                    v-html="getReplyPreview(getReplyMessage(note.reply_to).text)"></div>

                                            </template>

                                        </div>

                                    </div>

                                    <div class="chat-bubble-body ck-content" v-html="note.text"></div>

                                    <div class="reaction-summary">

                                        <div v-for="(users, emoji) in (note.reactions || {})" :key="emoji"
                                            class="reaction-wrapper">

                                            <button v-if="Array.isArray(users) && users.length" class="reaction-chip"
                                                @click="addReaction(note, emoji)">
                                                {{ emoji }} {{ users.length }}
                                            </button>

                                            <div class="reaction-tooltip">

                                                <div class="tooltip-title">
                                                    Reacted by
                                                </div>

                                                <div v-for="user in users" :key="user.user_id" class="tooltip-user">
                                                    {{ user.user }}
                                                </div>

                                            </div>

                                        </div>

                                    </div>

                                    <div class="message-hover-actions">

                                        <div class="reaction-picker">

                                            <button v-for="emoji in ['👍', '❤️', '😂', '🎉', '😮', '😢']" :key="emoji"
                                                @click="addReaction(note, emoji)">
                                                {{ emoji }}
                                            </button>

                                        </div>

                                        <button class="reply-btn" @click="startReply(note)">
                                            ↩ Reply
                                        </button>

                                    </div>

                                </div>

                            </div>

                            <div v-else class="notes-empty">
                                💬 No updates logged yet. Start the conversation by writing an update below!
                            </div>
                        </div>
                        <div v-if="replyingTo" class="replying-box">

                            Replying to:
                            <b>{{ replyingTo.sender }}</b>

                            <button @click="cancelReply">
                                ✕
                            </button>

                        </div>
                        <div class="notes-editor-section">
                            <label for="task-textarea">Write a new update or modify directions:</label>

                            <div class="editor-modal-canvas-frame"
                                style="width: 100%; min-height: 200px; display: block; background-color: #151521;">

                                <ckeditor :editor="editor" v-model="updatesDraftText" :config="editorConfig" />

                            </div>

                        </div>
                    </div>

                    <div class="sidebar-panel-footer">
                        <button class="btn-flat-cancel" @click="closeUpdatesSidebar">Close</button>
                        <button class="monday-btn-primary" @click="saveTaskNotesUpdate">Update Status Box</button>
                    </div>
                </div>
            </div>

            <div v-if="showReviewModal" class="modal-overlay">
                <div class="review-modal">

                    <h2>Task Review</h2>

                    <textarea v-model="reviewText" placeholder="Write review..."></textarea>

                    <div class="modal-actions">

                        <button class="cancel-btn" @click="closeReviewModal">
                            Cancel
                        </button>

                        <button class="save-btn" @click="saveReview">
                            Save Review
                        </button>

                    </div>

                </div>
            </div>

            <div v-if="showExtensionReview" class="modal-overlay" @click.self="closeExtensionReview">
                <div class="monday-modal">
                    <div class="modal-head">
                        <h2>Deadline Extension Request</h2>
                        <button class="close-modal-x" @click="closeExtensionReview">✕</button>
                    </div>

                    <div class="modal-body-form" v-if="reviewProject">
                        <template v-if="pendingRequest">
                            <div class="monday-field-group full-row">
                                <label>Project</label>
                                <input :value="reviewProject.name" disabled />
                            </div>

                            <div class="monday-field-group">
                                <label>Requested By</label>
                                <input :value="requesterName(pendingRequest)" disabled />
                            </div>

                            <div class="monday-field-group">
                                <label>Current Deadline</label>
                                <input :value="formatDateOnly(reviewProject.deadline)" disabled />
                            </div>

                            <div class="monday-field-group full-row">
                                <label>Requested New Deadline</label>
                                <input :value="formatDateOnly(pendingRequest.requested_deadline)" disabled />
                            </div>

                            <div class="monday-field-group full-row">
                                <label>Reason</label>
                                <textarea :value="pendingRequest.reason || 'No reason provided'" disabled></textarea>
                            </div>

                            <div v-if="rejectMode" class="monday-field-group full-row">
                                <label>Reason for rejection</label>
                                <select v-model="rejectionReason">
                                    <option value="" disabled>Select a reason</option>
                                    <option v-for="r in rejectionReasons" :key="r" :value="r">{{ r }}</option>
                                </select>
                            </div>
                        </template>

                        <p v-else class="group-desc-inline full-row-note">
                            No pending extension request for this project.
                        </p>
                    </div>

                    <div class="monday-modal-footer" v-if="pendingRequest && !rejectMode">
                        <button class="monday-btn-danger" @click="startReject">✕ Reject</button>
                        <button class="monday-btn-primary" @click="decideExtension('approve')">✓ Approve</button>
                    </div>
                    <div class="monday-modal-footer" v-else-if="pendingRequest && rejectMode">
                        <button class="btn-flat-cancel" @click="cancelReject">Back</button>
                        <button class="monday-btn-danger" :disabled="!rejectionReason"
                            :style="{ opacity: rejectionReason ? 1 : 0.4, cursor: rejectionReason ? 'pointer' : 'not-allowed' }"
                            @click="decideExtension('reject')">Confirm Reject</button>
                    </div>
                    <div class="monday-modal-footer" v-else>
                        <button class="btn-flat-cancel" @click="closeExtensionReview">Close</button>
                    </div>
                </div>
            </div>

            <div v-if="showImportModal" class="modal-backdrop">
                <div class="modal-custom-card mapping-modal-card">

                    <div class="modal-custom-header">
                        <h3>Import Tasks via Excel File</h3>
                        <button class="modal-close-cross-btn"
                            @click="showImportModal = false; showMappingStep = false;">×</button>
                    </div>

                    <div class="modal-custom-body">
                        <div v-if="!showMappingStep" class="upload-dropzone-box">
                            <p class="mapping-description-text">Select a spreadsheet file (.xlsx, .xls, .csv) to pull
                                task lists directly into your board.</p>
                            <input type="file" accept=".xlsx,.xls,.csv" @change="handleFileUpload"
                                class="modal-input-file-field" />
                        </div>

                        <div v-else class="mapping-flow-form">

                            <h3>Map Spreadsheet Columns</h3>

                            <div class="mapping-table">

                                <div class="mapping-row mapping-header">
                                    <div>Task Table Field</div>
                                    <div>Excel Column</div>
                                </div>

                                <div v-for="field in targetSchemaFields" :key="field.key" class="mapping-row">
                                    <div class="mapping-left">
                                        {{ field.label }}
                                    </div>

                                    <div class="mapping-right">

                                        <select v-model="mapping[field.key]" class="modal-input-select">
                                            <option value="">
                                                Ignore this field
                                            </option>

                                            <option v-for="header in uploadedHeaders" :key="header" :value="header">
                                                {{ header }}
                                            </option>

                                        </select>

                                    </div>
                                </div>

                            </div>

                        </div>
                    </div>

                    <div class="modal-custom-footer">
                        <button class="cancel-modal-btn"
                            @click="showImportModal = false; showMappingStep = false;">Cancel</button>
                        <button v-if="showMappingStep" class="confirm-modal-btn import-execute-btn" @click="importTasks"
                            :disabled="!mapping.title">
                            Run Task Import
                        </button>
                    </div>

                </div>
            </div>
        </main>
    </div>
</template>

<script setup>
import { reactive, ref, computed, onMounted, onBeforeUnmount, watch, nextTick } from "vue";
import { router, usePage } from "@inertiajs/vue3";
import axios from "axios";
import { useToast } from "vue-toastification";
import Sidebar from "./components/Sidebar.vue";
import { useThemeStore } from "../stores/theme";
import { useNotificationStore } from '@/stores/notificationStore';
import * as XLSX from 'xlsx';
import { Head } from '@inertiajs/vue3';
import {
    ClassicEditor,
    Essentials,
    Paragraph,
    Bold,
    Italic,
    Underline,
    Heading,
    Link,
    List,
    BlockQuote,

    Image,
    ImageToolbar,
    ImageUpload,
    ImageResize,

    MediaEmbed,

    Table,
    TableToolbar,

    Alignment,
    Font,
    Indent,

    SourceEditing
} from 'ckeditor5';
import { Ckeditor } from '@ckeditor/ckeditor5-vue';
class LaravelUploadAdapter {

    constructor(loader) {
        this.loader = loader;
    }


    upload() {

        return this.loader.file.then(file => {

            const data = new FormData();

            data.append('upload', file);


            return fetch('/ckeditor/upload', {

                method: 'POST',

                headers: {
                    'X-CSRF-TOKEN':
                        document.querySelector(
                            'meta[name="csrf-token"]'
                        ).content
                },

                body: data

            })
                .then(res => res.json())
                .then(res => {

                    return {
                        default: res.url
                    };

                });

        });
    }


    abort() { }

}
function uploadPlugin(editor) {

    editor.plugins
        .get('FileRepository')
        .createUploadAdapter = loader => {

            return new LaravelUploadAdapter(loader);

        };

}

const theme = useThemeStore();
const toast = useToast();
const page = usePage();
const notificationStore = useNotificationStore();
const editor = ClassicEditor;
const ckeditor = Ckeditor;
const editorConfig = {

    licenseKey: 'GPL',

    heading: {
        options: [
            {
                model: 'paragraph',
                title: 'Paragraph',
                class: 'ck-heading_paragraph'
            },
            {
                model: 'heading1',
                view: 'h1',
                title: 'Heading 1',
                class: 'ck-heading_heading1'
            },
            {
                model: 'heading2',
                view: 'h2',
                title: 'Heading 2',
                class: 'ck-heading_heading2'
            },
            {
                model: 'heading3',
                view: 'h3',
                title: 'Heading 3',
                class: 'ck-heading_heading3'
            }
        ]
    },

    extraPlugins: [
        uploadPlugin
    ],

    plugins: [

        Essentials,
        Paragraph,

        Bold,
        Italic,
        Underline,

        Heading,
        Link,
        List,
        BlockQuote,

        Image,
        ImageToolbar,
        ImageUpload,
        ImageResize,

        MediaEmbed,

        Table,
        TableToolbar,

        Alignment,
        Font,
        Indent,

        SourceEditing
    ],

    toolbar: {
        items: [
            'undo',
            'redo',

            '|',

            'heading',

            '|',

            'fontFamily',
            'fontSize',

            '|',

            'fontColor',
            'fontBackgroundColor',

            '|',

            'bold',
            'italic',
            'underline',

            '|',

            'alignment',

            '|',

            'link',

            '|',

            'bulletedList',
            'numberedList',

            '|',

            'insertImage',

            '|',

            'insertTable',

            '|',

            'blockQuote',

            '|',

            'sourceEditing'
        ],
        shouldNotGroupWhenFull: false
    },


    image: {

        toolbar: [
            'imageTextAlternative',
            'imageResize',
            'imageStyle:inline',
            'imageStyle:block'
        ]

    },

    table: {
        contentToolbar: [
            'tableColumn',
            'tableRow',
            'mergeTableCells'
        ]
    },
    simpleUpload: {

        uploadUrl: '/ckeditor/upload',

        headers: {

            'X-CSRF-TOKEN':
                document.querySelector(
                    'meta[name="csrf-token"]'
                ).content

        }

    }

};

const props = defineProps({
    projects: { type: Array, default: () => [] },
    teamLeaders: { type: Array, default: () => [] },
});

const exportProject = (project) => {
    window.location.href = `/project/${project.id}/export`;
};

const search = ref("");
const showProfileMenu = ref(false);
const showCreateProjectModal = ref(false);
const selectedActiveProjectFilter = ref(null);
const currentTimeLiveTick = ref(Date.now());

const showReviewModal = ref(false);
const reviewText = ref("");
const selectedReviewTask = ref(null);

const openReviewModal = (task) => {

    selectedReviewTask.value = task;

    reviewText.value = task.review || "";

    showReviewModal.value = true;
};

const closeReviewModal = () => {

    showReviewModal.value = false;

    selectedReviewTask.value = null;

    reviewText.value = "";
};

const saveReview = () => {
    const review = reviewText.value.trim();

    if (!review) {
        toast.error("Please enter a review before saving.");
        return;
    }

    const taskId = selectedReviewTask.value.id;

    router.put(
        `/task/${taskId}`,
        {
            review: review,
        },
        {
            preserveScroll: true,
            onSuccess: () => {
                selectedReviewTask.value.review = review;
                toast.success("Review saved successfully.");
                closeReviewModal();
            },

            onError: (errors) => {
                console.error("Review save error:", errors);
                toast.error("Failed to save review.");
            }
        }
    );
};

const form = reactive({
    name: "",
    status: "Planning",
    deadline: "",
    description: "",
    team_leader_id: "",
});

const isAdmin = computed(() => page.props.auth?.user?.role === 'admin' || true);

const projectsData = computed(() => props.projects || []);

const filteredProjects = computed(() => {
    return projectsData.value.filter(project => {
        const matchesSearch = project.name?.toLowerCase().includes(search.value.toLowerCase());
        const matchesProjectFilter = selectedActiveProjectFilter.value ? project.id === selectedActiveProjectFilter.value : true;
        return matchesSearch && matchesProjectFilter;
    });
});

watch(() => projectsData.value, (newVal) => {
    notificationStore.setProjectsSource(newVal);
}, { deep: true });

const openCreateProjectModal = () => {
    if (!props.teamLeaders.length) {

        toast.error(
            "No Team Leaders exist. Please create a Team Leader first."
        );

        setTimeout(() => {
            router.visit('/member');
        }, 2500);

        return;
    }
    showCreateProjectModal.value = true;
};

const handleCreateProject = () => {
    router.post("/project", form, {
        preserveScroll: true,
        onSuccess: () => {
            showCreateProjectModal.value = false;
            form.name = "";
            form.status = "Planning";
            form.deadline = "";
            form.description = "";
            form.team_leader_id = "";
        },
        onError: () => { toast.error("Deployment failed. Check fields."); }
    });
};

const getGroupColor = (status) => {
    switch (status) {
        case 'In Progress': return '#3b82f6';
        case 'Completed': return '#00c875';
        case 'Planning': return '#fbbf24';
        default: return '#c4c4c4';
    }
};

const getStatusLabelClass = (status) => {
    if (!status) return 'status-todo';
    return 'status-' + status.toLowerCase().replace(/\s+/g, '-');
};

const getPriorityLabelClass = (priority) => {
    if (!priority) return 'priority-low';
    return 'priority-' + priority.toLowerCase();
};

const getProjectScopeMembers = (project) => {
    if (!project || !project.team_leader) return [];
    const leader = project.team_leader;
    const assets = leader.team_members || [];

    if (isAdmin.value) {
        const managerNode = { id: leader.id, first_name: leader.first_name, last_name: " (TL)" };
        return [managerNode, ...assets];
    }
    return assets;
};

const isProjectDeadlinePassed = (project) => {
    if (!project?.deadline) {
        return false;
    }

    const today = new Date();
    today.setHours(0, 0, 0, 0);

    const deadline = new Date(`${project.deadline}T00:00:00`);
    deadline.setHours(0, 0, 0, 0);

    return today > deadline;
};
const getProjectStatus = (project) => {
    const tasks = project.tasks || [];

    // Keep the existing status if there are no tasks
    if (tasks.length === 0) {
        return project.status;
    }

    const hasCompletedTask = tasks.some(task =>
        String(task.status || "").trim().toLowerCase() === "completed"
    );

    const allTasksStartedOrCompleted = tasks.every(task => {
        const status = String(task.status || "").trim().toLowerCase();

        return status === "completed" || status === "in progress";
    });

    // A project is completed only when its deadline has passed,
    // at least one task is completed, and no task is still Todo.
    if (
        isProjectDeadlinePassed(project) &&
        hasCompletedTask &&
        allTasksStartedOrCompleted
    ) {
        return "Completed";
    }

    return project.status === "Planning" ? "Planning" : "In Progress";
};

const getProjectStatusCount = (status) => {
    return projectsData.value.filter(project =>
        getProjectStatus(project) === status
    ).length;
};
const guardProjectDeadline = (project, event) => {
    if (!isProjectDeadlinePassed(project)) {
        return;
    }

    event.preventDefault();
    event.stopPropagation();
    toast.error("Please update the project deadline to continue.");
};

const appendNewEmptyTask = (project) => {

    if (isProjectDeadlinePassed(project)) {
        toast.error("Please update the project deadline to continue.");
        return;
    }

    const rawPayload = {
        workspace_id: project.workspace_id,
        project_id: project.id,
        title: "New Item Row",
        member_id: [],
        priority: "Medium",
        status: "Todo",
        deadline: new Date().toISOString().slice(0, 10),
        allocated_duration: null,
        timer_started_at: null,
    };

    router.post("/task", rawPayload, {
        preserveScroll: true,
        onSuccess: () => { },
        onError: () => {
            toast.error("An error occurred trying to initialize task template.");
        }
    });
};

const syncTaskRow = (task) => {
    if (!task.title || task.title.trim() === '') {
        task.title = "Untitled Task";
    }

    const updatePayload = {
        id: task.id,
        project_id: task.project_id,
        title: task.title,
        member_id: task.member_id,
        status: task.status,
        priority: task.priority,
        deadline: task.due_date,
        allocated_duration: task.allocated_duration,
        timer_started_at: task.timer_started_at
    };

    router.put(`/task/${task.id}`, updatePayload, {
        preserveScroll: true,
        onError: () => { toast.error("Sync error: Failed to save edits to server."); }
    });
};

const removeTaskRow = (taskId, project) => {
    router.delete(`/task/${taskId}`, {
        preserveScroll: true,
        onSuccess: () => {
            project.tasks = project.tasks.filter(t => t.id !== taskId);
        },
        onError: () => { toast.error("Failed to delete task."); }
    });
};

const handleTimerDurationChange = (task) => {
    if (!task.allocated_duration) {
        task.timer_started_at = null;
    } else {
        const now = new Date();
        const year = now.getFullYear();
        const month = String(now.getMonth() + 1).padStart(2, '0');
        const day = String(now.getDate()).padStart(2, '0');
        const hours = String(now.getHours()).padStart(2, '0');
        const minutes = String(now.getMinutes()).padStart(2, '0');
        const seconds = String(now.getSeconds()).padStart(2, '0');

        task.timer_started_at = `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`;
    }
    syncTaskRow(task);
};

const getTimerMetrics = (task) => {
    if (task.status === "Completed") {
        return {
            percentage: 100,
            string: "Completed",
            color: "#00c875",
        };
    }

    if (!task.allocated_duration || !task.timer_started_at) {
        return {
            percentage: 0,
            string: "00:00",
            color: "#7e8299",
        };
    }

    const startTimestamp = new Date(task.timer_started_at).getTime();
    const totalDurationMs = task.allocated_duration * 60 * 1000;
    const endTimestamp = startTimestamp + totalDurationMs;

    const remainingMs = endTimestamp - currentTimeLiveTick.value;

    if (remainingMs <= 0) {
        return { percentage: 100, string: "Done", color: "#00c875" };
    }

    const elapsedMs = currentTimeLiveTick.value - startTimestamp;
    const progressPercent = Math.min((elapsedMs / totalDurationMs) * 100, 100);

    const totalSeconds = Math.floor(remainingMs / 1000);
    const hours = Math.floor(totalSeconds / 3600);
    const minutes = Math.floor((totalSeconds % 3600) / 60);
    const seconds = totalSeconds % 60;

    let displayString = "";
    if (hours > 0) displayString += `${hours}h `;
    displayString += `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;

    let barColor = "#00c875";
    const fifteenMinutesMs = 15 * 60 * 1000;

    if (remainingMs <= fifteenMinutesMs) {
        barColor = "#ef4444";
    } else if (progressPercent > 50) {
        barColor = "#fbbf24";
    }

    return {
        percentage: progressPercent,
        string: displayString,
        color: barColor
    };
};

const showEditModal = ref(false);
const editingProject = ref(null);
const openEditProjectModal = (project) => {
    editingProject.value = { ...project };
    showEditModal.value = true;
};

const updateProject = () => {
    router.put(`/project/${editingProject.value.id}`, editingProject.value, {
        preserveScroll: true,
        onSuccess: () => {
            showEditModal.value = false;
        },
        onError: () => { toast.error("Failed to update project settings."); }
    });
};

const showDeleteModal = ref(false);
const selectedProjectId = ref(null);
const selectedProjectName = ref("");
const confirmProjectName = ref("");

const isDeleteMatching = computed(() => {
    return confirmProjectName.value.trim() === selectedProjectName.value;
});

const openDeleteModal = (id) => {
    selectedProjectId.value = id;

    const targetProject = projectsData.value.find(p => p.id === id);
    selectedProjectName.value = targetProject ? targetProject.name : "";

    confirmProjectName.value = "";
    showDeleteModal.value = true;
};

const closeDeleteProjectModal = () => {
    showDeleteModal.value = false;
    selectedProjectId.value = null;
    selectedProjectName.value = "";
    confirmProjectName.value = "";
};

const deleteProject = () => {
    if (!isDeleteMatching.value) return;

    router.delete(`/project/${selectedProjectId.value}`, {
        preserveScroll: true,
        onSuccess: () => {
            closeDeleteProjectModal();
            toast.success("Project deleted successfully.");
        },
        onError: () => { toast.error("Failed to remove project from core registry."); }
    });
};

const showUpdatesSidebarPane = ref(false);
const activeTaskForUpdates = ref(null);
const activeProjectForUpdates = ref(null);
const updatesDraftText = ref("");
const messagesContainer = ref(null);
const replyingTo = ref(null);
const openUpdatesSidebar = async (task, project) => {

    activeTaskForUpdates.value = task;
    activeProjectForUpdates.value = project;
    updatesDraftText.value = "";
    replyingTo.value = null;

    await nextTick();

    if (messagesContainer.value) {
        messagesContainer.value.scrollTop = 0;
    }

    showUpdatesSidebarPane.value = true;

    task.is_read = true;

    notificationStore.setProjectsSource(projectsData.value);

    const updatePayload = {
        id: task.id,
        project_id: task.project_id,
        title: task.title,
        member_id: task.member_id,
        status: task.status,
        priority: task.priority,
        deadline: task.due_date || task.deadline,
        allocated_duration: task.allocated_duration,
        timer_started_at: task.timer_started_at,
        is_read: true
    };

    router.put(`/task/${task.id}`, updatePayload, {
        preserveScroll: true,
        onError: () => {
            console.error("Failed to persist notification read status to server.");
        }
    });
};

const closeUpdatesSidebar = () => {
    showUpdatesSidebarPane.value = false;
    activeTaskForUpdates.value = null;
    activeProjectForUpdates.value = null;
    updatesDraftText.value = "";
};

let clockInterval = null;
onMounted(() => {
    clockInterval = setInterval(() => {
        currentTimeLiveTick.value = Date.now();
    }, 1000);
    notificationStore.setProjectsSource(projectsData.value);
});
onBeforeUnmount(() => {
    if (clockInterval) clearInterval(clockInterval);
});
const startReply = (note) => {
    replyingTo.value = note;
};

const cancelReply = () => {
    replyingTo.value = null;
};
const saveTaskNotesUpdate = () => {
    if (!activeTaskForUpdates.value || !updatesDraftText.value.trim()) return;

    const messageText = updatesDraftText.value.trim();

    const syncPayload = {
        id: activeTaskForUpdates.value.id,
        project_id: activeTaskForUpdates.value.project_id,
        title: activeTaskForUpdates.value.title,
        member_id: activeTaskForUpdates.value.member_id,
        status: activeTaskForUpdates.value.status,
        priority: activeTaskForUpdates.value.priority,
        deadline: activeTaskForUpdates.value.deadline,

        notes: messageText,

        reply_to: replyingTo.value ? replyingTo.value.id : null
    };

    router.put(`/task/${activeTaskForUpdates.value.id}`, syncPayload, {
        preserveScroll: true,
        onSuccess: async () => {
            const currentUser = page.props.auth?.user;
            const senderName =
                [currentUser?.first_name, currentUser?.last_name]
                    .filter(Boolean)
                    .join(' ') ||
                currentUser?.name ||
                'User';

            if (!activeTaskForUpdates.value.notes) {
                activeTaskForUpdates.value.notes = [];
            }

            activeTaskForUpdates.value.notes.unshift({
                id: Date.now(),
                sender: senderName,
                text: messageText,
                created_at: new Date().toISOString(),
                reply_to: replyingTo.value ? replyingTo.value.id : null,
                reactions: {}
            });
            updatesDraftText.value = "";
        },
        onError: () => { toast.error("Failed to post message update."); }
    });
};

const hasReacted = (note, emoji) => {
    return note.reactions &&
        note.reactions[emoji] &&
        note.reactions[emoji].some(r => r.user_id === page.props.auth?.user?.id);
};
const formatDate = (isoString) => {
    if (!isoString) return '';
    const date = new Date(isoString);
    return date.toLocaleDateString() + ' ' + date.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
};
const getReplyMessage = (replyId) => {
    if (!activeTaskForUpdates.value?.notes) return null;

    return activeTaskForUpdates.value.notes.find(
        note => note.id == replyId
    );
};
const stripHtml = (html) => {

    if (!html) return "";

    const div = document.createElement("div");

    div.innerHTML = html;

    return div.textContent || div.innerText || "";
};

const getReplyPreview = (html) => {

    if (!html) return "";

    const div = document.createElement("div");

    div.innerHTML = html;

    const image = div.querySelector("img");

    if (image) {

        return `
            🖼️ Image attachment
        `;
    }

    return div.textContent || div.innerText || "";
};
const addReaction = async (note, emoji) => {
    try {
        const response = await axios.post(
            `/tasks/${activeTaskForUpdates.value.id}/react`,
            {
                message_id: note.id,
                reaction: emoji
            }
        );

        activeTaskForUpdates.value.notes = response.data.notes;

    } catch (error) {
        toast.error("Failed to add reaction");
    }
};
const vClickOutside = {
    mounted(el, binding) {
        el.clickOutsideEvent = (event) => {
            if (!(el === event.target || el.contains(event.target))) {
                binding.value(event);
            }
        };
        document.addEventListener("click", el.clickOutsideEvent);
    },
    unmounted(el) {
        document.removeEventListener("click", el.clickOutsideEvent);
    },
};

const dropdownPosition = ref({ top: '0px', left: '0px' });
const activeAssigneeDropdownTaskId = ref(null);
const memberSearchQuery = ref('');

const toggleAssigneeDropdown = (taskId, event) => {
    if (activeAssigneeDropdownTaskId.value === taskId) {
        activeAssigneeDropdownTaskId.value = null;
        return;
    }

    memberSearchQuery.value = '';
    activeAssigneeDropdownTaskId.value = taskId;

    const rect = event.currentTarget.getBoundingClientRect();
    const popupHeight = 280;
    const popupWidth = 320;

    const spaceBelow = window.innerHeight - rect.bottom;
    const spaceAbove = rect.top;

    let top;
    let left;

    if (spaceBelow < popupHeight && spaceAbove > popupHeight) {
        top = rect.top - popupHeight - 8;
    } else {
        top = rect.bottom + 8;
    }

    left = rect.left + rect.width / 2 - popupWidth / 2;

    if (left < 10) left = 10;
    if (left + popupWidth > window.innerWidth - 10) {
        left = window.innerWidth - popupWidth - 10;
    }

    dropdownPosition.value = {
        top: `${top}px`,
        left: `${left}px`
    };
};

const closeAssigneeDropdown = () => {
    activeAssigneeDropdownTaskId.value = null;
};

const isMemberAssigned = (task, memberId) => {
    if (!task.member_id || !Array.isArray(task.member_id)) return false;
    return task.member_id.includes(memberId);
};

const toggleMemberAssignment = (task, memberId) => {
    if (!task.member_id || !Array.isArray(task.member_id)) {
        task.member_id = [];
    }
    const index = task.member_id.indexOf(memberId);
    if (index > -1) {
        task.member_id.splice(index, 1);
    } else {
        task.member_id.push(memberId);
    }
    syncTaskRow(task);
};

const filterScopeMembers = (project) => {
    const allMembers = getProjectScopeMembers(project) || [];
    if (!memberSearchQuery.value.trim()) return allMembers;

    const query = memberSearchQuery.value.toLowerCase();
    return allMembers.filter(m => {
        const full = `${m.first_name} ${m.last_name}`.toLowerCase();
        return full.includes(query);
    });
};

const getMemberInitials = (project, memberId) => {
    const members = getProjectScopeMembers(project) || [];
    const found = members.find(m => m.id === memberId);
    return found?.first_name ? found.first_name.charAt(0).toUpperCase() : "?";
};

const getMemberFirstNameOnly = (project, memberId) => {
    const members = getProjectScopeMembers(project) || [];
    const found = members.find(m => m.id === memberId);
    return found ? found.first_name : "User";
};

const getMemberFullName = (project, memberId) => {
    const members = getProjectScopeMembers(project) || [];
    const found = members.find(m => m.id === memberId);
    return found ? `${found.first_name} ${found.last_name || ''}` : "Team Member";
};

const targetSchemaFields = ref([]);

const showImportModal = ref(false);
const showMappingStep = ref(false);
const uploadedHeaders = ref([]);
const excelRows = ref([]);

const selectedImportProject = ref(null);

const openImportModal = async (project) => {

    selectedImportProject.value = project;

    const response = await axios.get('/task-fields');

    targetSchemaFields.value = response.data;

    showImportModal.value = true;
};

const mapping = ref({});

watch(targetSchemaFields, (fields) => {

    const temp = {};

    fields.forEach(field => {
        temp[field.key] = "";
    });

    mapping.value = temp;

});

const handleFileUpload = (event) => {
    const file = event.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = (e) => {
        const data = new Uint8Array(e.target.result);
        const workbook = XLSX.read(data, { type: 'array' });
        const sheetName = workbook.SheetNames[0];
        const sheet = workbook.Sheets[sheetName];

        const rawRows = XLSX.utils.sheet_to_json(sheet, {
            header: 1,
            raw: false,
            dateNF: 'yyyy-mm-dd'
        });

        if (rawRows.length > 0) {
            uploadedHeaders.value = rawRows[0].map(h => String(h).trim());
            excelRows.value = rawRows.slice(1);

            targetSchemaFields.value.forEach(field => {
                const guessedColumn = uploadedHeaders.value.find(header =>
                    header.toLowerCase().includes(field.key.toLowerCase().replace('_', '')) ||
                    header.toLowerCase().includes(field.label.toLowerCase().split(' ')[0])
                );
                if (guessedColumn) {
                    mapping.value[field.key] = guessedColumn;
                }
            });

            showMappingStep.value = true;
        } else {
            toast.error("The uploaded file appears to be empty.");
        }
    };
    reader.readAsArrayBuffer(file);
};

const importTasks = () => {

    if (!selectedImportProject.value) {
        toast.error("No project selected");
        return;
    }

    const tasks = [];

    excelRows.value.forEach(row => {

        const task = {
            project_id: selectedImportProject.value.id,
            status: "Todo",
            timer_started_at: null,
            member_id: []
        };

        targetSchemaFields.value.forEach(field => {

            const mappedHeader = mapping.value[field.key];
            const columnIndex = uploadedHeaders.value.indexOf(mappedHeader);

            task[field.key] =
                columnIndex !== -1
                    ? row[columnIndex]
                    : field.default;
        });

        tasks.push(task);
    });

    router.post('/task/import', {
        project_id: selectedImportProject.value.id,
        tasks
    }, {
        preserveScroll: true,

        onSuccess: () => {

            toast.success('Tasks imported successfully');

            showImportModal.value = false;
            showMappingStep.value = false;

            uploadedHeaders.value = [];
            excelRows.value = [];
            selectedImportProject.value = null;
        },

        onError: () => {
            toast.error('Import failed');
        }
    });
};

watch(() => showEditModal?.value, (newVal) => {

});

const locallyReadNotificationIds = ref([]);

const extensionNotifications = computed(
    () => (page.props.extensionNotifications || [])
        .filter(n => !locallyReadNotificationIds.value.includes(n.id))
);

const bellCount = computed(
    () => notificationStore.activeUrgentTasks.length + extensionNotifications.value.length
);

const markNotificationRead = (n) => {
    locallyReadNotificationIds.value.push(n.id);

    router.post(`/extension-notifications/${n.id}/read`, {}, {
        preserveScroll: true,
        onError: () => {
            locallyReadNotificationIds.value = locallyReadNotificationIds.value.filter(id => id !== n.id);
            toast.error("Could not mark the notification as read.");
        }
    });
};

const formatDateOnly = (value) => (value ? String(value).slice(0, 10) : '');

const requesterName = (req) => {
    const u = req?.requester;
    if (!u) return 'Team Leader';
    const full = [u.first_name, u.last_name].filter(Boolean).join(' ');
    return full || u.name || 'Team Leader';
};

const rejectionReasons = [
    "Taking too much time",
    "Progress not up to the mark",
    "Reason provided is not sufficient",
    "Deadline cannot be changed due to other commitments",
];
const rejectMode = ref(false);
const rejectionReason = ref("");

const startReject = () => {
    rejectMode.value = true;
    rejectionReason.value = "";
};

const cancelReject = () => {
    rejectMode.value = false;
    rejectionReason.value = "";
};

const showExtensionReview = ref(false);
const reviewProjectId = ref(null);
const reviewProject = computed(
    () => projectsData.value.find(p => p.id === reviewProjectId.value) || null
);
const pendingRequest = computed(() => reviewProject.value?.pending_extension_request || null);

const openExtensionReview = (projectId) => {
    reviewProjectId.value = projectId;
    cancelReject();
    showExtensionReview.value = true;
};

const closeExtensionReview = () => {
    showExtensionReview.value = false;
    reviewProjectId.value = null;
    cancelReject();
};

const openFromNotification = (n) => {
    markNotificationRead(n);
    notificationStore.showBellDropdown = false;

    const exists = projectsData.value.some(p => p.id === n.project_id);
    if (!exists) {
        toast.error("This project is not available in the current workspace.");
        return;
    }

    openExtensionReview(n.project_id);
};

const decideExtension = (action) => {
    const req = pendingRequest.value;
    if (!req) return;

    if (action === 'reject' && !rejectionReason.value) {
        toast.error("Please select a reason for rejection.");
        return;
    }

    const payload = action === 'reject' ? { rejection_reason: rejectionReason.value } : {};

    router.post(`/extension-request/${req.id}/${action}`, payload, {
        preserveScroll: true,
        onSuccess: () => {
            toast.success(
                action === 'approve'
                    ? "Extension approved. Project deadline updated."
                    : "Extension request rejected."
            );
            closeExtensionReview();
        },
        onError: () => { toast.error("Could not update the request."); }
    });
};

const logout = () => {
    router.post("/logout", {}, {
        replace: true,
        onSuccess: () => {
            window.location.href = "/login";
        }
    });
};
</script>

<style scoped>
.main-content {
    flex: 1;
    padding: 20px;
    min-height: 100vh;
    overflow-y: auto;
}

.header {
    padding: 10px 10px;
}

.stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 15px;
    margin-bottom: 30px;
}

.stat-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 18px 24px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
    transition: background-color 0.3s ease, border-color 0.3s ease;
}

.stat-card h3 {
    color: var(--subtext);
    font-size: 13px;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.stat-card h1 {
    margin-top: 6px;
    font-size: 28px;
    font-weight: 700;
    color: var(--text);
}

.global-actions-bar {
    display: flex;
    gap: 16px;
    align-items: center;
    margin-bottom: 25px;
}

.project-view-selector {
    padding: 8px 16px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 4px;
    color: var(--text);
    font-size: 14px;
    outline: none;
    cursor: pointer;
}

.monday-btn-primary {
    background: #0073ea;
    color: #ffffff;
    font-weight: 500;
    font-size: 14px;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 6px;
}

.monday-btn-primary:hover {
    background: #0060c5;
}

.monday-btn-secondary {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    color: var(--text);
    font-weight: 500;
}

.monday-btn-secondary:hover {
    background: var(--hover);
}

.monday-btn-danger {
    background: #df2f4a;
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: 4px;
    cursor: pointer;
    font-weight: 500;
}

.monday-board-container {
    display: flex;
    flex-direction: column;
    gap: 40px;
    margin-top: 15px;
}

.monday-project-group {
    background: var(--card);
    border-radius: 8px;
    border: 1px solid var(--border);
    padding: 16px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.03);
}

.monday-group-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    padding-bottom: 8px;
}

.group-title-pane {
    display: flex;
    align-items: center;
    gap: 12px;
}

.collapse-arrow {
    color: var(--subtext);
    font-size: 11px;
    cursor: pointer;
}

.group-title-pane h2 {
    font-size: 18px;
    font-weight: 600;
    color: var(--text);
    padding-left: 10px;
    line-height: 1.2;
}

.group-status-tag {
    background: var(--hover);
    color: var(--subtext);
    font-size: 11px;
    font-weight: 600;
    padding: 2px 8px;
    border-radius: 4px;
    text-transform: uppercase;
}

.group-desc-inline {
    color: var(--subtext);
    font-size: 13px;
    font-style: italic;
}

.group-control-actions {
    display: flex;
    gap: 8px;
}

.action-icon-btn {
    background: var(--bg);
    border: 1px solid var(--border);
    padding: 4px 10px;
    border-radius: 4px;
    font-size: 12px;
    cursor: pointer;
    color: var(--subtext);
}

.action-icon-btn:hover {
    background: var(--hover);
    color: var(--text);
}

.action-icon-btn.delete:hover {
    border-color: #df2f4a;
    color: #df2f4a;
    background: rgba(223, 47, 74, 0.1);
}

.monday-table-wrapper {
    overflow-x: auto;
    width: 100%;
}

.monday-editable-table {
    width: 100%;
    border-collapse: collapse;
    text-align: left;
    table-layout: fixed;
    text-align: center;
}

.col-task {
    width: 15%;
    text-align: center;
}

.col-member {
    width: 9%;
    text-align: center;
}

.col-status {
    width: 9%;
    text-align: center;
}

.col-priority {
    width: 9%;
    text-align: center;
}

.col-due {
    width: 10%;
    text-align: center;
}

.col-action {
    width: 8%;
    text-align: center;
}

td.cell-action,
td.cell-action button {
    cursor: pointer;
}

.col-updates {
    width: 8%;
    text-align: center;
}

.col-duration {
    width: 10%;
    text-align: center;
}

.col-timer-started {
    width: 9%;
    text-align: center;
}

:deep(td.cell-member),
.cell-member {
    position: relative !important;
    overflow: visible !important;
}

:deep(tr),
tbody tr {
    contain: none !important;
}

.monday-editable-table th {
    background: var(--bg);
    color: var(--subtext);
    font-size: 13px;
    font-weight: 500;
    padding: 8px 12px;
    border: 1px solid var(--border);
}

.monday-editable-table td {
    padding: 0;
    border: 1px solid var(--border);
    vertical-align: middle;
    height: 38px;
    background: var(--card);
}

.monday-input-cell {
    width: 100%;
    height: 38px;
    border: none;
    background: transparent;
    padding: 0 12px;
    font-size: 14px;
    color: var(--text);
    outline: none;
}

.monday-input-cell:focus {
    background: var(--bg);
    box-shadow: inset 0 0 0 2px #0073ea;
}

.monday-select-cell {
    width: 100%;
    height: 38px;
    border: none;
    background: transparent;
    padding: 0 8px;
    font-size: 14px;
    color: var(--text);
    outline: none;
    cursor: pointer;
}

.monday-select-cell option {
    background: var(--bg);
    color: var(--text);
}

.monday-date-cell {
    width: 100%;
    height: 38px;
    border: none;
    background: transparent;
    padding: 0 10px;
    font-size: 13px;
    color: var(--text);
    outline: none;
    color-scheme: dark light;

}

.monday-status-dropdown,
.monday-priority-dropdown {
    width: 100%;
    height: 38px;
    border: none;
    text-align: center;
    font-size: 13px;
    font-weight: 500;
    color: #ffffff;
    outline: none;
    cursor: pointer;
    text-align-last: center;
    appearance: none;
}

.monday-status-dropdown option,
.monday-priority-dropdown option {
    background: var(--bg);
    color: var(--text);
}

.cell-status.status-todo .monday-status-dropdown {
    background: #64748b;
    color: #ffffff;
}

.cell-status.status-in-progress .monday-status-dropdown {
    background: #fd7e14;
}

.cell-status.status-completed .monday-status-dropdown {
    background: #00c875;
}

.cell-priority.priority-low .monday-priority-dropdown {
    background: #579bfc;
}

.cell-priority.priority-medium .monday-priority-dropdown {
    background: #a25ddc;
}

.cell-priority.priority-high .monday-priority-dropdown {
    background: #e2445c;
}

.task-row-item:hover {
    background: var(--hover);
}

.row-remove-trigger {
    background: transparent;
    border: none;
    color: var(--subtext);
    cursor: pointer;
    width: 100%;
    height: 38px;
    line-height: 38px;
    text-align: center;
    font-size: 12px;
}

.row-remove-trigger:hover {
    color: #df2f4a;
    background: rgba(223, 47, 74, 0.1);
}

.add-row-placeholder {
    padding: 10px 16px;
    color: var(--subtext);
    font-size: 14px;
    cursor: pointer;
    background: var(--card);
    transition: background 0.2s;
    display: flex;
    align-items: center;
    gap: 8px;
}

.add-row-placeholder:hover {
    background: var(--hover);
    color: var(--text);
}

.plus-sign {
    color: #0073ea;
    font-weight: bold;
}

.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1200;
    padding: 20px;
}

.monday-modal {
    background: var(--card);
    border-radius: 8px;
    width: 580px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    display: flex;
    flex-direction: column;
    overflow: hidden;
    border: 1px solid var(--border);
    transition: background-color 0.3s ease;
}

.monday-modal.confirmation-variant {
    width: 440px;
    padding: 24px;
    gap: 16px;
}

.modal-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 24px;
    border-bottom: 1px solid var(--border);
    background: var(--bg);
}

.modal-head h2 {
    font-size: 18px;
    font-weight: 600;
    color: var(--text);
}

.close-modal-x {
    background: transparent;
    border: none;
    font-size: 16px;
    color: var(--subtext);
    cursor: pointer;
}

.modal-body-form {
    padding: 24px;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;
    background: var(--card);
}

.monday-field-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
}

.monday-field-group.full-row {
    grid-column: span 2;
}

.monday-field-group label {
    font-size: 13px;
    font-weight: 500;
    color: var(--text);
}

.monday-field-group input,
.monday-field-group select,
.monday-field-group textarea {
    padding: 8px 12px;
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 4px;
    font-size: 14px;
    outline: none;
    color: var(--text);
}

.monday-field-group textarea {
    min-height: 80px;
    resize: none;
}

.monday-field-group input:focus,
.monday-field-group select:focus,
.monday-field-group textarea:focus {
    border-color: #0073ea;
}

.monday-modal-footer {
    padding: 16px 24px;
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: flex-end;
    gap: 12px;
    background: var(--bg);
}

.btn-flat-cancel {
    background: transparent;
    border: none;
    color: var(--subtext);
    cursor: pointer;
    font-weight: 500;
    font-size: 14px;
    padding: 8px 16px;
}

.btn-flat-cancel:hover {
    color: var(--text);
}

.empty-board-state {
    text-align: center;
    padding: 60px 20px;
    color: var(--subtext);
}

.empty-board-state h3 {
    margin-bottom: 12px;
    font-weight: 400;
}

.profile-container {
    position: relative;
}

.avatar {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    cursor: pointer;
    border: 2px solid var(--card);
    transition: 0.2s ease;
}

.avatar:hover {
    transform: scale(1.05);
}

.profile-dropdown {
    position: absolute;
    top: 58px;
    right: 0;
    width: 140px;
    background: var(--sidebar);
    border: 1px solid var(--card);
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
    z-index: 100;
}

.profile-dropdown button {
    width: 100%;
    padding: 12px 16px;
    background: transparent;
    border: none;
    color: var(--text);
    text-align: left;
    cursor: pointer;
    font-size: 14px;
    transition: 0.2s ease;
}

.profile-dropdown button:hover {
    background: var(--card);
    color: #ef4444;
}

.monday-update-icon-btn {
    background: transparent;
    border: none;
    font-size: 16px;
    cursor: pointer;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    transition: background 0.2s;
}

.monday-update-icon-btn:hover {
    background: var(--hover);
}

.monday-update-icon-btn.has-notes {
    color: #0073ea;
}

.update-indicator-dot {
    position: absolute;
    top: 6px;
    right: 10px;
    width: 6px;
    height: 6px;
    background: #00c875;
    border-radius: 50%;
}

.updates-sidebar-overlay {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0);
    backdrop-filter: blur(0px);
    z-index: 1500;
    display: flex;
    justify-content: flex-end;
    pointer-events: none;
    transition: background-color 0.3s ease, backdrop-filter 0.3s ease;
}

.updates-sidebar-overlay.open {
    background: rgba(15, 23, 42, 0.4);
    backdrop-filter: blur(2px);
    pointer-events: auto;
}

.updates-sidebar-panel {
    width: 704px;
    height: 100vh;
    background: var(--card);
    border-left: 1px solid var(--border);
    box-shadow: -5px 0 25px rgba(0, 0, 0, 0.15);

    display: flex;
    flex-direction: column;

    transform: translateX(100%);
    transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);

    overflow: hidden;
}

.updates-sidebar-overlay.open .updates-sidebar-panel {
    transform: translateX(0);
}

.sidebar-panel-header {
    padding: 24px;
    border-bottom: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    background: var(--bg);

    flex-shrink: 0;
}

.panel-header-left {
    display: flex;
    gap: 14px;
}

.panel-task-icon {
    font-size: 24px;
    margin-top: 2px;
}

.sidebar-panel-header h2 {
    font-size: 18px;
    font-weight: 600;
    color: var(--text);
    margin: 0;
}

.panel-subtitle {
    font-size: 13px;
    color: var(--subtext);
    margin-top: 4px;
}

.close-panel-btn {
    background: transparent;
    border: none;
    font-size: 18px;
    color: var(--subtext);
    cursor: pointer;
    padding: 4px;
}

.close-panel-btn:hover {
    color: var(--text);
}

.sidebar-panel-body {
    flex: 1;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    min-height: 0;
    padding: 16px 20px;
}

.sidebar-panel-body label {
    font-size: 13px;
    font-weight: 600;
    color: var(--text);
    display: block;
    margin-bottom: 8px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.notes-display-box {
    flex: 1;
    min-height: 0;
    overflow: hidden;

    display: flex;
    flex-direction: column;
}

.replying-box {
    flex-shrink: 0;

    margin-top: 10px;
    margin-bottom: 10px;
}

.notes-editor-section {
    flex-shrink: 0;

    margin-top: 10px;
    padding-top: 10px;

    background: var(--card);
}

.notes-editor-section textarea {
    width: 100%;
    min-height: 140px;
    padding: 14px;
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    color: var(--text);
    font-size: 14px;
    outline: none;
    resize: vertical;
    line-height: 1.5;
}

.notes-editor-section textarea:focus {
    border-color: #0073ea;
}

.sidebar-panel-footer {
    padding: 16px 24px;
    border-top: 1px solid var(--border);
    background: var(--bg);

    display: flex;
    justify-content: flex-end;
    gap: 12px;

    flex-shrink: 0;
}

.chat-bubble-card {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px 14px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.chat-bubble-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    padding-bottom: 4px;
}

.chat-bubble-author {
    font-size: 13px;
    font-weight: 600;
    color: #0073ea;
    display: flex;
    align-items: center;
    gap: 6px;
}

.avatar-mini {
    font-size: 12px;
    background: var(--hover);
    border-radius: 50%;
    padding: 2px;
}

.chat-bubble-time {
    font-size: 11px;
    color: var(--subtext);
}

.chat-bubble-body {
    font-size: 13px;
    color: var(--text);
    line-height: 1.4;
    white-space: pre-wrap;
    word-break: break-word;
}

.notes-empty {
    color: var(--subtext);
    font-style: italic;
    font-size: 13px;
    text-align: center;
    padding: 30px 10px;
    background: var(--bg);
    border: 1px dashed var(--border);
    border-radius: 8px;
    margin-top: 10px;
}

.multi-assignee-trigger {
    width: 100%;
    height: 38px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
}

.avatar-stack-container {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 4px;
    flex-wrap: wrap;
    padding: 2px;
}

.monday-circle-avatar {
    width: 26px;
    height: 26px;
    border-radius: 50%;
    background: #0073ea;
    color: #ffffff;
    font-size: 11px;
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 1.5px solid var(--card);
    text-transform: uppercase;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
    user-select: none;
}

.monday-circle-avatar:nth-child(even) {
    background: #00c875;
}

.monday-circle-avatar:nth-child(3n) {
    background: #a25ddc;
}

.monday-circle-avatar.chat-variant {
    width: 32px;
    height: 32px;
    font-size: 13px;
    background: #fd7e14;
    border: none;
}

.avatar-placeholder-empty {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 1px dashed var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 11px;
    color: var(--subtext);
    transition: all 0.2s;
}

.avatar-placeholder-empty:hover {
    background: var(--hover);
    border-color: #0073ea;
}

.monday-owner-cell-trigger {
    width: 100%;
    min-height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background-color 0.1s ease;
    padding: 4px;
}

.monday-owner-cell-trigger:hover {
    background-color: rgba(255, 255, 255, 0.05);
    outline: 1px solid #0073ea;
}

.avatar-overlap-stack {
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: visible !important;
}

.avatar-overlap-stack .monday-circle-avatar {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    background-color: #0073ea;
    color: #ffffff;
    font-size: 11px;
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 2px solid #1e222d;
    margin-left: -6px;
    transition: transform 0.15s ease;
    text-transform: uppercase;
}

.avatar-overlap-stack .monday-circle-avatar:first-child {
    margin-left: 0;
}

.avatar-overlap-stack:hover .monday-circle-avatar {
    transform: scale(1.05);
}

.avatar-overlap-stack .monday-circle-avatar:nth-child(even) {
    background-color: #00c875;
}

.avatar-overlap-stack .monday-circle-avatar:nth-child(3n) {
    background-color: #ffcb00;
    color: #333;
}

.avatar-overlap-stack .monday-circle-avatar:nth-child(4n) {
    background-color: #a25ddc;
}

.avatar-placeholder-blank {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    border-radius: 50%;
    color: #818594;
}

.monday-owner-cell-trigger:hover .blank-avatar-icon {
    color: #0073ea;
    transform: scale(1.1);
}

.monday-popup-modal-panel {
    position: fixed !important;
    width: 320px;
    background-color: #292c3a;
    border-radius: 8px;
    box-shadow: 0 12px 36px rgba(0, 0, 0, 0.5), 0 4px 12px rgba(0, 0, 0, 0.3);
    border: 1px solid #3f4254;
    z-index: 999999 !important;
    padding: 16px 14px;
    display: flex;
    flex-direction: column;
    text-align: left;
    transform: none !important;
}

.modal-pills-row {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-bottom: 12px;
    max-height: 65px;
    overflow-y: auto;
}

.member-pill-badge {
    display: inline-flex;
    align-items: center;
    background-color: rgba(0, 115, 234, 0.2);
    border: 1px solid rgba(0, 115, 234, 0.4);
    padding: 2px 6px;
    border-radius: 4px;
    gap: 5px;
}

.pill-avatar-dot {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    background-color: #0073ea;
    font-size: 8px;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
}

.pill-name-text {
    font-size: 12px;
    color: #e1e3e7;
    font-weight: 500;
}

.pill-remove-btn {
    font-size: 14px;
    color: #a1a5b7;
    cursor: pointer;
    font-weight: bold;
    padding-left: 2px;
}

.pill-remove-btn:hover {
    color: #ff4d4d;
}

.no-assignees-hint {
    font-size: 12px;
    color: #7e8299;
    font-style: italic;
    padding: 2px 4px;
}

.modal-search-wrapper {
    position: relative;
    display: flex;
    align-items: center;
    margin-bottom: 14px;
}

.search-magnifier-icon {
    position: absolute;
    left: 10px;
    font-size: 12px;
    color: #7e8299;
}

.modal-search-input {
    width: 100%;
    background-color: rgba(255, 255, 255, 0.04);
    border: 1px solid #4a4e69;
    border-radius: 6px;
    padding: 8px 32px;
    color: #ffffff;
    font-size: 13px;
    outline: none;
    transition: border-color 0.2s;
}

.modal-search-input:focus {
    border-color: #0073ea;
    background-color: transparent;
}

.search-info-bubble {
    position: absolute;
    right: 10px;
    font-size: 12px;
    color: #7e8299;
    cursor: help;
}

.modal-section-title {
    font-size: 11px;
    font-weight: 600;
    color: #ffcb00;
    text-transform: uppercase;
    letter-spacing: 0.6px;
    margin-bottom: 8px;
}

.modal-list-scrollway {
    max-height: 160px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 2px;
    margin-bottom: 12px;
}

.modal-user-row-item {
    display: flex;
    align-items: center;
    padding: 8px;
    border-radius: 6px;
    cursor: pointer;
    transition: background-color 0.15s;
    gap: 10px;
}

.modal-user-row-item:hover {
    background-color: rgba(255, 255, 255, 0.06);
}

.modal-user-row-item.is-already-selected {
    background-color: rgba(0, 113, 234, 0.08);
}

.row-user-avatar {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    background-color: #565b73;
    color: white;
    font-size: 11px;
    font-weight: bold;
    display: flex;
    align-items: center;
    justify-content: center;
}

.row-fullname {
    font-size: 13px;
    color: #d1d3d9;
}

.row-selection-checkmark {
    margin-left: auto;
    color: #00c875;
    font-weight: bold;
    font-size: 13px;
}

.empty-search-fallback {
    font-size: 12px;
    color: #7e8299;
    text-align: center;
    padding: 12px 0;
}

.modal-action-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-top: 1px solid #3f4254;
    padding-top: 12px;
    margin-top: auto;
}

.footer-notification-info {
    display: flex;
    align-items: center;
    gap: 6px;
}

.footer-bell-icon {
    font-size: 13px;
}

.footer-alert-text {
    font-size: 11px;
    color: #989ba0;
}

.footer-mute-action-btn {
    background: transparent;
    border: 1px solid #4a4e69;
    color: #ffffff;
    padding: 4px 12px;
    font-size: 11px;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.2s;
}

.footer-mute-action-btn:hover {
    background-color: rgba(255, 255, 255, 0.08);
    border-color: #e1e3e7;
}

.chat-author-name {
    font-size: 13px;
    font-weight: 600;
    color: var(--text);
}

.timer-cell-wrapper {
    padding: 4px 8px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    min-height: 34px;
}

.timer-active-container {
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 4px;
}

.table-progress-track {
    width: 100%;
    height: 4px;
    background-color: var(--border);
    border-radius: 4px;
    overflow: hidden;
}

.table-progress-fill {
    height: 100%;
    width: 0%;
    border-radius: 4px;
    transition: width 1s linear, background-color 0.4s ease;
}

.table-countdown-text {
    font-size: 11px;
    font-weight: 600;
    font-family: monospace;
    text-align: center;
}

.timer-empty-label {
    color: var(--subtext);
    font-size: 13px;
}

.table-duration-dropdown {
    width: 100%;
    height: 100%;
    background: transparent;
    border: none;
    color: var(--text);
    padding: 8px;
    font-size: 13px;
    outline: none;
    cursor: pointer;
    text-align: center;
}

.table-duration-dropdown option {
    background-color: var(--sidebar);
    color: var(--text);
}

.completed-task-row {
    opacity: 0.6;
    background: rgba(0, 200, 117, 0.08);
}

.completed-task-row td {
    pointer-events: none;
}

.completed-task-row .review-btn {
    pointer-events: auto;
}

.done-text {
    color: #00c875;
    font-weight: 700;
}

.review-modal {
    width: 550px;
    max-width: 95%;
    background: #1e293b;
    border: 1px solid #334155;
    border-radius: 12px;
    padding: 24px;
    box-shadow: 0 20px 50px rgba(0, 0, 0, .4);
}

.review-modal h2 {
    margin-bottom: 15px;
    color: #fff;
}

.review-modal textarea {
    width: 100%;
    min-height: 180px;
    background: #0f172a;
    border: 1px solid #334155;
    border-radius: 8px;
    padding: 12px;
    color: white;
    resize: vertical;
}

.review-modal .modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: 12px;
    margin-top: 20px;
}

.monday-btn-primary {
    background-color: #00c875;
    color: #ffffff;
    border: none;
    padding: 8px 14px;
    font-size: 13px;
    font-weight: 600;
    border-radius: 4px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    transition: background-color 0.2s ease;
}

.monday-btn-primary:hover {
    background-color: #00a35e;
}

.mapping-modal-card {
    width: 480px;
    max-width: 95%;
    background: #1e1e2d;
    border-radius: 8px;
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.6);
}

.upload-dropzone-box {
    padding: 20px 10px;
    text-align: center;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.modal-input-file-field {
    background: #151521;
    border: 1px dashed #4a4e69;
    padding: 16px;
    color: #ffffff;
    border-radius: 6px;
    width: 100%;
    cursor: pointer;
}

.mapping-flow-form {
    display: flex;
    flex-direction: column;
    gap: 14px;
}

.mapping-field-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
}

.mapping-field-group label {
    font-size: 12px;
    font-weight: 600;
    color: #e1e3e7;
}

.mapping-description-text {
    font-size: 13px;
    color: #7e8299;
    line-height: 1.5;
    margin: 0 0 4px 0;
}

.import-execute-btn {
    background-color: #3b82f6 !important;
    color: #ffffff !important;
}

.import-execute-btn:hover {
    background-color: #2563eb !important;
}

.import-execute-btn:disabled {
    opacity: 0.4;
    cursor: not-allowed;
    background-color: #4a4e69 !important;
}

.modal-backdrop {
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background-color: rgba(0, 0, 0, 0.65);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 9999;
}

.modal-custom-card {
    display: flex;
    flex-direction: column;
    overflow: hidden;
}

.modal-custom-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 20px;
    border-bottom: 1px solid #32324d;
}

.modal-custom-header h3 {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
    color: #ffffff;
}

.modal-close-cross-btn {
    background: transparent;
    border: none;
    font-size: 22px;
    color: #7e8299;
    cursor: pointer;
    line-height: 1;
}

.modal-close-cross-btn:hover {
    color: #ffffff;
}

.modal-custom-body {
    padding: 20px;
    max-height: 70vh;
    overflow-y: auto;
}

.modal-custom-footer {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 12px;
    padding: 14px 20px;
    border-top: 1px solid #32324d;
    background-color: #1a1a27;
}

.cancel-modal-btn {
    background: transparent;
    border: 1px solid #4a4e69;
    color: #e1e3e7;
    padding: 8px 16px;
    font-size: 13px;
    font-weight: 500;
    border-radius: 4px;
    cursor: pointer;
}

.cancel-modal-btn:hover {
    background: rgba(255, 255, 255, 0.05);
}

.confirm-modal-btn {
    border: none;
    padding: 8px 16px;
    font-size: 13px;
    font-weight: 600;
    border-radius: 4px;
    cursor: pointer;
}

.modal-input-select {
    background-color: #151521;
    border: 1px solid #32324d;
    color: #ffffff;
    border-radius: 4px;
    padding: 8px 12px;
    font-size: 13px;
    outline: none;
    width: 100%;
    margin-top: 4px;
}

.modal-input-select:focus {
    border-color: #3b82f6;
}

.mapping-table {
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    overflow: hidden;
    margin-top: 20px;
}

.mapping-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    padding: 14px 16px;
    border-bottom: 1px solid #f1f5f9;
}

.mapping-row:last-child {
    border-bottom: none;
}

.mapping-header {
    font-weight: 600;
}

.mapping-left {
    font-weight: 500;
}

.required-star {
    color: #ef4444;
    margin-left: 4px;
}

.mapping-right select {
    width: 100%;
}

.task-row:first-child {
    border-left: 4px solid #22c55e;
}

.task-row:nth-child(2) {
    border-left: 4px solid #f59e0b;
}

.task-row {
    transition: all .25s ease;
}

:deep(.ck-editor__editable_inline) {
    min-height: 200px;
    color: #1a1d20 !important;
    background-color: #ffffff !important;
}

:deep(.ck.ck-toolbar) {
    background: #f4f5f7 !important;
    border-color: #ccced1 !important;
}

.ck-editor__editable {
    min-height: 200px !important;
    background: white;
}

.notes-editor-section .ck-editor__editable_inline {
    min-height: 200px;
    max-height: 400px;
    color: #1e1e2d !important;
    background-color: #ffffff !important;
    text-align: left !important;
}

.notes-editor-section .ck-toolbar {
    background: #f3f6f9 !important;
    border: 1px solid #e4e6ef !important;
}

.notes-editor-section .editor-label {
    display: block;
    margin-bottom: 10px;
    font-weight: 600;
    text-transform: uppercase;
    font-size: 12px;
    color: #a1a5b7;
}

.notes-editor-section .ck-editor__editable_inline {
    min-height: 250px !important;
    background-color: #ffffff !important;
    color: #212529 !important;
    text-align: left !important;
}

.notes-editor-section .ck.ck-toolbar {
    background-color: #f8f9fa !important;
    border: 1px solid #ccced1 !important;
}

:deep(.ck-body-wrapper) {
    z-index: 999999 !important;
}

:deep(.ck-balloon-panel) {
    z-index: 999999 !important;
    position: fixed !important;
}

:deep(.ck.ck-dropdown__panel) {
    z-index: 999999 !important;
}

:deep(.ck.ck-tooltip) {
    z-index: 999999 !important;
}

.export-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;

    padding: 8px 16px;
    border-radius: 6px;

    background: transparent;
    color: #ffffff;

    border: 1px solid rgba(255, 255, 255, 0.18);

    font-size: 14px;
    font-weight: 500;

    cursor: pointer;
    transition: all .2s ease;
}

.export-btn:hover {
    background: rgba(255, 255, 255, .08);
    border-color: rgba(255, 255, 255, .35);
}

.export-btn:active {
    transform: scale(.98);
}

.export-btn svg {
    width: 16px;
    height: 16px;
}

/* Extension request bell (next to project name) */
.extension-bell-btn {
    position: relative;
    background: transparent;
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 2px 8px;
    cursor: pointer;
    font-size: 15px;
}

.extension-bell-btn:hover {
    background: var(--hover);
}

.extension-bell-btn.pending {
    border-color: #fbbf24;
}

.ext-badge {
    position: absolute;
    top: -8px;
    right: -8px;
    min-width: 17px;
    height: 17px;
    padding: 0 4px;
    background: #ef4444;
    color: #ffffff;
    font-size: 10px;
    font-weight: 700;
    line-height: 17px;
    text-align: center;
    border-radius: 50%;
}

.full-row-note {
    grid-column: span 2;
}
</style>

<style>
.ck-body-wrapper,
.ck.ck-body-wrapper,
.ck-balloon-panel {
    z-index: 9999999 !important;
    position: fixed !important;
}

.ck-content h1 {
    font-size: 32px;
    font-weight: 700;
    margin: 12px 0;
}

.ck-content h2 {
    font-size: 26px;
    font-weight: 700;
    margin: 10px 0;
}

.ck-content h3 {
    font-size: 22px;
    font-weight: 700;
    margin: 8px 0;
}

.chat-bubble-body.ck-content table {
    width: 100%;
    border-collapse: collapse;
}

.chat-bubble-body.ck-content table td,
.chat-bubble-body.ck-content table th {
    border: 1px solid #444;
    padding: 6px;
}

.chat-bubble-body.ck-content h1,
.chat-bubble-body.ck-content h2,
.chat-bubble-body.ck-content h3 {
    color: inherit;
}

.chat-bubble-body.ck-content {
    color: #e5e7eb;
}

.chat-bubble-body.ck-content * {
    color: inherit;
}

.message-actions {
    display: flex;
    gap: 8px;
    margin-top: 10px;
}


.message-actions button {

    border: none;
    background: #1e293b;
    color: white;
    padding: 4px 10px;
    border-radius: 8px;
    cursor: pointer;

}


.reply-reference {

    font-size: 12px;
    color: #94a3b8;
    margin-bottom: 5px;

}


.replying-box {

    background: #111827;
    padding: 8px;
    border-radius: 8px;
    margin-bottom: 10px;
}

.reply-reference {
    margin-bottom: 10px;
}


.reply-box {

    background: #1f2937;

    border-left: 4px solid #8b5cf6;

    padding: 8px 12px;

    border-radius: 8px;

    font-size: 13px;

}


.reply-author {

    font-weight: 600;

    color: #c4b5fd;

    margin-bottom: 4px;

}


.reply-text {

    color: #d1d5db;

    white-space: nowrap;

    overflow: hidden;

    text-overflow: ellipsis;

    max-width: 300px;

}

.chat-message {

    background: #111827;

    border-radius: 14px;

    padding: 14px;

    margin-bottom: 12px;

    border: 1px solid #243044;

}


.chat-message:hover {

    border-color: #6366f1;

}



.message-actions button {

    background: #1f2937;

    border: 1px solid #374151;

    color: white;

    padding: 5px 12px;

    border-radius: 20px;

}



.message-actions button:hover {

    background: #374151;

}



.active-reaction {

    background: #6366f1 !important;

}



.reaction-summary {

    display: flex;

    gap: 6px;

    margin-top: 8px;

}



.reaction-summary span {

    background: #1e293b;

    padding: 3px 10px;

    border-radius: 15px;

    font-size: 13px;

}

.chat-message {
    position: relative;
}


.message-hover-actions {

    position: absolute;

    right: 10px;

    top: -18px;

    display: flex;

    gap: 5px;

    background: white;

    border-radius: 20px;

    padding: 5px 8px;

    box-shadow: 0 2px 10px rgba(0, 0, 0, .15);

    opacity: 0;

    pointer-events: none;

    transition: .2s;

}


.chat-message:hover .message-hover-actions {

    opacity: 1;

    pointer-events: auto;

}


.reaction-picker {

    display: flex;

    gap: 4px;

}


.reaction-picker button {

    border: none;

    background: transparent;

    font-size: 20px;

    cursor: pointer;

    padding: 4px;

}


.reaction-picker button:hover {

    transform: scale(1.25);

}



.reaction-summary {

    display: flex;

    gap: 6px;

    margin-top: 8px;

}



.reaction-summary button {

    border-radius: 15px;

    border: 1px solid #ddd;

    background: #987433;

    padding: 3px 8px;

    cursor: pointer;

}


.reaction-summary button:hover {

    background: #987433;

}

.message-hover-actions {
    position: absolute;
    top: 8px;
    right: 10px;

    display: none;
    align-items: center;
    gap: 8px;

    z-index: 20;
}

.chat-message:hover .message-hover-actions {
    display: flex;
}

.reaction-picker {
    display: flex;
    gap: 4px;

    background: #ffffff;
    border: 1px solid #d0d4da;

    border-radius: 20px;
    padding: 4px 8px;

    box-shadow: 0 4px 12px rgba(0, 0, 0, .15);
}

.reaction-picker button {
    background: transparent;
    border: none;

    color: #111827;

    font-size: 18px;
    cursor: pointer;

    padding: 4px;
}

.reaction-picker button:hover {
    transform: scale(1.2);
}

.reply-btn {
    background: #ffffff;

    color: #111827;

    border: 1px solid #d0d4da;

    border-radius: 8px;

    padding: 6px 10px;

    cursor: pointer;

    font-size: 13px;
    font-weight: 600;

    box-shadow: 0 4px 12px rgba(0, 0, 0, .15);
}

.reply-btn:hover {
    background: #f3f4f6;
}

.reaction-summary {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    margin-top: 6px;
}

.reaction-wrapper {
    position: relative;
}

.reaction-chip {
    border: 1px solid #d7dbe0;
    background: #f4f6f8;
    border-radius: 14px;
    padding: 3px 10px;
    cursor: pointer;
    transition: all .15s ease;
}

.reaction-chip:hover {
    background: #e9eef5;
}

.reaction-tooltip {
    position: absolute;

    bottom: 130%;
    left: 50%;
    transform: translateX(-50%);

    background: #1f2937;
    color: white;

    padding: 6px 10px;
    border-radius: 8px;

    font-size: 12px;
    white-space: nowrap;

    opacity: 0;
    visibility: hidden;

    transition: .15s ease;

    z-index: 999;
}

.reaction-wrapper:hover .reaction-tooltip {
    opacity: 1;
    visibility: visible;
}
.project-completed-date {
    display: inline-block;
    margin-left: 8px;
    padding: 4px 10px;
    background: #e8f5e9;
    color: #2e7d32;
    border-radius: 6px;
    font-size: 12px;
    font-weight: 600;
}
.project-deadline-label {
    margin-left: 10px;
    font-size: 13px;
    color: #64748b;
    font-weight: 500;
}
</style>

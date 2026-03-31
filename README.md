<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#8B7355">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <meta name="apple-mobile-web-app-title" content="禅意视频">
    <link rel="apple-touch-icon" href="https://xq4wwk2rxt.coze.site/static/icons/icon.svg">
    <link rel="manifest" href="manifest.json">
    <title>禅意视频创作助手</title>
    <style>
        :root {
            --primary-color: #8B7355;
            --primary-light: #A89070;
            --bg-color: #f5f5f0;
            --card-bg: #ffffff;
            --text-color: #333333;
            --text-secondary: #888888;
            --border-color: #e0e0d8;
            --success-color: #4CAF50;
            --error-color: #f44336;
            --warning-color: #ff9800;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        html, body { 
            width: 100%; 
            height: 100%; 
            background: var(--bg-color);
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'PingFang SC', 'Microsoft YaHei', sans-serif;
            overflow: hidden;
        }
        
        /* 主容器 */
        .app-container {
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
        }
        
        /* 顶部导航 */
        .header {
            background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
            color: white;
            padding: 12px 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            z-index: 100;
            flex-shrink: 0;
        }
        
        .header-left {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .header h1 {
            font-size: 1rem;
            font-weight: 500;
        }
        
        .header-actions {
            display: flex;
            gap: 8px;
        }
        
        .header-btn {
            background: rgba(255,255,255,0.2);
            border: none;
            color: white;
            padding: 6px 12px;
            border-radius: 15px;
            font-size: 0.8rem;
            cursor: pointer;
            transition: background 0.2s;
        }
        
        .header-btn:hover {
            background: rgba(255,255,255,0.3);
        }
        
        /* 主内容区 */
        .main-content {
            flex: 1;
            display: flex;
            overflow: hidden;
        }
        
        /* 侧边栏 - 会话列表 */
        .sidebar {
            width: 280px;
            background: var(--card-bg);
            border-right: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            transition: transform 0.3s ease;
        }
        
        .sidebar.hidden {
            transform: translateX(-100%);
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            z-index: 50;
        }
        
        .sidebar-header {
            padding: 15px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .sidebar-title {
            font-size: 0.9rem;
            color: var(--text-color);
            font-weight: 500;
        }
        
        .new-chat-btn {
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.85rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .session-list {
            flex: 1;
            overflow-y: auto;
            padding: 10px;
        }
        
        .session-item {
            padding: 12px 15px;
            border-radius: 10px;
            cursor: pointer;
            margin-bottom: 5px;
            transition: background 0.2s;
            position: relative;
        }
        
        .session-item:hover {
            background: var(--bg-color);
        }
        
        .session-item.active {
            background: rgba(139, 115, 85, 0.1);
        }
        
        .session-title {
            font-size: 0.9rem;
            color: var(--text-color);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        
        .session-time {
            font-size: 0.75rem;
            color: var(--text-secondary);
            margin-top: 4px;
        }
        
        .session-delete {
            position: absolute;
            right: 10px;
            top: 50%;
            transform: translateY(-50%);
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.2s;
        }
        
        .session-item:hover .session-delete {
            opacity: 1;
        }
        
        /* 聊天区域 */
        .chat-area {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: var(--bg-color);
            min-width: 0;
        }
        
        /* 聊天消息列表 */
        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 15px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .message {
            max-width: 85%;
            padding: 12px 16px;
            border-radius: 18px;
            line-height: 1.5;
            font-size: 0.95rem;
            white-space: pre-wrap;
            word-break: break-word;
        }
        
        .message.user {
            background: var(--primary-color);
            color: white;
            align-self: flex-end;
            border-bottom-right-radius: 4px;
        }
        
        .message.assistant {
            background: var(--card-bg);
            color: var(--text-color);
            align-self: flex-start;
            border-bottom-left-radius: 4px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }
        
        .message.system {
            background: #fff3e0;
            color: #e65100;
            align-self: center;
            font-size: 0.85rem;
            padding: 8px 16px;
        }
        
        .message.error {
            background: #ffebee;
            color: var(--error-color);
            align-self: flex-start;
        }
        
        /* 生成结果卡片 */
        .result-card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 15px;
            margin-top: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }
        
        .result-card-header {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 10px;
            color: var(--primary-color);
            font-weight: 500;
        }
        
        .result-card-content {
            font-size: 0.9rem;
            color: var(--text-color);
        }
        
        .result-media {
            margin-top: 10px;
            border-radius: 8px;
            overflow: hidden;
        }
        
        .result-media img, .result-media video {
            max-width: 100%;
            display: block;
        }
        
        .result-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            color: var(--primary-color);
            text-decoration: none;
            margin-top: 8px;
            font-size: 0.9rem;
        }
        
        .result-link:hover {
            text-decoration: underline;
        }
        
        /* 加载动画 */
        .loading-indicator {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px 16px;
            background: var(--card-bg);
            border-radius: 18px;
            align-self: flex-start;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }
        
        .typing-dots {
            display: flex;
            gap: 4px;
        }
        
        .typing-dots span {
            width: 8px;
            height: 8px;
            background: var(--primary-light);
            border-radius: 50%;
            animation: typing 1.4s infinite ease-in-out;
        }
        
        .typing-dots span:nth-child(1) { animation-delay: 0s; }
        .typing-dots span:nth-child(2) { animation-delay: 0.2s; }
        .typing-dots span:nth-child(3) { animation-delay: 0.4s; }
        
        @keyframes typing {
            0%, 60%, 100% { transform: translateY(0); opacity: 0.4; }
            30% { transform: translateY(-8px); opacity: 1; }
        }
        
        .loading-text {
            font-size: 0.9rem;
            color: var(--text-secondary);
        }
        
        .loading-progress {
            font-size: 0.8rem;
            color: var(--warning-color);
            margin-top: 5px;
        }
        
        /* 输入区域 */
        .input-area {
            background: var(--card-bg);
            padding: 15px;
            border-top: 1px solid var(--border-color);
            flex-shrink: 0;
        }
        
        .input-wrapper {
            display: flex;
            gap: 10px;
            align-items: flex-end;
        }
        
        .input-box {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: var(--bg-color);
            border-radius: 20px;
            padding: 10px 15px;
            min-height: 44px;
            max-height: 120px;
            overflow-y: auto;
        }
        
        .input-box textarea {
            border: none;
            background: transparent;
            resize: none;
            outline: none;
            font-size: 0.95rem;
            line-height: 1.5;
            width: 100%;
            color: var(--text-color);
        }
        
        .input-box textarea::placeholder {
            color: var(--text-secondary);
        }
        
        .input-actions {
            display: flex;
            gap: 5px;
            margin-top: 5px;
        }
        
        .input-action-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            padding: 5px;
            border-radius: 50%;
            transition: all 0.2s;
        }
        
        .input-action-btn:hover {
            background: var(--border-color);
            color: var(--primary-color);
        }
        
        .send-btn {
            background: var(--primary-color);
            color: white;
            border: none;
            width: 44px;
            height: 44px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: background 0.2s, transform 0.1s;
            flex-shrink: 0;
        }
        
        .send-btn:hover {
            background: var(--primary-light);
        }
        
        .send-btn:active {
            transform: scale(0.95);
        }
        
        .send-btn:disabled {
            background: var(--border-color);
            cursor: not-allowed;
        }
        
        /* 历史记录面板 */
        .history-panel {
            width: 300px;
            background: var(--card-bg);
            border-left: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            transition: transform 0.3s ease;
        }
        
        .history-panel.hidden {
            transform: translateX(100%);
            position: absolute;
            right: 0;
            top: 0;
            bottom: 0;
            z-index: 50;
        }
        
        .history-header {
            padding: 15px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .history-tabs {
            display: flex;
            border-bottom: 1px solid var(--border-color);
        }
        
        .history-tab {
            flex: 1;
            padding: 10px;
            text-align: center;
            font-size: 0.85rem;
            color: var(--text-secondary);
            cursor: pointer;
            border-bottom: 2px solid transparent;
            transition: all 0.2s;
        }
        
        .history-tab.active {
            color: var(--primary-color);
            border-bottom-color: var(--primary-color);
        }
        
        .history-list {
            flex: 1;
            overflow-y: auto;
            padding: 10px;
        }
        
        .history-item {
            padding: 12px;
            border-radius: 10px;
            background: var(--bg-color);
            margin-bottom: 8px;
            cursor: pointer;
            transition: background 0.2s;
        }
        
        .history-item:hover {
            background: rgba(139, 115, 85, 0.1);
        }
        
        .history-item-title {
            font-size: 0.85rem;
            color: var(--text-color);
            font-weight: 500;
            margin-bottom: 5px;
        }
        
        .history-item-info {
            font-size: 0.75rem;
            color: var(--text-secondary);
        }
        
        /* 空状态 */
        .empty-state {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 40px;
            text-align: center;
        }
        
        .empty-icon {
            font-size: 64px;
            margin-bottom: 20px;
        }
        
        .empty-title {
            font-size: 1.1rem;
            color: var(--text-color);
            margin-bottom: 10px;
        }
        
        .empty-desc {
            font-size: 0.9rem;
            color: var(--text-secondary);
            max-width: 280px;
        }
        
        .quick-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
            justify-content: center;
        }
        
        .quick-action-btn {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            padding: 10px 16px;
            border-radius: 20px;
            font-size: 0.85rem;
            color: var(--text-color);
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .quick-action-btn:hover {
            border-color: var(--primary-color);
            color: var(--primary-color);
        }
        
        /* 模态框 */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 200;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s;
        }
        
        .modal-overlay.show {
            opacity: 1;
            visibility: visible;
        }
        
        .modal {
            background: var(--card-bg);
            border-radius: 16px;
            width: 90%;
            max-width: 400px;
            max-height: 80vh;
            overflow: hidden;
            transform: scale(0.9);
            transition: transform 0.3s;
        }
        
        .modal-overlay.show .modal {
            transform: scale(1);
        }
        
        .modal-header {
            padding: 15px 20px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .modal-title {
            font-size: 1rem;
            font-weight: 500;
        }
        
        .modal-close {
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--text-secondary);
            cursor: pointer;
        }
        
        .modal-body {
            padding: 20px;
            overflow-y: auto;
            max-height: 60vh;
        }
        
        .modal-footer {
            padding: 15px 20px;
            border-top: 1px solid var(--border-color);
            display: flex;
            justify-content: flex-end;
            gap: 10px;
        }
        
        .modal-btn {
            padding: 10px 20px;
            border-radius: 20px;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .modal-btn.cancel {
            background: var(--bg-color);
            border: 1px solid var(--border-color);
            color: var(--text-color);
        }
        
        .modal-btn.confirm {
            background: var(--primary-color);
            border: none;
            color: white;
        }
        
        /* Toast 通知 */
        .toast-container {
            position: fixed;
            top: 70px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 300;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        
        .toast {
            background: var(--card-bg);
            padding: 12px 20px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            display: flex;
            align-items: center;
            gap: 10px;
            animation: slideIn 0.3s ease;
        }
        
        @keyframes slideIn {
            from { transform: translateY(-20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        .toast.success { border-left: 4px solid var(--success-color); }
        .toast.error { border-left: 4px solid var(--error-color); }
        .toast.warning { border-left: 4px solid var(--warning-color); }
        
        /* 设置面板 */
        .settings-section {
            margin-bottom: 20px;
        }
        
        .settings-label {
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 8px;
        }
        
        .settings-input {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid var(--border-color);
            border-radius: 10px;
            font-size: 0.9rem;
            outline: none;
            transition: border-color 0.2s;
        }
        
        .settings-input:focus {
            border-color: var(--primary-color);
        }
        
        .settings-toggle {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 10px 0;
        }
        
        .toggle-switch {
            position: relative;
            width: 50px;
            height: 28px;
            background: var(--border-color);
            border-radius: 14px;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .toggle-switch.active {
            background: var(--primary-color);
        }
        
        .toggle-switch::after {
            content: '';
            position: absolute;
            width: 22px;
            height: 22px;
            background: white;
            border-radius: 50%;
            top: 3px;
            left: 3px;
            transition: transform 0.3s;
        }
        
        .toggle-switch.active::after {
            transform: translateX(22px);
        }
        
        /* 响应式设计 */
        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                left: 0;
                top: 0;
                bottom: 0;
                z-index: 100;
                transform: translateX(-100%);
            }
            
            .sidebar.show {
                transform: translateX(0);
            }
            
            .history-panel {
                position: fixed;
                right: 0;
                top: 0;
                bottom: 0;
                z-index: 100;
                transform: translateX(100%);
            }
            
            .history-panel.show {
                transform: translateX(0);
            }
            
            .message {
                max-width: 90%;
            }
        }
        
        /* 滚动条美化 */
        ::-webkit-scrollbar {
            width: 6px;
        }
        
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        
        ::-webkit-scrollbar-thumb {
            background: var(--border-color);
            border-radius: 3px;
        }
        
        ::-webkit-scrollbar-thumb:hover {
            background: var(--text-secondary);
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- 顶部导航 -->
        <header class="header">
            <div class="header-left">
                <button class="header-btn" id="menuBtn" title="会话列表">☰</button>
                <h1>🧘 禅意视频创作助手</h1>
            </div>
            <div class="header-actions">
                <button class="header-btn" id="historyBtn" title="生成记录">📋</button>
                <button class="header-btn" id="settingsBtn" title="设置">⚙️</button>
            </div>
        </header>
        
        <!-- 主内容区 -->
        <div class="main-content">
            <!-- 侧边栏 - 会话列表 -->
            <aside class="sidebar" id="sidebar">
                <div class="sidebar-header">
                    <span class="sidebar-title">会话列表</span>
                    <button class="new-chat-btn" id="newChatBtn">+ 新对话</button>
                </div>
                <div class="session-list" id="sessionList">
                    <!-- 会话列表动态生成 -->
                </div>
            </aside>
            
            <!-- 聊天区域 -->
            <main class="chat-area">
                <div class="chat-messages" id="chatMessages">
                    <!-- 消息动态生成 -->
                </div>
                
                <!-- 输入区域 -->
                <div class="input-area">
                    <div class="input-wrapper">
                        <div class="input-box">
                            <textarea id="messageInput" placeholder="输入消息，如：生成一个哲理留白视频..." rows="1"></textarea>
                            <div class="input-actions">
                                <button class="input-action-btn" id="attachBtn" title="添加附件">📎</button>
                                <button class="input-action-btn" id="voiceBtn" title="语音输入">🎤</button>
                            </div>
                        </div>
                        <button class="send-btn" id="sendBtn" title="发送">➤</button>
                    </div>
                </div>
            </main>
            
            <!-- 历史记录面板 -->
            <aside class="history-panel" id="historyPanel">
                <div class="history-header">
                    <span>生成记录</span>
                    <button class="header-btn" id="closeHistoryBtn">✕</button>
                </div>
                <div class="history-tabs">
                    <div class="history-tab active" data-tab="videos">视频</div>
                    <div class="history-tab" data-tab="images">图片</div>
                    <div class="history-tab" data-tab="scripts">脚本</div>
                </div>
                <div class="history-list" id="historyList">
                    <!-- 历史记录动态生成 -->
                </div>
            </aside>
        </div>
    </div>
    
    <!-- Toast 通知容器 -->
    <div class="toast-container" id="toastContainer"></div>
    
    <!-- 设置模态框 -->
    <div class="modal-overlay" id="settingsModal">
        <div class="modal">
            <div class="modal-header">
                <span class="modal-title">⚙️ 设置</span>
                <button class="modal-close" id="closeSettingsBtn">✕</button>
            </div>
            <div class="modal-body">
                <div class="settings-section">
                    <div class="settings-label">API Token</div>
                    <input type="text" class="settings-input" id="apiTokenInput" placeholder="输入你的 API Token">
                </div>
                <div class="settings-section">
                    <div class="settings-label">Project ID</div>
                    <input type="text" class="settings-input" id="projectIdInput" placeholder="输入项目 ID">
                </div>
                <div class="settings-section">
                    <div class="settings-toggle">
                        <span>自动保存历史记录</span>
                        <div class="toggle-switch active" id="autoSaveToggle"></div>
                    </div>
                </div>
                <div class="settings-section">
                    <div class="settings-toggle">
                        <span>生成提醒通知</span>
                        <div class="toggle-switch active" id="notificationToggle"></div>
                    </div>
                </div>
                <div class="settings-section">
                    <div class="settings-toggle">
                        <span>手机端超时提醒（5分钟）</span>
                        <div class="toggle-switch active" id="timeoutToggle"></div>
                    </div>
                </div>
            </div>
            <div class="modal-footer">
                <button class="modal-btn cancel" id="cancelSettingsBtn">取消</button>
                <button class="modal-btn confirm" id="saveSettingsBtn">保存</button>
            </div>
        </div>
    </div>

    <script>
        // ==================== 应用配置 ====================
        const APP_CONFIG = {
            // API 配置 - 智能体 API 地址
            apiEndpoint: 'https://xq4wwk2rxt.coze.site/stream_run',
            // 默认 Token 和 ProjectId（用户可在设置中修改）
            defaultToken: '',
            defaultProjectId: '7621745560415928335',
            // 超时设置（毫秒）
            timeout: 5 * 60 * 1000, // 5分钟
            // 存储键名
            storageKeys: {
                sessions: 'zen_video_sessions',
                currentSession: 'zen_video_current_session',
                settings: 'zen_video_settings',
                results: 'zen_video_results'
            }
        };

        // ==================== 状态管理 ====================
        const AppState = {
            currentSessionId: null,
            sessions: [],
            results: { videos: [], images: [], scripts: [] },
            settings: {
                token: APP_CONFIG.defaultToken,
                projectId: APP_CONFIG.defaultProjectId,
                autoSave: true,
                notification: true,
                timeoutWarning: true
            },
            isGenerating: false,
            abortController: null
        };

        // ==================== 工具函数 ====================
        const Utils = {
            // 生成唯一ID
            generateId() {
                return Date.now().toString(36) + Math.random().toString(36).substr(2);
            },
            
            // 格式化时间
            formatTime(timestamp) {
                const date = new Date(timestamp);
                const now = new Date();
                const diff = now - date;
                
                if (diff < 60000) return '刚刚';
                if (diff < 3600000) return `${Math.floor(diff / 60000)}分钟前`;
                if (diff < 86400000) return `${Math.floor(diff / 3600000)}小时前`;
                if (diff < 604800000) return `${Math.floor(diff / 86400000)}天前`;
                
                return date.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' });
            },
            
            // 转义HTML
            escapeHtml(text) {
                const div = document.createElement('div');
                div.textContent = text;
                return div.innerHTML;
            },
            
            // 检测是否为移动设备
            isMobile() {
                return /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
            },
            
            // 检测是否为视频/图片URL
            isMediaUrl(url) {
                return /\.(mp4|webm|mov|avi|mkv)(\?|$)/i.test(url) ? 'video' :
                       /\.(jpg|jpeg|png|gif|webp|svg)(\?|$)/i.test(url) ? 'image' : null;
            },
            
            // 从文本中提取URL
            extractUrls(text) {
                const urlRegex = /(https?:\/\/[^\s<>"{}|\\^`\[\]]+)/g;
                return text.match(urlRegex) || [];
            }
        };

        // ==================== 存储管理 ====================
        const Storage = {
            // 保存数据
            save(key, data) {
                try {
                    localStorage.setItem(key, JSON.stringify(data));
                } catch (e) {
                    console.error('存储失败:', e);
                }
            },
            
            // 加载数据
            load(key, defaultValue = null) {
                try {
                    const data = localStorage.getItem(key);
                    return data ? JSON.parse(data) : defaultValue;
                } catch (e) {
                    console.error('加载失败:', e);
                    return defaultValue;
                }
            },
            
            // 删除数据
            remove(key) {
                localStorage.removeItem(key);
            },
            
            // 清空所有数据
            clear() {
                Object.values(APP_CONFIG.storageKeys).forEach(key => {
                    localStorage.removeItem(key);
                });
            }
        };

        // ==================== 会话管理 ====================
        const SessionManager = {
            // 初始化
            init() {
                // 加载会话列表
                AppState.sessions = Storage.load(APP_CONFIG.storageKeys.sessions, []);
                // 加载当前会话ID
                AppState.currentSessionId = Storage.load(APP_CONFIG.storageKeys.currentSession, null);
                // 加载结果记录
                AppState.results = Storage.load(APP_CONFIG.storageKeys.results, { videos: [], images: [], scripts: [] });
                // 加载设置
                AppState.settings = Storage.load(APP_CONFIG.storageKeys.settings, AppState.settings);
                
                // 如果没有会话，创建新会话
                if (AppState.sessions.length === 0) {
                    this.create();
                } else if (!AppState.currentSessionId || !this.get(AppState.currentSessionId)) {
                    // 如果当前会话ID无效，使用第一个会话
                    AppState.currentSessionId = AppState.sessions[0].id;
                }
                
                this.save();
            },
            
            // 创建新会话
            create() {
                const session = {
                    id: Utils.generateId(),
                    title: '新对话',
                    messages: [],
                    createdAt: Date.now(),
                    updatedAt: Date.now()
                };
                
                AppState.sessions.unshift(session);
                AppState.currentSessionId = session.id;
                this.save();
                
                return session;
            },
            
            // 获取当前会话
            getCurrent() {
                return this.get(AppState.currentSessionId);
            },
            
            // 获取指定会话
            get(id) {
                return AppState.sessions.find(s => s.id === id);
            },
            
            // 切换会话
            switch(id) {
                const session = this.get(id);
                if (session) {
                    AppState.currentSessionId = id;
                    this.save();
                    return true;
                }
                return false;
            },
            
            // 更新会话
            update(id, updates) {
                const session = this.get(id);
                if (session) {
                    Object.assign(session, updates, { updatedAt: Date.now() });
                    this.save();
                }
            },
            
            // 添加消息
            addMessage(sessionId, message) {
                const session = this.get(sessionId);
                if (session) {
                    session.messages.push({
                        id: Utils.generateId(),
                        ...message,
                        timestamp: Date.now()
                    });
                    session.updatedAt = Date.now();
                    
                    // 自动更新标题
                    if (session.messages.length === 1 && message.role === 'user') {
                        session.title = message.content.substring(0, 20) + (message.content.length > 20 ? '...' : '');
                    }
                    
                    this.save();
                }
            },
            
            // 删除会话
            delete(id) {
                const index = AppState.sessions.findIndex(s => s.id === id);
                if (index > -1) {
                    AppState.sessions.splice(index, 1);
                    
                    if (AppState.currentSessionId === id) {
                        AppState.currentSessionId = AppState.sessions[0]?.id || null;
                        if (!AppState.currentSessionId) {
                            this.create();
                        }
                    }
                    
                    this.save();
                }
            },
            
            // 保存状态
            save() {
                Storage.save(APP_CONFIG.storageKeys.sessions, AppState.sessions);
                Storage.save(APP_CONFIG.storageKeys.currentSession, AppState.currentSessionId);
                Storage.save(APP_CONFIG.storageKeys.results, AppState.results);
                Storage.save(APP_CONFIG.storageKeys.settings, AppState.settings);
            }
        };

        // ==================== 结果记录管理 ====================
        const ResultManager = {
            // 添加结果
            add(type, data) {
                const result = {
                    id: Utils.generateId(),
                    ...data,
                    createdAt: Date.now()
                };
                
                AppState.results[type].unshift(result);
                
                // 最多保存50条
                if (AppState.results[type].length > 50) {
                    AppState.results[type] = AppState.results[type].slice(0, 50);
                }
                
                SessionManager.save();
                return result;
            },
            
            // 获取结果列表
            get(type) {
                return AppState.results[type] || [];
            },
            
            // 删除结果
            delete(type, id) {
                const index = AppState.results[type].findIndex(r => r.id === id);
                if (index > -1) {
                    AppState.results[type].splice(index, 1);
                    SessionManager.save();
                }
            }
        };

        // ==================== API 调用 ====================
        const API = {
            // 发送消息（流式响应）
            async *sendMessage(messages, onProgress) {
                const controller = new AbortController();
                AppState.abortController = controller;
                
                try {
                    const response = await fetch(APP_CONFIG.apiEndpoint, {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json',
                        },
                        body: JSON.stringify({ messages }),
                        signal: controller.signal
                    });
                    
                    if (!response.ok) {
                        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
                    }
                    
                    const reader = response.body.getReader();
                    const decoder = new TextDecoder();
                    let buffer = '';
                    let fullContent = '';
                    
                    while (true) {
                        const { done, value } = await reader.read();
                        if (done) break;
                        
                        buffer += decoder.decode(value, { stream: true });
                        const lines = buffer.split('\n');
                        buffer = lines.pop() || '';
                        
                        for (const line of lines) {
                            if (line.startsWith('data: ')) {
                                try {
                                    const data = JSON.parse(line.slice(6));
                                    
                                    if (data.content) {
                                        fullContent += data.content;
                                        if (onProgress) onProgress(data.content, fullContent);
                                    }
                                    
                                    yield data;
                                } catch (e) {
                                    // 忽略解析错误
                                }
                            }
                        }
                    }
                    
                    return fullContent;
                } catch (error) {
                    if (error.name === 'AbortError') {
                        console.log('请求已取消');
                    } else {
                        throw error;
                    }
                } finally {
                    AppState.abortController = null;
                }
            },
            
            // 取消请求
            cancel() {
                if (AppState.abortController) {
                    AppState.abortController.abort();
                }
            }
        };

        // ==================== UI 管理 ====================
        const UI = {
            // 初始化
            init() {
                this.bindEvents();
                this.loadSettings();
                this.render();
            },
            
            // 绑定事件
            bindEvents() {
                // 发送按钮
                document.getElementById('sendBtn').addEventListener('click', () => this.sendMessage());
                
                // 输入框回车
                document.getElementById('messageInput').addEventListener('keydown', (e) => {
                    if (e.key === 'Enter' && !e.shiftKey) {
                        e.preventDefault();
                        this.sendMessage();
                    }
                });
                
                // 自动调整输入框高度
                document.getElementById('messageInput').addEventListener('input', (e) => {
                    e.target.style.height = 'auto';
                    e.target.style.height = Math.min(e.target.scrollHeight, 120) + 'px';
                });
                
                // 菜单按钮
                document.getElementById('menuBtn').addEventListener('click', () => this.toggleSidebar());
                
                // 历史记录按钮
                document.getElementById('historyBtn').addEventListener('click', () => this.toggleHistoryPanel());
                
                // 关闭历史面板
                document.getElementById('closeHistoryBtn').addEventListener('click', () => this.toggleHistoryPanel(false));
                
                // 新对话按钮
                document.getElementById('newChatBtn').addEventListener('click', () => {
                    SessionManager.create();
                    this.render();
                    this.toggleSidebar(false);
                });
                
                // 设置按钮
                document.getElementById('settingsBtn').addEventListener('click', () => this.showSettings());
                
                // 设置模态框
                document.getElementById('closeSettingsBtn').addEventListener('click', () => this.hideSettings());
                document.getElementById('cancelSettingsBtn').addEventListener('click', () => this.hideSettings());
                document.getElementById('saveSettingsBtn').addEventListener('click', () => this.saveSettings());
                
                // 设置开关
                document.querySelectorAll('.toggle-switch').forEach(toggle => {
                    toggle.addEventListener('click', () => toggle.classList.toggle('active'));
                });
                
                // 历史记录标签
                document.querySelectorAll('.history-tab').forEach(tab => {
                    tab.addEventListener('click', () => {
                        document.querySelectorAll('.history-tab').forEach(t => t.classList.remove('active'));
                        tab.classList.add('active');
                        this.renderHistoryList(tab.dataset.tab);
                    });
                });
                
                // 点击遮罩关闭侧边栏
                document.addEventListener('click', (e) => {
                    if (Utils.isMobile()) {
                        const sidebar = document.getElementById('sidebar');
                        const historyPanel = document.getElementById('historyPanel');
                        
                        if (sidebar.classList.contains('show') && 
                            !sidebar.contains(e.target) && 
                            e.target.id !== 'menuBtn') {
                            this.toggleSidebar(false);
                        }
                        
                        if (historyPanel.classList.contains('show') && 
                            !historyPanel.contains(e.target) && 
                            e.target.id !== 'historyBtn') {
                            this.toggleHistoryPanel(false);
                        }
                    }
                });
            },
            
            // 发送消息
            async sendMessage() {
                const input = document.getElementById('messageInput');
                const content = input.value.trim();
                
                if (!content || AppState.isGenerating) return;
                
                const session = SessionManager.getCurrent();
                if (!session) return;
                
                // 添加用户消息
                SessionManager.addMessage(session.id, { role: 'user', content });
                input.value = '';
                input.style.height = 'auto';
                
                this.renderMessages();
                this.renderSessionList();
                
                // 开始生成
                AppState.isGenerating = true;
                this.updateSendButton();
                
                // 显示加载状态
                const loadingId = this.showLoading();
                
                // 超时提醒
                let timeoutId = null;
                if (AppState.settings.timeoutWarning && Utils.isMobile()) {
                    timeoutId = setTimeout(() => {
                        this.showToast('生成时间较长，请保持页面打开...', 'warning');
                    }, 30000);
                }
                
                try {
                    // 构建消息历史
                    const messages = session.messages.map(m => ({
                        role: m.role,
                        content: m.content
                    }));
                    
                    // 调用 API
                    let assistantContent = '';
                    
                    for await (const data of API.sendMessage(messages, (chunk, full) => {
                        assistantContent = full;
                        this.updateLoading(loadingId, full);
                    })) {
                        // 处理流式数据
                    }
                    
                    // 清除超时提醒
                    if (timeoutId) clearTimeout(timeoutId);
                    
                    // 移除加载状态
                    this.removeLoading(loadingId);
                    
                    // 添加助手消息
                    if (assistantContent) {
                        SessionManager.addMessage(session.id, { role: 'assistant', content: assistantContent });
                        
                        // 检测并保存生成结果
                        this.detectAndSaveResults(assistantContent);
                    }
                    
                    this.renderMessages();
                    this.renderSessionList();
                    
                    // 显示成功通知
                    if (AppState.settings.notification && assistantContent.includes('http')) {
                        this.showToast('内容生成完成！', 'success');
                    }
                    
                } catch (error) {
                    console.error('生成失败:', error);
                    this.removeLoading(loadingId);
                    SessionManager.addMessage(session.id, { 
                        role: 'assistant', 
                        content: `生成失败: ${error.message}`,
                        isError: true
                    });
                    this.renderMessages();
                    this.showToast('生成失败，请重试', 'error');
                } finally {
                    AppState.isGenerating = false;
                    this.updateSendButton();
                    if (timeoutId) clearTimeout(timeoutId);
                }
            },
            
            // 检测并保存生成结果
            detectAndSaveResults(content) {
                const urls = Utils.extractUrls(content);
                
                urls.forEach(url => {
                    const mediaType = Utils.isMediaUrl(url);
                    
                    if (mediaType === 'video') {
                        ResultManager.add('videos', {
                            url,
                            title: '生成的视频',
                            sessionId: AppState.currentSessionId
                        });
                    } else if (mediaType === 'image') {
                        ResultManager.add('images', {
                            url,
                            title: '生成的图片',
                            sessionId: AppState.currentSessionId
                        });
                    }
                });
                
                // 检测脚本
                if (content.includes('脚本') || content.includes('script') || content.includes('场景')) {
                    ResultManager.add('scripts', {
                        content: content.substring(0, 500),
                        title: '生成的脚本',
                        sessionId: AppState.currentSessionId
                    });
                }
            },
            
            // 渲染界面
            render() {
                this.renderSessionList();
                this.renderMessages();
                this.renderHistoryList('videos');
            },
            
            // 渲染会话列表
            renderSessionList() {
                const list = document.getElementById('sessionList');
                const sessions = AppState.sessions;
                
                if (sessions.length === 0) {
                    list.innerHTML = '<div style="padding:20px;text-align:center;color:#888;">暂无会话</div>';
                    return;
                }
                
                list.innerHTML = sessions.map(session => `
                    <div class="session-item ${session.id === AppState.currentSessionId ? 'active' : ''}" 
                         data-id="${session.id}">
                        <div class="session-title">${Utils.escapeHtml(session.title)}</div>
                        <div class="session-time">${Utils.formatTime(session.updatedAt)}</div>
                        <button class="session-delete" data-delete="${session.id}">🗑️</button>
                    </div>
                `).join('');
                
                // 绑定点击事件
                list.querySelectorAll('.session-item').forEach(item => {
                    item.addEventListener('click', (e) => {
                        if (e.target.classList.contains('session-delete')) {
                            e.stopPropagation();
                            if (confirm('确定删除此会话？')) {
                                SessionManager.delete(e.target.dataset.delete);
                                this.render();
                            }
                        } else {
                            SessionManager.switch(item.dataset.id);
                            this.render();
                            this.toggleSidebar(false);
                        }
                    });
                });
            },
            
            // 渲染消息列表
            renderMessages() {
                const container = document.getElementById('chatMessages');
                const session = SessionManager.getCurrent();
                
                if (!session || session.messages.length === 0) {
                    container.innerHTML = `
                        <div class="empty-state">
                            <div class="empty-icon">🧘</div>
                            <div class="empty-title">禅意视频创作助手</div>
                            <div class="empty-desc">
                                专注于养生禅修领域的AI视频创作<br>
                                支持脚本生成、图片生成、视频生成
                            </div>
                            <div class="quick-actions">
                                <button class="quick-action-btn" data-action="生成一个哲理留白视频">生成哲理留白视频</button>
                                <button class="quick-action-btn" data-action="生成一个静心冥想图片">生成静心图片</button>
                                <button class="quick-action-btn" data-action="检测这段内容的合规性">违禁词检测</button>
                                <button class="quick-action-btn" data-action="帮我写一个禅意风格的视频脚本">写视频脚本</button>
                            </div>
                        </div>
                    `;
                    
                    // 快捷操作绑定
                    container.querySelectorAll('.quick-action-btn').forEach(btn => {
                        btn.addEventListener('click', () => {
                            document.getElementById('messageInput').value = btn.dataset.action;
                            this.sendMessage();
                        });
                    });
                    
                    return;
                }
                
                container.innerHTML = session.messages.map(msg => this.renderMessage(msg)).join('');
                container.scrollTop = container.scrollHeight;
            },
            
            // 渲染单条消息
            renderMessage(msg) {
                const content = Utils.escapeHtml(msg.content);
                
                // 检测并渲染媒体
                const urls = Utils.extractUrls(msg.content);
                let mediaHtml = '';
                
                urls.forEach(url => {
                    const mediaType = Utils.isMediaUrl(url);
                    if (mediaType === 'video') {
                        mediaHtml += `
                            <div class="result-media">
                                <video controls preload="metadata">
                                    <source src="${url}" type="video/mp4">
                                </video>
                            </div>
                        `;
                    } else if (mediaType === 'image') {
                        mediaHtml += `
                            <div class="result-media">
                                <img src="${url}" alt="生成的图片" loading="lazy">
                            </div>
                        `;
                    }
                });
                
                // 替换URL为链接
                let processedContent = content;
                urls.forEach(url => {
                    const mediaType = Utils.isMediaUrl(url);
                    if (!mediaType) {
                        processedContent = processedContent.replace(
                            url, 
                            `<a href="${url}" target="_blank" class="result-link">🔗 ${url.substring(0, 50)}...</a>`
                        );
                    }
                });
                
                // 处理换行和JSON格式
                processedContent = processedContent
                    .replace(/\n/g, '<br>')
                    .replace(/```(\w*)\n([\s\S]*?)```/g, '<pre><code>$2</code></pre>')
                    .replace(/`([^`]+)`/g, '<code>$1</code>');
                
                return `
                    <div class="message ${msg.role} ${msg.isError ? 'error' : ''}">
                        ${processedContent}
                        ${mediaHtml}
                    </div>
                `;
            },
            
            // 渲染历史记录列表
            renderHistoryList(type) {
                const list = document.getElementById('historyList');
                const results = ResultManager.get(type);
                
                if (results.length === 0) {
                    list.innerHTML = '<div style="padding:20px;text-align:center;color:#888;">暂无记录</div>';
                    return;
                }
                
                list.innerHTML = results.map(result => `
                    <div class="history-item" data-url="${result.url || ''}">
                        <div class="history-item-title">${Utils.escapeHtml(result.title)}</div>
                        <div class="history-item-info">${Utils.formatTime(result.createdAt)}</div>
                    </div>
                `).join('');
                
                // 点击打开链接
                list.querySelectorAll('.history-item').forEach(item => {
                    item.addEventListener('click', () => {
                        const url = item.dataset.url;
                        if (url) window.open(url, '_blank');
                    });
                });
            },
            
            // 显示加载状态
            showLoading() {
                const id = Utils.generateId();
                const container = document.getElementById('chatMessages');
                
                const loadingHtml = `
                    <div class="loading-indicator" id="loading-${id}">
                        <div class="typing-dots">
                            <span></span><span></span><span></span>
                        </div>
                        <div>
                            <div class="loading-text">正在生成...</div>
                            <div class="loading-progress" id="progress-${id}"></div>
                        </div>
                    </div>
                `;
                
                container.insertAdjacentHTML('beforeend', loadingHtml);
                container.scrollTop = container.scrollHeight;
                
                return id;
            },
            
            // 更新加载状态
            updateLoading(id, content) {
                const progress = document.getElementById(`progress-${id}`);
                if (progress) {
                    const length = content.length;
                    if (length > 100) {
                        progress.textContent = `已生成 ${length} 字符...`;
                    }
                }
            },
            
            // 移除加载状态
            removeLoading(id) {
                const loading = document.getElementById(`loading-${id}`);
                if (loading) loading.remove();
            },
            
            // 更新发送按钮状态
            updateSendButton() {
                const btn = document.getElementById('sendBtn');
                btn.disabled = AppState.isGenerating;
                btn.textContent = AppState.isGenerating ? '⏳' : '➤';
            },
            
            // 切换侧边栏
            toggleSidebar(show) {
                const sidebar = document.getElementById('sidebar');
                if (show === undefined) {
                    sidebar.classList.toggle('show');
                } else {
                    sidebar.classList.toggle('show', show);
                }
            },
            
            // 切换历史面板
            toggleHistoryPanel(show) {
                const panel = document.getElementById('historyPanel');
                if (show === undefined) {
                    panel.classList.toggle('show');
                } else {
                    panel.classList.toggle('show', show);
                }
            },
            
            // 显示设置
            showSettings() {
                document.getElementById('apiTokenInput').value = AppState.settings.token;
                document.getElementById('projectIdInput').value = AppState.settings.projectId;
                document.getElementById('autoSaveToggle').classList.toggle('active', AppState.settings.autoSave);
                document.getElementById('notificationToggle').classList.toggle('active', AppState.settings.notification);
                document.getElementById('timeoutToggle').classList.toggle('active', AppState.settings.timeoutWarning);
                document.getElementById('settingsModal').classList.add('show');
            },
            
            // 隐藏设置
            hideSettings() {
                document.getElementById('settingsModal').classList.remove('show');
            },
            
            // 保存设置
            saveSettings() {
                AppState.settings.token = document.getElementById('apiTokenInput').value;
                AppState.settings.projectId = document.getElementById('projectIdInput').value;
                AppState.settings.autoSave = document.getElementById('autoSaveToggle').classList.contains('active');
                AppState.settings.notification = document.getElementById('notificationToggle').classList.contains('active');
                AppState.settings.timeoutWarning = document.getElementById('timeoutToggle').classList.contains('active');
                
                SessionManager.save();
                this.hideSettings();
                this.showToast('设置已保存', 'success');
            },
            
            // 加载设置
            loadSettings() {
                // 已在 SessionManager.init() 中加载
            },
            
            // 显示 Toast 通知
            showToast(message, type = 'info') {
                const container = document.getElementById('toastContainer');
                const toast = document.createElement('div');
                toast.className = `toast ${type}`;
                toast.innerHTML = `
                    <span>${type === 'success' ? '✅' : type === 'error' ? '❌' : type === 'warning' ? '⚠️' : 'ℹ️'}</span>
                    <span>${message}</span>
                `;
                container.appendChild(toast);
                
                setTimeout(() => {
                    toast.style.opacity = '0';
                    setTimeout(() => toast.remove(), 300);
                }, 3000);
            }
        };

        // ==================== 初始化应用 ====================
        document.addEventListener('DOMContentLoaded', () => {
            SessionManager.init();
            UI.init();
            
            // 注册 Service Worker - 暂时禁用
            // if ('serviceWorker' in navigator) {
            //     navigator.serviceWorker.register('/static/sw.js')
            //         .then(reg => console.log('Service Worker 注册成功'))
            //         .catch(err => console.log('Service Worker 注册失败:', err));
            // }
        });
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="专业课小能手">
<meta name="theme-color" content="#88A0A8">
<meta name="mobile-web-app-capable" content="yes">
<title>专业课小能手 - 思维导图复习</title>

<!-- 说明：用户使用手机浏览器打开本文件后，点击"添加到主屏幕"即可像原生 App 一样使用（全屏、竖屏、独立窗口） -->

<style>
/* ==================== 全局样式 ==================== */
:root {
  --primary: #88A0A8;
  --primary-light: #98DFE7;
  --primary-dark: #6B838C;
  --primary-ultra-light: #D6EFF0;
  --accent: #98DFE7;
  --bg: #FEFDF9;
  --card-bg: #FFFFFF;
  --text: #2C3E50;
  --text-secondary: #88A0A8;
  --text-tertiary: #B8C8CC;
  --separator: #E8F3F4;
  --red: #FF8A8A;
  --yellow: #FFD166;
  --green: #88D8B0;
  --blue: #7FB3D5;
  --orange: #FFB347;
  --purple: #B19CD9;
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
  --nav-height: 56px;
  --drawer-width: 280px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
  -webkit-touch-callout: none;
}

html, body {
  height: 100%;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", "PingFang SC", "Microsoft YaHei", sans-serif;
  background: var(--bg);
  color: var(--text);
  font-size: 16px;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

button {
  font-family: inherit;
  cursor: pointer;
  border: none;
  background: none;
  font-size: 16px;
  color: inherit;
}

input, textarea, select {
  font-family: inherit;
  font-size: 16px;
}

/* ==================== 顶部标题栏 ==================== */
.app-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: calc(var(--nav-height) + var(--safe-top));
  padding-top: var(--safe-top);
  background: var(--primary);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-left: 8px;
  padding-right: 8px;
  z-index: 100;
  box-shadow: 0 1px 3px rgba(0,0,0,0.12);
}

.header-btn {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  color: #fff;
  font-size: 22px;
  transition: background 0.2s;
}

.header-btn:active {
  background: rgba(255,255,255,0.2);
}

.app-title {
  font-size: 17px;
  font-weight: 600;
  letter-spacing: 0.5px;
}

/* ==================== 抽屉导航 ==================== */
.drawer-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  z-index: 200;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s;
}

.drawer-overlay.open {
  opacity: 1;
  pointer-events: auto;
}

.drawer {
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: var(--drawer-width);
  max-width: 85vw;
  background: #fff;
  z-index: 201;
  transform: translateX(-100%);
  transition: transform 0.3s ease;
  display: flex;
  flex-direction: column;
  padding-top: var(--safe-top);
}

.drawer.open {
  transform: translateX(0);
}

.drawer-header {
  background: var(--primary);
  color: #fff;
  padding: 20px 16px;
  min-height: 140px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.drawer-header .app-icon {
  width: 56px;
  height: 56px;
  border-radius: 14px;
  background: rgba(255,255,255,0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  margin-bottom: 10px;
}

.drawer-header .app-name {
  font-size: 20px;
  font-weight: 700;
}

.drawer-header .app-subtitle {
  font-size: 13px;
  opacity: 0.8;
  margin-top: 2px;
}

.drawer-menu {
  flex: 1;
  overflow-y: auto;
  padding: 8px 0;
}

.drawer-section-title {
  font-size: 13px;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  padding: 16px 16px 6px;
  font-weight: 600;
}

.drawer-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  min-height: 44px;
  font-size: 16px;
  color: var(--text);
  transition: background 0.2s;
  text-align: left;
  width: 100%;
}

.drawer-item:active {
  background: var(--separator);
}

.drawer-item.active {
  background: var(--primary-ultra-light);
  color: var(--primary);
}

.drawer-item .icon {
  width: 28px;
  text-align: center;
  font-size: 20px;
}

.drawer-item .label {
  flex: 1;
}

.drawer-item .badge {
  background: var(--primary);
  color: #fff;
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 10px;
  min-width: 20px;
  text-align: center;
}

/* ==================== 主内容区 ==================== */
.app-content {
  position: fixed;
  top: calc(var(--nav-height) + var(--safe-top));
  left: 0;
  right: 0;
  bottom: 0;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  padding-bottom: 80px;
}

/* ==================== 首页 ==================== */
.home-section {
  padding: 16px;
}

.section-title {
  font-size: 28px;
  font-weight: 800;
  color: var(--text);
  margin-bottom: 4px;
  padding: 0 4px;
}

.section-subtitle {
  font-size: 15px;
  color: var(--text-secondary);
  margin-bottom: 16px;
  padding: 0 4px;
}

.subject-card {
  background: var(--card-bg);
  border-radius: 16px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  transition: transform 0.15s;
}

.subject-card:active {
  transform: scale(0.98);
}

.subject-card-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.subject-icon {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  flex-shrink: 0;
}

.subject-info {
  flex: 1;
  min-width: 0;
}

.subject-name {
  font-size: 17px;
  font-weight: 600;
  color: var(--text);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.subject-meta {
  font-size: 13px;
  color: var(--text-secondary);
  margin-top: 2px;
}

.subject-actions {
  display: flex;
  gap: 8px;
}

.subject-action-btn {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  background: var(--bg);
}

.progress-bar {
  height: 8px;
  background: var(--separator);
  border-radius: 4px;
  overflow: hidden;
  margin-top: 4px;
}

.progress-fill {
  height: 100%;
  border-radius: 4px;
  transition: width 0.3s;
}

.progress-text {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 4px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: var(--text-secondary);
}

.empty-state .emoji {
  font-size: 64px;
  margin-bottom: 16px;
}

.empty-state .text {
  font-size: 17px;
}

/* ==================== 思维导图列表 ==================== */
.mindmap-list-item {
  background: var(--card-bg);
  border-radius: 14px;
  margin-bottom: 10px;
  box-shadow: 0 1px 2px rgba(0,0,0,0.06);
  position: relative;
  overflow: hidden;
  touch-action: pan-y;
}

.mindmap-list-item:active .mm-item-content {
  background: var(--bg);
}

/* 滑动操作按钮层 */
.mm-item-actions {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  display: flex;
  align-items: stretch;
  gap: 1px;
}

.mm-action-btn {
  width: 72px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-size: 12px;
  gap: 2px;
  border: none;
  cursor: pointer;
}

.mm-action-btn .icon {
  font-size: 20px;
}

.mm-action-pin { background: var(--blue); }
.mm-action-star { background: var(--orange); }
.mm-action-del { background: var(--red); }

/* 前景内容层 */
.mm-item-content {
  position: relative;
  z-index: 2;
  background: var(--card-bg);
  padding: 14px 16px;
  display: flex;
  align-items: center;
  gap: 12px;
  transition: transform 0.25s ease;
  will-change: transform;
}

.mm-item-content.pinned {
  border-left: 4px solid var(--blue);
}

.pin-badge {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  background: var(--blue);
  color: #fff;
  font-size: 11px;
  padding: 1px 6px;
  border-radius: 8px;
  margin-left: 6px;
}

.mm-icon {
  font-size: 24px;
  flex-shrink: 0;
}

.mm-info {
  flex: 1;
  min-width: 0;
}

.mm-title {
  font-size: 16px;
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.mm-meta {
  font-size: 13px;
  color: var(--text-secondary);
}

.star-btn {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
}

/* ==================== 浮动按钮 ==================== */
.fab {
  position: fixed;
  right: 20px;
  bottom: calc(24px + var(--safe-bottom));
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: var(--primary);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  box-shadow: 0 4px 12px rgba(45,90,76,0.4);
  z-index: 90;
  transition: transform 0.2s;
}

.fab:active {
  transform: scale(0.9);
}

/* ==================== 思维导图编辑器 ==================== */
.mindmap-editor {
  position: fixed;
  top: calc(var(--nav-height) + var(--safe-top));
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
}

.mm-toolbar {
  display: flex;
  gap: 6px;
  padding: 8px 12px;
  background: var(--card-bg);
  border-bottom: 1px solid var(--separator);
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  flex-shrink: 0;
}

.tool-btn {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 8px 12px;
  border-radius: 8px;
  background: var(--bg);
  font-size: 13px;
  white-space: nowrap;
  min-height: 36px;
  flex-shrink: 0;
}

.tool-btn:active {
  opacity: 0.6;
}

.tool-btn.active {
  background: var(--primary);
  color: #fff;
}

.tool-btn .icon {
  font-size: 16px;
}

.mm-canvas {
  flex: 1;
  overflow: auto;
  -webkit-overflow-scrolling: touch;
  position: relative;
  background: var(--bg);
  background-image: radial-gradient(circle, #D1D1D6 1px, transparent 1px);
  background-size: 20px 20px;
}

.mm-tree {
  padding: 20px;
  min-width: fit-content;
}

.node {
  position: relative;
  margin-left: 24px;
  padding-left: 20px;
}

.node::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 50%;
  width: 2px;
  background: var(--text-tertiary);
}

.node::after {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  width: 18px;
  height: 2px;
  background: var(--text-tertiary);
}

.node:last-child::before {
  bottom: 50%;
}

.node-root {
  margin-left: 0;
  padding-left: 0;
}

.node-root::before, .node-root::after {
  display: none;
}

.node-content {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  background: var(--card-bg);
  border: 2px solid transparent;
  border-radius: 10px;
  padding: 8px 12px;
  margin: 4px 0;
  min-height: 44px;
  min-width: 44px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  cursor: pointer;
  transition: all 0.2s;
  max-width: 280px;
  vertical-align: top;
}

.node-content:active {
  transform: scale(0.97);
}

.node-content.selected {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(45,90,76,0.2);
}

.node-content.status-red {
  border-left: 4px solid var(--red);
}

.node-content.status-yellow {
  border-left: 4px solid var(--yellow);
}

.node-content.status-green {
  border-left: 4px solid var(--green);
}

.node-text {
  font-size: 15px;
  word-break: break-word;
  line-height: 1.4;
}

.node-badges {
  display: flex;
  gap: 2px;
  align-items: center;
  flex-shrink: 0;
}

.node-badge {
  font-size: 12px;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}

.node-badge.link { background: var(--blue); color: #fff; }
.node-badge.note { background: var(--orange); color: #fff; }
.node-badge.status { font-size: 14px; }

.node-toggle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: var(--primary);
  color: #fff;
  font-size: 14px;
  margin-right: 6px;
  flex-shrink: 0;
}

.node-children {
  display: block;
}

.node-children.collapsed {
  display: none;
}

/* ==================== 脑书模式（大纲） ==================== */
.outline-mode {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: var(--card-bg);
}

.outline-toolbar {
  padding: 8px 16px;
  background: var(--primary-ultra-light);
  border-bottom: 1px solid var(--separator);
  font-size: 13px;
  color: var(--text-secondary);
  flex-shrink: 0;
}

.outline-textarea {
  flex: 1;
  width: 100%;
  border: none;
  outline: none;
  padding: 16px;
  font-size: 15px;
  font-family: "SF Mono", "Courier New", monospace;
  line-height: 1.8;
  resize: none;
  -webkit-overflow-scrolling: touch;
}

/* ==================== 弹窗/Sheet ==================== */
.sheet-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  z-index: 300;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s;
}

.sheet-overlay.open {
  opacity: 1;
  pointer-events: auto;
}

.sheet {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--card-bg);
  border-radius: 16px 16px 0 0;
  z-index: 301;
  transform: translateY(100%);
  transition: transform 0.3s ease;
  max-height: 85vh;
  display: flex;
  flex-direction: column;
  padding-bottom: var(--safe-bottom);
}

.sheet.open {
  transform: translateY(0);
}

.sheet-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px;
  border-bottom: 1px solid var(--separator);
  flex-shrink: 0;
}

.sheet-title {
  font-size: 17px;
  font-weight: 600;
}

.sheet-close {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  color: var(--text-secondary);
  border-radius: 50%;
}

.sheet-close:active {
  background: var(--bg);
}

.sheet-body {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  padding: 16px;
}

.sheet-actions {
  padding: 8px 16px 16px;
  flex-shrink: 0;
}

/* ==================== 表单 ==================== */
.form-group {
  margin-bottom: 16px;
}

.form-label {
  display: block;
  font-size: 14px;
  color: var(--text-secondary);
  margin-bottom: 6px;
  font-weight: 500;
}

.form-input, .form-textarea, .form-select {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid var(--separator);
  border-radius: 10px;
  font-size: 16px;
  background: var(--card-bg);
  color: var(--text);
  outline: none;
  transition: border-color 0.2s;
}

.form-input:focus, .form-textarea:focus, .form-select:focus {
  border-color: var(--primary);
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
  font-family: "SF Mono", "Courier New", monospace;
  line-height: 1.6;
}

/* ==================== 按钮 ==================== */
.btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 14px 20px;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 500;
  min-height: 50px;
  width: 100%;
  transition: opacity 0.2s, transform 0.15s;
}

.btn:active {
  transform: scale(0.98);
}

.btn-primary {
  background: var(--primary);
  color: #fff;
}

.btn-secondary {
  background: var(--bg);
  color: var(--text);
}

.btn-danger {
  background: var(--red);
  color: #fff;
}

.btn-outline {
  background: transparent;
  border: 1px solid var(--primary);
  color: var(--primary);
}

.btn-row {
  display: flex;
  gap: 10px;
}

.btn-row .btn {
  flex: 1;
}

/* ==================== Action Sheet ==================== */
.action-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  min-height: 50px;
  font-size: 16px;
  border-bottom: 1px solid var(--separator);
  text-align: left;
  width: 100%;
}

.action-item:last-child {
  border-bottom: none;
}

.action-item:active {
  background: var(--bg);
}

.action-item .icon {
  font-size: 20px;
  width: 28px;
  text-align: center;
}

/* ==================== 标签/Badge 颜色 ==================== */
.color-red { background: var(--red); }
.color-yellow { background: var(--yellow); }
.color-green { background: var(--green); }
.color-blue { background: var(--blue); }
.color-purple { background: var(--purple); }
.color-orange { background: var(--orange); }
.color-teal { background: var(--primary); }
.color-indigo { background: #5856D6; }
.color-pink { background: #FF2D55; }

/* ==================== 随机抽查弹窗 ==================== */
.quiz-card {
  text-align: center;
  padding: 24px 16px;
}

.quiz-label {
  font-size: 13px;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 8px;
}

.quiz-content {
  font-size: 22px;
  font-weight: 600;
  margin-bottom: 16px;
  padding: 20px;
  background: var(--bg);
  border-radius: 14px;
}

.quiz-note {
  display: none;
  text-align: left;
  padding: 16px;
  background: var(--primary-ultra-light);
  border-radius: 12px;
  font-size: 15px;
  line-height: 1.6;
  margin-top: 12px;
  white-space: pre-wrap;
}

.quiz-note.show {
  display: block;
}

/* ==================== 番茄钟 ==================== */
.pomodoro-display {
  text-align: center;
  padding: 30px 20px;
}

.pomodoro-time {
  font-size: 72px;
  font-weight: 200;
  color: var(--primary);
  font-variant-numeric: tabular-nums;
  margin-bottom: 8px;
}

.pomodoro-status {
  font-size: 17px;
  color: var(--text-secondary);
  margin-bottom: 24px;
}

.pomodoro-circle {
  width: 200px;
  height: 200px;
  margin: 0 auto 24px;
  position: relative;
}

.pomodoro-circle svg {
  transform: rotate(-90deg);
}

.pomodoro-circle .time-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 48px;
  font-weight: 300;
  color: var(--primary);
  font-variant-numeric: tabular-nums;
}

.pomodoro-settings {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.pomodoro-settings .chip {
  flex: 1;
  padding: 10px;
  border-radius: 10px;
  background: var(--bg);
  text-align: center;
  font-size: 14px;
  color: var(--text);
}

.pomodoro-settings .chip.active {
  background: var(--primary);
  color: #fff;
}

/* ==================== Toast ==================== */
.toast {
  position: fixed;
  bottom: calc(100px + var(--safe-bottom));
  left: 50%;
  transform: translateX(-50%) translateY(100px);
  background: rgba(0,0,0,0.85);
  color: #fff;
  padding: 12px 24px;
  border-radius: 24px;
  font-size: 15px;
  z-index: 500;
  transition: transform 0.3s;
  white-space: nowrap;
  pointer-events: none;
}

.toast.show {
  transform: translateX(-50%) translateY(0);
}

/* ==================== 滚动条隐藏 ==================== */
::-webkit-scrollbar {
  display: none;
}

/* ==================== 设置页 ==================== */
.settings-group {
  background: var(--card-bg);
  border-radius: 14px;
  margin: 0 16px 16px;
  overflow: hidden;
}

.settings-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  min-height: 50px;
  border-bottom: 1px solid var(--separator);
  text-align: left;
  width: 100%;
  font-size: 16px;
}

.settings-item:last-child {
  border-bottom: none;
}

.settings-item:active {
  background: var(--bg);
}

.settings-item .icon {
  font-size: 20px;
  width: 28px;
  text-align: center;
}

.settings-item .label {
  flex: 1;
}

.settings-item .arrow {
  color: var(--text-tertiary);
  font-size: 20px;
}

/* ==================== 通用 ==================== */
.hidden { display: none !important; }
.page { display: none; }
.page.active { display: block; }

.mindmap-node-text-edit {
  border: 2px solid var(--primary);
  border-radius: 8px;
  padding: 6px 10px;
  font-size: 15px;
  outline: none;
  min-width: 100px;
}

.import-area {
  border: 2px dashed var(--text-tertiary);
  border-radius: 14px;
  padding: 30px 16px;
  text-align: center;
  margin-bottom: 16px;
}

.import-area .emoji {
  font-size: 48px;
  margin-bottom: 8px;
}

.file-input-hidden {
  position: absolute;
  width: 0;
  height: 0;
  opacity: 0;
}

</style>
</head>
<body>

<!-- ==================== 顶部标题栏 ==================== -->
<header class="app-header">
  <button class="header-btn" onclick="toggleDrawer()" aria-label="菜单">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
      <line x1="3" y1="6" x2="21" y2="6"/>
      <line x1="3" y1="12" x2="21" y2="12"/>
      <line x1="3" y1="18" x2="21" y2="18"/>
    </svg>
  </button>
  <span class="app-title" id="headerTitle">专业课小能手</span>
  <button class="header-btn" onclick="openBackupSheet()" aria-label="备份">
    <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
      <polyline points="17 8 12 3 7 8"/>
      <line x1="12" y1="3" x2="12" y2="15"/>
    </svg>
  </button>
</header>

<!-- ==================== 抽屉导航 ==================== -->
<div class="drawer-overlay" id="drawerOverlay" onclick="closeDrawer()"></div>
<aside class="drawer" id="drawer">
  <div class="drawer-header">
    <div class="app-icon">📚</div>
    <div class="app-name">专业课小能手</div>
    <div class="app-subtitle">复习思维导图助手</div>
  </div>
  <nav class="drawer-menu">
    <button class="drawer-item active" onclick="navigateTo('home')">
      <span class="icon">🏠</span>
      <span class="label">首页</span>
    </button>
    <div class="drawer-section-title">我的科目</div>
    <div id="drawerSubjects"></div>
    <div class="drawer-section-title">收藏与工具</div>
    <button class="drawer-item" onclick="navigateTo('favorites')">
      <span class="icon">⭐</span>
      <span class="label">收藏夹</span>
      <span class="badge" id="favBadge" style="display:none">0</span>
    </button>
    <button class="drawer-item" onclick="navigateTo('pomodoro')">
      <span class="icon">🍅</span>
      <span class="label">番茄专注</span>
    </button>
    <button class="drawer-item" onclick="navigateTo('ai')">
      <span class="icon">🤖</span>
      <span class="label">AI 助手</span>
    </button>
    <div class="drawer-section-title">系统</div>
    <button class="drawer-item" onclick="navigateTo('settings')">
      <span class="icon">⚙️</span>
      <span class="label">设置</span>
    </button>
    <button class="drawer-item" onclick="navigateTo('about')">
      <span class="icon">ℹ️</span>
      <span class="label">关于</span>
    </button>
  </nav>
</aside>

<!-- ==================== 主内容区 ==================== -->
<main class="app-content" id="appContent">

  <!-- 首页 -->
  <div class="page active" id="page-home">
    <div class="home-section">
      <h1 class="section-title">首页</h1>
      <p class="section-subtitle">选择科目开始复习，查看进度统计</p>
      <div id="subjectList"></div>
    </div>
  </div>

  <!-- 科目详情 -->
  <div class="page" id="page-subject">
    <div class="home-section">
      <h1 class="section-title" id="subjectDetailTitle">科目</h1>
      <p class="section-subtitle">点击导图进入编辑，长按可删除</p>
      <div id="mindmapList"></div>
    </div>
  </div>

  <!-- 收藏夹 -->
  <div class="page" id="page-favorites">
    <div class="home-section">
      <h1 class="section-title">收藏夹</h1>
      <p class="section-subtitle">你星标的导图集合</p>
      <div id="favoritesList"></div>
    </div>
  </div>

  <!-- 番茄钟 -->
  <div class="page" id="page-pomodoro">
    <div class="home-section">
      <h1 class="section-title">番茄专注</h1>
      <p class="section-subtitle">25分钟专注复习，5分钟休息</p>
      <div class="pomodoro-display">
        <div class="pomodoro-circle">
          <svg width="200" height="200" viewBox="0 0 200 200">
            <circle cx="100" cy="100" r="90" fill="none" stroke="#E5E5EA" stroke-width="8"/>
            <circle id="pomodoroProgress" cx="100" cy="100" r="90" fill="none" stroke="#88A0A8" stroke-width="8" stroke-linecap="round" stroke-dasharray="565.48" stroke-dashoffset="0"/>
          </svg>
          <div class="time-text" id="pomodoroTime">25:00</div>
        </div>
        <div class="pomodoro-status" id="pomodoroStatus">准备开始专注</div>
        <div class="pomodoro-settings">
          <button class="chip active" onclick="setPomodoroMode(25,5,'专注')">专注 25'</button>
          <button class="chip" onclick="setPomodoroMode(15,3,'短专注')">短 15'</button>
          <button class="chip" onclick="setPomodoroMode(50,10,'长专注')">长 50'</button>
        </div>
        <div class="btn-row">
          <button class="btn btn-primary" id="pomodoroStartBtn" onclick="togglePomodoro()">▶ 开始专注</button>
          <button class="btn btn-secondary" onclick="resetPomodoro()">重置</button>
        </div>
      </div>
    </div>
  </div>

  <!-- AI 助手 -->
  <div class="page" id="page-ai">
    <div class="home-section">
      <h1 class="section-title">AI 助手</h1>
      <p class="section-subtitle">复习辅助与知识问答（本地模板）</p>
      <div class="settings-group">
        <button class="settings-item" onclick="aiGenerateQuiz()">
          <span class="icon">🎲</span>
          <span class="label">从当前导图随机出题</span>
          <span class="arrow">›</span>
        </button>
        <button class="settings-item" onclick="aiSummary()">
          <span class="icon">📊</span>
          <span class="label">导图复习进度总览</span>
          <span class="arrow">›</span>
        </button>
        <button class="settings-item" onclick="aiTips()">
          <span class="icon">💡</span>
          <span class="label">专业课复习建议</span>
          <span class="arrow">›</span>
        </button>
      </div>
      <div id="aiOutput" style="padding:0 16px; white-space:pre-wrap; font-size:15px; line-height:1.7; color:var(--text);"></div>
    </div>
  </div>

  <!-- 设置 -->
  <div class="page" id="page-settings">
    <div class="home-section">
      <h1 class="section-title">设置</h1>
      <p class="section-subtitle">数据备份与系统管理</p>
      <div class="settings-group">
        <button class="settings-item" onclick="exportBackup()">
          <span class="icon">📤</span>
          <span class="label">导出全部数据（JSON）</span>
          <span class="arrow">›</span>
        </button>
        <button class="settings-item" onclick="document.getElementById('importBackupFile').click()">
          <span class="icon">📥</span>
          <span class="label">导入备份恢复</span>
          <span class="arrow">›</span>
        </button>
        <input type="file" id="importBackupFile" accept=".json" class="file-input-hidden" onchange="importBackup(event)">
      </div>
      <div class="settings-group">
        <button class="settings-item" onclick="manageSubjects()">
          <span class="icon">📚</span>
          <span class="label">管理科目（增删改）</span>
          <span class="arrow">›</span>
        </button>
      </div>
      <div class="settings-group">
        <button class="settings-item" onclick="clearAllData()" style="color:var(--red);">
          <span class="icon">🗑️</span>
          <span class="label">清空所有数据</span>
          <span class="arrow">›</span>
        </button>
      </div>
    </div>
  </div>

  <!-- 关于 -->
  <div class="page" id="page-about">
    <div class="home-section" style="text-align:center; padding-top:40px;">
      <div style="font-size:72px; margin-bottom:16px;">📚</div>
      <h1 style="font-size:24px; margin-bottom:4px;">专业课小能手</h1>
      <p style="color:var(--text-secondary); margin-bottom:24px;">版本 1.0.0 · PWA</p>
      <div style="text-align:left; background:var(--card-bg); border-radius:14px; padding:16px; font-size:15px; line-height:1.8; color:var(--text-secondary);">
        <p style="margin-bottom:8px;"><b>📌 使用方法</b></p>
        <p style="margin-bottom:8px;">1. 用手机浏览器打开本页面</p>
        <p style="margin-bottom:8px;">2. 点击浏览器底部"添加到主屏幕"</p>
        <p style="margin-bottom:8px;">3. 从桌面打开即可全屏运行，无浏览器地址栏</p>
        <p style="margin-bottom:16px;">4. 竖屏锁定，体验如原生 App</p>
        <p style="margin-bottom:8px;"><b>🔒 数据安全</b></p>
        <p>所有数据保存在本地 localStorage，不上传任何服务器。建议定期导出备份。</p>
      </div>
    </div>
  </div>

</main>

<!-- ==================== 思维导图编辑器（独立全屏） ==================== -->
<div class="mindmap-editor hidden" id="mindmapEditor">
  <div class="mm-toolbar">
    <button class="tool-btn" onclick="mmBackToList()" title="返回">
      <span class="icon">‹</span> 返回
    </button>
    <button class="tool-btn" onclick="mmExpandAll()" title="全展开">
      <span class="icon">📂</span>全展开
    </button>
    <button class="tool-btn" onclick="mmCollapseAll()" title="全折叠">
      <span class="icon">📁</span>全折叠
    </button>
    <button class="tool-btn" onclick="mmToggleRecall()" id="recallBtn" title="回忆模式">
      <span class="icon">🙈</span>回忆
    </button>
    <button class="tool-btn" onclick="mmRandomQuiz()" title="随机抽查">
      <span class="icon">🎲</span>抽查
    </button>
    <button class="tool-btn" onclick="mmToggleOutline()" id="outlineToggleBtn" title="脑书模式">
      <span class="icon">📖</span>脑书
    </button>
    <button class="tool-btn" onclick="mmImportToCurrent()" title="导入大纲">
      <span class="icon">📥</span>导入
    </button>
    <button class="tool-btn" onclick="mmExportPNG()" title="导出PNG">
      <span class="icon">🖼️</span>PNG
    </button>
    <button class="tool-btn" onclick="mmExportTXT()" title="导出文本">
      <span class="icon">📄</span>大纲
    </button>
  </div>

  <!-- 树形视图 -->
  <div class="mm-canvas" id="mmCanvas">
    <div class="mm-tree" id="mmTree"></div>
  </div>

  <!-- 脑书模式 -->
  <div class="outline-mode hidden" id="outlineMode">
    <div class="outline-toolbar">
      💡 每行一个节点，用空格/Tab缩进表示层级。修改后点击"应用"同步回导图。
    </div>
    <textarea class="outline-textarea" id="outlineTextarea" placeholder="中心主题&#10;  子节点1&#10;    孙节点1&#10;  子节点2"></textarea>
    <div class="sheet-actions">
      <div class="btn-row">
        <button class="btn btn-secondary" onclick="mmToggleOutline()">取消</button>
        <button class="btn btn-primary" onclick="applyOutline()">应用到导图</button>
      </div>
    </div>
  </div>
</div>

<!-- ==================== 浮动+按钮 ==================== -->
<button class="fab" id="fab" onclick="fabAction()">+</button>

<!-- ==================== Sheet 弹窗容器 ==================== -->
<div class="sheet-overlay" id="sheetOverlay" onclick="closeSheet()"></div>
<div class="sheet" id="sheet">
  <div class="sheet-header">
    <span class="sheet-title" id="sheetTitle">标题</span>
    <button class="sheet-close" onclick="closeSheet()">×</button>
  </div>
  <div class="sheet-body" id="sheetBody"></div>
  <div class="sheet-actions" id="sheetActions"></div>
</div>

<!-- ==================== Toast ==================== -->
<div class="toast" id="toast"></div>

<!-- ==================== 隐藏文件输入 ==================== -->
<input type="file" id="importOutlineFile" accept=".txt,.md,.opml,.mm,.json,.xml,.csv" class="file-input-hidden" onchange="handleOutlineFile(event)">
<input type="file" id="importMmFile" accept=".txt,.md,.opml,.mm,.json,.xml,.csv" class="file-input-hidden" onchange="handleMmFile(event)">

<script>
// ==================== PWA：Manifest（Blob URL 内联） ====================
const manifest = {
  name: "专业课小能手",
  short_name: "专业课小手",
  description: "专业课复习思维导图工具，支持无限层级、脑书模式、随机抽查、进度统计",
  display: "standalone",
  orientation: "portrait",
  background_color: "#88A0A8",
  theme_color: "#88A0A8",
  start_url: ".",
  scope: "./",
  icons: [
    {
      src: "data:image/svg+xml;utf8," + encodeURIComponent(
        '<svg xmlns="http://www.w3.org/2000/svg" width="512" height="512" viewBox="0 0 512 512">' +
        '<defs>' +
        '<filter id="felt" x="-20%" y="-20%" width="140%" height="140%">' +
        '<feTurbulence type="fractalNoise" baseFrequency="0.035" numOctaves="4" result="noise"/>' +
        '<feDiffuseLighting in="noise" lighting-color="#fff" surfaceScale="1.2" result="light">' +
        '<feDistantLight azimuth="60" elevation="55"/>' +
        '</feDiffuseLighting>' +
        '<feBlend in="SourceGraphic" in2="light" mode="multiply"/>' +
        '</filter>' +
        '<filter id="softShadow" x="-50%" y="-50%" width="200%" height="200%">' +
        '<feDropShadow dx="0" dy="3" stdDeviation="3" flood-color="#000" flood-opacity="0.12"/>' +
        '</filter>' +
        '</defs>' +
        '<rect width="512" height="512" rx="120" fill="#FFFDF5" filter="url(#felt)"/>' +
        '<path d="M0 355 Q100 325 210 350 Q320 375 430 345 Q470 335 512 350 L512 512 L0 512 Z" fill="#B8E3EB" filter="url(#felt)"/>' +
        '<path d="M0 390 Q90 360 200 385 Q310 410 420 380 Q470 370 512 385 L512 512 L0 512 Z" fill="#D6EFF0" opacity="0.85" filter="url(#felt)"/>' +
        '<g filter="url(#softShadow)">' +
        '<circle cx="115" cy="145" r="34" fill="#F8C3C2"/>' +
        '<circle cx="240" cy="98" r="34" fill="#FFD98C"/>' +
        '<circle cx="375" cy="132" r="34" fill="#C5E8B8"/>' +
        '<circle cx="182" cy="218" r="34" fill="#B8DDF2"/>' +
        '<circle cx="320" cy="242" r="34" fill="#E2F0CB" stroke="#B8DDB8" stroke-width="3" fill-opacity="0.9"/>' +
        '<circle cx="105" cy="238" r="34" fill="#F8C3C2"/>' +
        '<path d="M115 145 Q150 182 182 218 M240 98 Q210 160 182 218 M375 132 Q350 190 320 242 M182 218 Q250 230 320 242 M105 238 Q145 228 182 218" fill="none" stroke="#9E9E9E" stroke-width="5" stroke-linecap="round"/>' +
        '<line x1="320" y1="242" x2="398" y2="184" stroke="#9E9E9E" stroke-width="5" stroke-linecap="round"/>' +
        '</g>' +
        '<g transform="translate(300 228) rotate(-25)" filter="url(#softShadow)">' +
        '<rect x="0" y="0" width="165" height="48" rx="14" fill="#F8C66A"/>' +
        '<rect x="128" y="-10" width="48" height="68" rx="14" fill="#F5A29C"/>' +
        '<rect x="140" y="-4" width="24" height="56" rx="6" fill="#E8E8E8"/>' +
        '<rect x="140" y="4" width="24" height="8" fill="#CFCFCF"/>' +
        '<rect x="140" y="20" width="24" height="8" fill="#CFCFCF"/>' +
        '<rect x="140" y="36" width="24" height="8" fill="#CFCFCF"/>' +
        '<path d="M0 42 L34 70 L0 48 Z" fill="#E8C38A"/>' +
        '<path d="M4 44 L30 66 L4 50 Z" fill="#5A4A3A"/>' +
        '</g>' +
        '<g transform="translate(42 288)" filter="url(#softShadow)">' +
        '<ellipse cx="130" cy="105" rx="95" ry="70" fill="#7FB3D5"/>' +
        '<path d="M60 75 Q110 45 160 75 Q190 100 170 130 Q130 160 80 145 Q40 125 60 75" fill="#A8CFE8"/>' +
        '<ellipse cx="105" cy="100" rx="85" ry="60" fill="#9ECAE1"/>' +
        '<circle cx="95" cy="95" r="9" fill="#2C3E50"/>' +
        '<circle cx="150" cy="95" r="9" fill="#2C3E50"/>' +
        '<circle cx="98" cy="91" r="3" fill="#fff"/>' +
        '<circle cx="153" cy="91" r="3" fill="#fff"/>' +
        '<path d="M110 122 Q122 135 135 122" fill="none" stroke="#2C3E50" stroke-width="4" stroke-linecap="round"/>' +
        '<ellipse cx="75" cy="110" rx="11" ry="15" fill="#F5B7B1" opacity="0.7"/>' +
        '<ellipse cx="170" cy="110" rx="11" ry="15" fill="#F5B7B1" opacity="0.7"/>' +
        '<path d="M195 82 Q225 55 215 25" fill="none" stroke="#7FB3D5" stroke-width="18" stroke-linecap="round"/>' +
        '<path d="M190 88 Q230 68 220 18" fill="none" stroke="#7FB3D5" stroke-width="14" stroke-linecap="round"/>' +
        '<path d="M50 125 Q35 140 25 165" fill="none" stroke="#7FB3D5" stroke-width="16" stroke-linecap="round"/>' +
        '</g>' +
        '</svg>'
      ),
      sizes: "512x512",
      type: "image/svg+xml",
      purpose: "any maskable"
    },
    {
      src: "data:image/svg+xml;utf8," + encodeURIComponent(
        '<svg xmlns="http://www.w3.org/2000/svg" width="192" height="192" viewBox="0 0 512 512">' +
        '<rect width="512" height="512" rx="120" fill="#FFFDF5"/>' +
        '<path d="M0 355 Q100 325 210 350 Q320 375 430 345 Q470 335 512 350 L512 512 L0 512 Z" fill="#B8E3EB"/>' +
        '<path d="M0 390 Q90 360 200 385 Q310 410 420 380 Q470 370 512 385 L512 512 L0 512 Z" fill="#D6EFF0" opacity="0.85"/>' +
        '<circle cx="115" cy="145" r="34" fill="#F8C3C2"/>' +
        '<circle cx="240" cy="98" r="34" fill="#FFD98C"/>' +
        '<circle cx="375" cy="132" r="34" fill="#C5E8B8"/>' +
        '<circle cx="182" cy="218" r="34" fill="#B8DDF2"/>' +
        '<circle cx="320" cy="242" r="34" fill="#E2F0CB" stroke="#B8DDB8" stroke-width="3" fill-opacity="0.9"/>' +
        '<circle cx="105" cy="238" r="34" fill="#F8C3C2"/>' +
        '<path d="M115 145 Q150 182 182 218 M240 98 Q210 160 182 218 M375 132 Q350 190 320 242 M182 218 Q250 230 320 242 M105 238 Q145 228 182 218" fill="none" stroke="#9E9E9E" stroke-width="5" stroke-linecap="round"/>' +
        '<line x1="320" y1="242" x2="398" y2="184" stroke="#9E9E9E" stroke-width="5" stroke-linecap="round"/>' +
        '<g transform="translate(300 228) rotate(-25)">' +
        '<rect x="0" y="0" width="165" height="48" rx="14" fill="#F8C66A"/>' +
        '<rect x="128" y="-10" width="48" height="68" rx="14" fill="#F5A29C"/>' +
        '<rect x="140" y="-4" width="24" height="56" rx="6" fill="#E8E8E8"/>' +
        '<rect x="140" y="4" width="24" height="8" fill="#CFCFCF"/>' +
        '<rect x="140" y="20" width="24" height="8" fill="#CFCFCF"/>' +
        '<rect x="140" y="36" width="24" height="8" fill="#CFCFCF"/>' +
        '<path d="M0 42 L34 70 L0 48 Z" fill="#E8C38A"/>' +
        '<path d="M4 44 L30 66 L4 50 Z" fill="#5A4A3A"/>' +
        '</g>' +
        '<g transform="translate(42 288)">' +
        '<ellipse cx="130" cy="105" rx="95" ry="70" fill="#7FB3D5"/>' +
        '<path d="M60 75 Q110 45 160 75 Q190 100 170 130 Q130 160 80 145 Q40 125 60 75" fill="#A8CFE8"/>' +
        '<ellipse cx="105" cy="100" rx="85" ry="60" fill="#9ECAE1"/>' +
        '<circle cx="95" cy="95" r="9" fill="#2C3E50"/>' +
        '<circle cx="150" cy="95" r="9" fill="#2C3E50"/>' +
        '<circle cx="98" cy="91" r="3" fill="#fff"/>' +
        '<circle cx="153" cy="91" r="3" fill="#fff"/>' +
        '<path d="M110 122 Q122 135 135 122" fill="none" stroke="#2C3E50" stroke-width="4" stroke-linecap="round"/>' +
        '<ellipse cx="75" cy="110" rx="11" ry="15" fill="#F5B7B1" opacity="0.7"/>' +
        '<ellipse cx="170" cy="110" rx="11" ry="15" fill="#F5B7B1" opacity="0.7"/>' +
        '<path d="M195 82 Q225 55 215 25" fill="none" stroke="#7FB3D5" stroke-width="18" stroke-linecap="round"/>' +
        '<path d="M190 88 Q230 68 220 18" fill="none" stroke="#7FB3D5" stroke-width="14" stroke-linecap="round"/>' +
        '<path d="M50 125 Q35 140 25 165" fill="none" stroke="#7FB3D5" stroke-width="16" stroke-linecap="round"/>' +
        '</g>' +
        '</svg>'
      ),
      sizes: "192x192",
      type: "image/svg+xml",
      purpose: "any"
    }
  ]
};

const manifestBlob = new Blob([JSON.stringify(manifest)], {type: 'application/json'});
const manifestURL = URL.createObjectURL(manifestBlob);
const link = document.createElement('link');
link.rel = 'manifest';
link.href = manifestURL;
document.head.appendChild(link);

// 添加 apple-touch-icon
const appleIcon = document.createElement('link');
appleIcon.rel = 'apple-touch-icon';
appleIcon.href = manifest.icons[0].src;
document.head.appendChild(appleIcon);

// ==================== PWA：Service Worker（Blob URL 内联缓存壳） ====================
const swCode = `
const CACHE_NAME = 'mindmap-pwa-v1';
const ASSETS = ['./'];

self.addEventListener('install', function(e) {
  e.waitUntil(
    caches.open(CACHE_NAME).then(function(cache) {
      return cache.addAll(ASSETS).catch(function(){});
    })
  );
  self.skipWaiting();
});

self.addEventListener('activate', function(e) {
  e.waitUntil(
    caches.keys().then(function(names) {
      return Promise.all(names.map(function(n) {
        if (n !== CACHE_NAME) return caches.delete(n);
      }));
    })
  );
  self.clients.claim();
});

self.addEventListener('fetch', function(e) {
  e.respondWith(
    caches.match(e.request).then(function(response) {
      return response || fetch(e.request).catch(function() {
        return caches.match('./');
      });
    })
  );
});

self.addEventListener('beforeinstallprompt', function(e) {
  e.preventDefault();
  self.deferredPrompt = e;
});
`;

const swBlob = new Blob([swCode], {type: 'application/javascript'});
const swURL = URL.createObjectURL(swBlob);

if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register(swURL).catch(function(err) {
    console.log('SW 注册失败（本地文件打开时正常现象）:', err);
  });
}

// ==================== 数据层 ====================
const STORAGE_KEY = 'mindmap_app_data_v1';

let appData = {
  subjects: [],
  settings: { lastPage: 'home' }
};

function loadData() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      appData = JSON.parse(raw);
      if (!appData.subjects) appData.subjects = [];
      // 数据兼容：补全新字段
      appData.subjects.forEach(s => {
        if (s.mindmaps) {
          s.mindmaps.forEach(m => {
            if (m.pinned === undefined) m.pinned = false;
            if (m.starred === undefined) m.starred = false;
          });
        }
      });
    } else {
      initDefaultData();
    }
  } catch(e) {
    initDefaultData();
  }
}

function saveData() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(appData));
  } catch(e) {
    showToast('保存失败：存储空间不足');
  }
}

function initDefaultData() {
  const defaultSubjects = [
    {name: '彭吉象《艺术概论》', icon: '🎭', color: 'color-teal'},
    {name: '影视视听语言', icon: '🎬', color: 'color-blue'},
    {name: '电影概论', icon: '🍿', color: 'color-purple'},
    {name: '大题专练', icon: '✍️', color: 'color-orange'}
  ];
  appData.subjects = defaultSubjects.map(s => ({
    id: genId(),
    name: s.name,
    icon: s.icon,
    color: s.color,
    mindmaps: []
  }));
  saveData();
}

function genId() {
  return Date.now().toString(36) + Math.random().toString(36).substr(2, 9);
}

function findSubject(id) {
  return appData.subjects.find(s => s.id === id);
}

function findMindmap(sid, mid) {
  const s = findSubject(sid);
  return s ? s.mindmaps.find(m => m.id === mid) : null;
}

// ==================== 当前状态 ====================
let currentSubjectId = null;
let currentMindmapId = null;
let selectedNodeId = null;
let recallMode = false;
let outlineModeActive = false;
let currentEditingNodePath = null;

// ==================== 导航 ====================
function toggleDrawer() {
  document.getElementById('drawer').classList.toggle('open');
  document.getElementById('drawerOverlay').classList.toggle('open');
}

function closeDrawer() {
  document.getElementById('drawer').classList.remove('open');
  document.getElementById('drawerOverlay').classList.remove('open');
}

function navigateTo(page, param) {
  // 关闭编辑器
  document.getElementById('mindmapEditor').classList.add('hidden');
  document.getElementById('fab').style.display = 'flex';

  // 隐藏所有页面
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.drawer-item').forEach(d => d.classList.remove('active'));

  // 显示目标页
  const target = document.getElementById('page-' + page);
  if (target) {
    target.classList.add('active');
  }

  // 高亮抽屉
  const drawerItems = document.querySelectorAll('.drawer-item');
  drawerItems.forEach(d => {
    if (d.getAttribute('onclick') && d.getAttribute('onclick').includes("'" + page + "'")) {
      d.classList.add('active');
    }
  });

  // 页面逻辑
  if (page === 'home') {
    renderHome();
    document.getElementById('headerTitle').textContent = '专业课小能手';
  } else if (page === 'subject') {
    currentSubjectId = param;
    renderSubjectDetail();
  } else if (page === 'favorites') {
    renderFavorites();
    document.getElementById('headerTitle').textContent = '收藏夹';
  } else if (page === 'pomodoro') {
    document.getElementById('headerTitle').textContent = '番茄专注';
  } else if (page === 'ai') {
    document.getElementById('headerTitle').textContent = 'AI 助手';
  } else if (page === 'settings') {
    document.getElementById('headerTitle').textContent = '设置';
  } else if (page === 'about') {
    document.getElementById('headerTitle').textContent = '关于';
  }

  closeDrawer();
  document.getElementById('appContent').scrollTop = 0;
}

// ==================== 首页渲染 ====================
function renderHome() {
  renderDrawerSubjects();
  const list = document.getElementById('subjectList');
  list.innerHTML = '';

  if (appData.subjects.length === 0) {
    list.innerHTML = '<div class="empty-state"><div class="emoji">📚</div><div class="text">还没有科目，点击右下角 + 添加</div></div>';
    return;
  }

  appData.subjects.forEach(subject => {
    const stats = getSubjectStats(subject);
    const progressColor = stats.total === 0 ? 'var(--text-tertiary)' :
      stats.percent >= 80 ? 'var(--green)' :
      stats.percent >= 50 ? 'var(--yellow)' : 'var(--red)';

    const card = document.createElement('div');
    card.className = 'subject-card';
    card.innerHTML = `
      <div class="subject-card-header">
        <div class="subject-icon ${subject.color || 'color-teal'}">${subject.icon || '📖'}</div>
        <div class="subject-info">
          <div class="subject-name">${escapeHtml(subject.name)}</div>
          <div class="subject-meta">${stats.mindmapCount} 个导图 · ${stats.total} 个节点 · ${stats.mastered} 已掌握</div>
        </div>
        <div class="subject-actions">
          <button class="subject-action-btn" onclick="event.stopPropagation(); editSubject('${subject.id}')" style="min-width:44px;min-height:44px;display:flex;align-items:center;justify-content:center;">✏️</button>
        </div>
      </div>
      <div class="progress-bar">
        <div class="progress-fill" style="width:${stats.percent}%; background:${progressColor};"></div>
      </div>
      <div class="progress-text">
        <span>掌握进度</span>
        <span>${stats.percent}%（${stats.mastered}/${stats.total}）</span>
      </div>
    `;
    card.addEventListener('click', () => navigateTo('subject', subject.id));
    list.appendChild(card);
  });
}

function getSubjectStats(subject) {
  let total = 0, mastered = 0;
  subject.mindmaps.forEach(mm => {
    countNodes(mm.root, (node) => {
      total++;
      if (node.status === 'green') mastered++;
    });
  });
  const percent = total === 0 ? 0 : Math.round(mastered / total * 100);
  return { total, mastered, percent, mindmapCount: subject.mindmaps.length };
}

function countNodes(node, fn) {
  if (!node) return;
  fn(node);
  if (node.children) {
    node.children.forEach(c => countNodes(c, fn));
  }
}

function renderDrawerSubjects() {
  const container = document.getElementById('drawerSubjects');
  container.innerHTML = '';
  appData.subjects.forEach(s => {
    const btn = document.createElement('button');
    btn.className = 'drawer-item';
    btn.innerHTML = `<span class="icon">${s.icon || '📖'}</span><span class="label">${escapeHtml(s.name)}</span><span class="badge">${s.mindmaps.length}</span>`;
    btn.addEventListener('click', () => navigateTo('subject', s.id));
    container.appendChild(btn);
  });

  // 收藏 badge
  let favCount = 0;
  appData.subjects.forEach(s => s.mindmaps.forEach(m => { if (m.starred) favCount++; }));
  const favBadge = document.getElementById('favBadge');
  favBadge.textContent = favCount;
  favBadge.style.display = favCount > 0 ? 'inline-block' : 'none';
}

// ==================== 科目详情 ====================
function renderSubjectDetail() {
  const subject = findSubject(currentSubjectId);
  if (!subject) { navigateTo('home'); return; }
  document.getElementById('headerTitle').textContent = subject.name;
  const list = document.getElementById('mindmapList');
  list.innerHTML = '';

  if (subject.mindmaps.length === 0) {
    list.innerHTML = '<div class="empty-state"><div class="emoji">🧠</div><div class="text">还没有导图，点击右下角 +<br>新建空白导图或从文件导入</div><div style="font-size:13px; color:var(--text-tertiary); margin-top:8px;">💡 生成导图后可左滑操作：置顶/收藏/删除</div></div>';
    return;
  }

  // 置顶在前，收藏其次，最后按更新时间
  const sorted = [...subject.mindmaps].sort((a, b) => {
    if (!!a.pinned !== !!b.pinned) return a.pinned ? -1 : 1;
    if (!!a.starred !== !!b.starred) return a.starred ? -1 : 1;
    return (b.updatedAt || 0) - (a.updatedAt || 0);
  });

  sorted.forEach(mm => {
    const stats = getMindmapStats(mm);
    const item = document.createElement('div');
    item.className = 'mindmap-list-item';

    // 滑动操作按钮（背景层）
    const actions = document.createElement('div');
    actions.className = 'mm-item-actions';
    actions.innerHTML = `
      <button class="mm-action-btn mm-action-pin" onclick="togglePin('${mm.id}')">
        <span class="icon">${mm.pinned ? '📌' : '📍'}</span>
        <span>${mm.pinned ? '取消置顶' : '置顶'}</span>
      </button>
      <button class="mm-action-btn mm-action-star" onclick="toggleStar('${mm.id}')">
        <span class="icon">${mm.starred ? '⭐' : '☆'}</span>
        <span>${mm.starred ? '取消收藏' : '收藏'}</span>
      </button>
      <button class="mm-action-btn mm-action-del" onclick="deleteMindmap('${mm.id}')">
        <span class="icon">🗑️</span>
        <span>删除</span>
      </button>
    `;
    item.appendChild(actions);

    // 前景内容层
    const content = document.createElement('div');
    content.className = 'mm-item-content';
    if (mm.pinned) content.classList.add('pinned');
    content.innerHTML = `
      <span class="mm-icon">${mm.starred ? '⭐' : (mm.pinned ? '📌' : '🧠')}</span>
      <div class="mm-info">
        <div class="mm-title">${escapeHtml(mm.title)}${mm.pinned ? '<span class="pin-badge">📌 置顶</span>' : ''}${mm.starred ? '<span class="pin-badge" style="background:var(--orange);">⭐</span>' : ''}</div>
        <div class="mm-meta">${stats.total} 节点 · ${stats.mastered} 已掌握 · ${mm.updatedAt ? new Date(mm.updatedAt).toLocaleDateString() : ''}</div>
      </div>
    `;
    item.appendChild(content);

    // 绑定点击与滑动手势
    attachSwipeGesture(item, content, mm.id);
    list.appendChild(item);
  });
}

// 滑动手势处理
function attachSwipeGesture(itemEl, contentEl, mmId) {
  const ACTION_WIDTH = 72 * 3 + 2; // 3 个按钮宽度
  let startX = 0, startY = 0;
  let currentX = 0;
  let isOpen = false;
  let isDragging = false;
  let isHorizontal = null;

  function setTransform(x) {
    contentEl.style.transition = isDragging ? 'none' : 'transform 0.25s ease';
    contentEl.style.transform = `translateX(${x}px)`;
  }

  function open() {
    isOpen = true;
    currentX = -ACTION_WIDTH;
    setTransform(currentX);
  }

  function close() {
    isOpen = false;
    currentX = 0;
    setTransform(currentX);
  }

  // 关闭其他已打开项
  function closeOthers() {
    document.querySelectorAll('.mm-item-content').forEach(el => {
      if (el !== contentEl) {
        el.style.transition = 'transform 0.25s ease';
        el.style.transform = 'translateX(0)';
      }
    });
  }

  contentEl.addEventListener('touchstart', (e) => {
    if (e.target.closest('.mm-action-btn')) return;
    startX = e.touches[0].clientX;
    startY = e.touches[0].clientY;
    isDragging = true;
    isHorizontal = null;
    closeOthers();
  }, { passive: true });

  contentEl.addEventListener('touchmove', (e) => {
    if (!isDragging) return;
    const dx = e.touches[0].clientX - startX;
    const dy = e.touches[0].clientY - startY;

    // 判断滑动方向
    if (isHorizontal === null) {
      if (Math.abs(dx) > 8 || Math.abs(dy) > 8) {
        isHorizontal = Math.abs(dx) > Math.abs(dy);
      }
    }

    if (isHorizontal) {
      e.preventDefault();
      let newX = currentX + dx;
      // 边界限制
      if (newX > 0) newX = 0;
      if (newX < -ACTION_WIDTH) newX = -ACTION_WIDTH;
      contentEl.style.transition = 'none';
      contentEl.style.transform = `translateX(${newX}px)`;
    }
  }, { passive: false });

  contentEl.addEventListener('touchend', (e) => {
    if (!isDragging) return;
    isDragging = false;
    const dx = e.changedTouches[0].clientX - startX;

    if (isHorizontal === false) {
      // 纵向滑动，不处理
      contentEl.style.transition = 'transform 0.25s ease';
      contentEl.style.transform = 'translateX(0)';
      return;
    }

    // 判断是否触发点击
    if (Math.abs(dx) < 6 && !isOpen) {
      // 视为点击
      contentEl.style.transition = 'transform 0.25s ease';
      contentEl.style.transform = 'translateX(0)';
      openMindmap(mmId);
      return;
    }

    // 滑动距离阈值
    if (dx < -30) {
      open();
    } else if (dx > 30 && isOpen) {
      close();
    } else {
      // 回到原位
      contentEl.style.transition = 'transform 0.25s ease';
      contentEl.style.transform = `translateX(${isOpen ? -ACTION_WIDTH : 0}px)`;
    }
  });

  // 点击空白处关闭已打开项
  contentEl.addEventListener('click', (e) => {
    if (e.target.closest('.mm-action-btn')) return;
    if (isOpen) {
      close();
      return;
    }
    openMindmap(mmId);
  });
}

function togglePin(mmId) {
  const mm = findMindmap(currentSubjectId, mmId);
  if (mm) {
    mm.pinned = !mm.pinned;
    saveData();
    renderSubjectDetail();
    showToast(mm.pinned ? '📌 已置顶' : '已取消置顶');
  }
}

function deleteMindmap(mmId) {
  if (!confirm('确认删除此思维导图？所有节点数据将丢失。')) return;
  const subject = findSubject(currentSubjectId);
  if (subject) {
    subject.mindmaps = subject.mindmaps.filter(m => m.id !== mmId);
    saveData();
    renderSubjectDetail();
    renderDrawerSubjects();
    showToast('导图已删除');
  }
}

function getMindmapStats(mm) {
  let total = 0, mastered = 0;
  countNodes(mm.root, (node) => {
    total++;
    if (node.status === 'green') mastered++;
  });
  return { total, mastered };
}

function toggleStar(mmId) {
  const mm = findMindmap(currentSubjectId, mmId);
  if (mm) {
    mm.starred = !mm.starred;
    saveData();
    renderSubjectDetail();
    renderDrawerSubjects();
    showToast(mm.starred ? '已收藏' : '已取消收藏');
  }
}

// ==================== 收藏夹 ====================
function renderFavorites() {
  const list = document.getElementById('favoritesList');
  list.innerHTML = '';
  let favItems = [];

  appData.subjects.forEach(s => {
    s.mindmaps.forEach(m => {
      if (m.starred) {
        favItems.push({ subject: s, mindmap: m });
      }
    });
  });

  if (favItems.length === 0) {
    list.innerHTML = '<div class="empty-state"><div class="emoji">⭐</div><div class="text">还没有收藏的导图，在导图列表点击 ☆ 即可收藏</div></div>';
    return;
  }

  favItems.forEach(({subject, mindmap}) => {
    const stats = getMindmapStats(mindmap);
    const item = document.createElement('div');
    item.className = 'mindmap-list-item';

    // 滑动按钮层
    const actions = document.createElement('div');
    actions.className = 'mm-item-actions';
    actions.innerHTML = `
      <button class="mm-action-btn mm-action-star" onclick="toggleStarFromFav('${subject.id}','${mindmap.id}')">
        <span class="icon">⭐</span>
        <span>取消收藏</span>
      </button>
    `;
    item.appendChild(actions);

    const content = document.createElement('div');
    content.className = 'mm-item-content';
    if (mindmap.pinned) content.classList.add('pinned');
    content.innerHTML = `
      <span class="mm-icon">${mindmap.pinned ? '📌' : '⭐'}</span>
      <div class="mm-info">
        <div class="mm-title">${escapeHtml(mindmap.title)}${mindmap.pinned ? '<span class="pin-badge">📌 置顶</span>' : ''}</div>
        <div class="mm-meta">${escapeHtml(subject.name)} · ${stats.total} 节点</div>
      </div>
    `;
    item.appendChild(content);

    // 简化版滑动（只支持右滑露出取消收藏）
    attachFavSwipe(item, content, subject.id, mindmap.id);
    list.appendChild(item);
  });
}

function toggleStarFromFav(subjectId, mmId) {
  const mm = findMindmap(subjectId, mmId);
  if (mm) {
    mm.starred = false;
    saveData();
    renderFavorites();
    renderDrawerSubjects();
    showToast('已取消收藏');
  }
}

function attachFavSwipe(itemEl, contentEl, subjectId, mmId) {
  const ACTION_WIDTH = 72 + 1;
  let startX = 0, startY = 0;
  let currentX = 0;
  let isOpen = false;
  let isDragging = false;
  let isHorizontal = null;

  function setTransform(x) {
    contentEl.style.transition = isDragging ? 'none' : 'transform 0.25s ease';
    contentEl.style.transform = `translateX(${x}px)`;
  }
  function open() { isOpen = true; currentX = -ACTION_WIDTH; setTransform(currentX); }
  function close() { isOpen = false; currentX = 0; setTransform(currentX); }
  function closeOthers() {
    document.querySelectorAll('#favoritesList .mm-item-content').forEach(el => {
      if (el !== contentEl) {
        el.style.transition = 'transform 0.25s ease';
        el.style.transform = 'translateX(0)';
      }
    });
  }

  contentEl.addEventListener('touchstart', (e) => {
    if (e.target.closest('.mm-action-btn')) return;
    startX = e.touches[0].clientX;
    startY = e.touches[0].clientY;
    isDragging = true;
    isHorizontal = null;
    closeOthers();
  }, { passive: true });

  contentEl.addEventListener('touchmove', (e) => {
    if (!isDragging) return;
    const dx = e.touches[0].clientX - startX;
    const dy = e.touches[0].clientY - startY;
    if (isHorizontal === null) {
      if (Math.abs(dx) > 8 || Math.abs(dy) > 8) {
        isHorizontal = Math.abs(dx) > Math.abs(dy);
      }
    }
    if (isHorizontal) {
      e.preventDefault();
      let newX = currentX + dx;
      if (newX > 0) newX = 0;
      if (newX < -ACTION_WIDTH) newX = -ACTION_WIDTH;
      contentEl.style.transition = 'none';
      contentEl.style.transform = `translateX(${newX}px)`;
    }
  }, { passive: false });

  contentEl.addEventListener('touchend', (e) => {
    if (!isDragging) return;
    isDragging = false;
    const dx = e.changedTouches[0].clientX - startX;
    if (isHorizontal === false) {
      contentEl.style.transition = 'transform 0.25s ease';
      contentEl.style.transform = 'translateX(0)';
      return;
    }
    if (Math.abs(dx) < 6 && !isOpen) {
      contentEl.style.transition = 'transform 0.25s ease';
      contentEl.style.transform = 'translateX(0)';
      currentSubjectId = subjectId;
      openMindmap(mmId);
      return;
    }
    if (dx < -30) {
      open();
    } else if (dx > 30 && isOpen) {
      close();
    } else {
      contentEl.style.transition = 'transform 0.25s ease';
      contentEl.style.transform = `translateX(${isOpen ? -ACTION_WIDTH : 0}px)`;
    }
  });

  contentEl.addEventListener('click', (e) => {
    if (e.target.closest('.mm-action-btn')) return;
    if (isOpen) { close(); return; }
    currentSubjectId = subjectId;
    openMindmap(mmId);
  });
}

// ==================== 思维导图核心 ====================
function createNode(text = '新节点') {
  return {
    id: genId(),
    text: text,
    children: [],
    collapsed: false,
    status: 'none', // none, red, yellow, green
    link: '',
    note: ''
  };
}

function openMindmap(mmId) {
  currentMindmapId = mmId;
  selectedNodeId = null;
  recallMode = false;
  outlineModeActive = false;
  document.getElementById('mindmapEditor').classList.remove('hidden');
  document.getElementById('fab').style.display = 'none';
  document.getElementById('outlineMode').classList.add('hidden');
  document.getElementById('mmCanvas').classList.remove('hidden');
  document.getElementById('outlineToggleBtn').classList.remove('active');
  document.getElementById('recallBtn').classList.remove('active');

  const mm = findMindmap(currentSubjectId, mmId);
  if (mm) {
    document.getElementById('headerTitle').textContent = mm.title;
    renderMindmap();
  }
}

function mmBackToList() {
  document.getElementById('mindmapEditor').classList.add('hidden');
  document.getElementById('fab').style.display = 'flex';
  // 返回科目详情
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (mm) mm.updatedAt = Date.now();
  saveData();
  renderSubjectDetail();
}

// 查找节点及其路径
function findNode(root, nodeId) {
  if (root.id === nodeId) return root;
  if (root.children) {
    for (let child of root.children) {
      const found = findNode(child, nodeId);
      if (found) return found;
    }
  }
  return null;
}

function findParent(root, nodeId, parent = null) {
  if (root.id === nodeId) return parent;
  if (root.children) {
    for (let child of root.children) {
      const found = findParent(child, nodeId, root);
      if (found !== null) return found;
    }
  }
  return null;
}

// 渲染思维导图
function renderMindmap() {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;
  const tree = document.getElementById('mmTree');
  tree.innerHTML = '';
  tree.appendChild(renderNode(mm.root, true));
}

function renderNode(node, isRoot = false) {
  const wrapper = document.createElement('div');
  wrapper.className = 'node' + (isRoot ? ' node-root' : '');

  const content = document.createElement('div');
  content.className = 'node-content';
  if (selectedNodeId === node.id) content.classList.add('selected');
  if (node.status === 'red') content.classList.add('status-red');
  if (node.status === 'yellow') content.classList.add('status-yellow');
  if (node.status === 'green') content.classList.add('status-green');

  // 折叠/展开按钮
  if (node.children && node.children.length > 0) {
    const toggle = document.createElement('span');
    toggle.className = 'node-toggle';
    toggle.textContent = node.collapsed ? '+' : '−';
    toggle.addEventListener('click', (e) => {
      e.stopPropagation();
      node.collapsed = !node.collapsed;
      saveData();
      renderMindmap();
    });
    content.appendChild(toggle);
  }

  // 节点文字
  const textSpan = document.createElement('span');
  textSpan.className = 'node-text';
  textSpan.textContent = node.text;
  content.appendChild(textSpan);

  // 状态图标
  if (node.status === 'red') {
    const badge = document.createElement('span');
    badge.className = 'node-badge status';
    badge.textContent = '🔴';
    content.appendChild(badge);
  } else if (node.status === 'yellow') {
    const badge = document.createElement('span');
    badge.className = 'node-badge status';
    badge.textContent = '🟡';
    content.appendChild(badge);
  } else if (node.status === 'green') {
    const badge = document.createElement('span');
    badge.className = 'node-badge status';
    badge.textContent = '🟢';
    content.appendChild(badge);
  }

  // 链接标记
  if (node.link) {
    const badge = document.createElement('span');
    badge.className = 'node-badge link';
    badge.textContent = '🔗';
    content.appendChild(badge);
  }

  // 备注标记
  if (node.note) {
    const badge = document.createElement('span');
    badge.className = 'node-badge note';
    badge.textContent = '📝';
    content.appendChild(badge);
  }

  content.addEventListener('click', (e) => {
    e.stopPropagation();
    selectNode(node.id);
  });

  content.addEventListener('dblclick', (e) => {
    e.stopPropagation();
    editNodeText(node.id);
  });

  wrapper.appendChild(content);

  // 子节点
  if (node.children && node.children.length > 0 && !node.collapsed) {
    const childContainer = document.createElement('div');
    childContainer.className = 'node-children';
    if (recallMode && !isRoot) {
      childContainer.classList.add('collapsed');
    }
    node.children.forEach(child => {
      childContainer.appendChild(renderNode(child));
    });
    wrapper.appendChild(childContainer);
  }

  return wrapper;
}

function selectNode(nodeId) {
  selectedNodeId = nodeId;
  renderMindmap();
  // 弹出操作面板
  showNodeActions(nodeId);
}

function showNodeActions(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;
  const node = findNode(mm.root, nodeId);
  if (!node) return;

  const statusText = node.status === 'red' ? '🔴 未掌握' :
    node.status === 'yellow' ? '🟡 待复习' :
    node.status === 'green' ? '🟢 已掌握' : '⚪ 未标记';

  openSheet('节点操作', `
    <div style="margin-bottom:12px; padding:14px; background:var(--bg); border-radius:12px;">
      <div style="font-size:17px; font-weight:600; word-break:break-word;">${escapeHtml(node.text)}</div>
      <div style="font-size:13px; color:var(--text-secondary); margin-top:4px;">${statusText}${node.link ? ' · 🔗 有链接' : ''}${node.note ? ' · 📝 有备注' : ''}</div>
    </div>
    <div class="settings-group" style="margin:0;">
      <button class="action-item" onclick="editNodeText('${nodeId}')">
        <span class="icon">✏️</span><span>编辑文字</span>
      </button>
      <button class="action-item" onclick="addChildNode('${nodeId}')">
        <span class="icon">➕</span><span>添加子节点</span>
      </button>
      <button class="action-item" onclick="addSiblingNode('${nodeId}')">
        <span class="icon">➡️</span><span>添加同级节点</span>
      </button>
      <button class="action-item" onclick="cycleNodeStatus('${nodeId}')">
        <span class="icon">🔄</span><span>切换掌握程度（当前：${statusText}）</span>
      </button>
      <button class="action-item" onclick="editNodeLink('${nodeId}')">
        <span class="icon">🔗</span><span>${node.link ? '编辑链接' : '添加超链接'}</span>
      </button>
      <button class="action-item" onclick="editNodeNote('${nodeId}')">
        <span class="icon">📝</span><span>${node.note ? '编辑备注' : '添加备注'}</span>
      </button>
      ${node.link ? `<button class="action-item" onclick="openNodeLink('${nodeId}')"><span class="icon">🌐</span><span>打开链接</span></button>` : ''}
      ${nodeId !== mm.root.id ? `<button class="action-item" onclick="deleteNode('${nodeId}')" style="color:var(--red);"><span class="icon">🗑️</span><span>删除此节点</span></button>` : ''}
    </div>
  `, '');
}

function editNodeText(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (!node) return;

  openSheet('编辑节点文字', `
    <div class="form-group">
      <label class="form-label">节点文字</label>
      <textarea class="form-textarea" id="nodeTextInput" placeholder="输入节点文字...">${escapeHtml(node.text)}</textarea>
    </div>
  `, `
    <button class="btn btn-primary" onclick="saveNodeText('${nodeId}')">保存</button>
  `);

  setTimeout(() => {
    const input = document.getElementById('nodeTextInput');
    if (input) { input.focus(); input.select(); }
  }, 300);
}

function saveNodeText(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  const text = document.getElementById('nodeTextInput').value.trim();
  if (text && node) {
    node.text = text;
    saveData();
    renderMindmap();
    closeSheet();
  }
}

function addChildNode(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (!node) return;
  openSheet('添加子节点', `
    <div class="form-group">
      <label class="form-label">子节点文字</label>
      <textarea class="form-textarea" id="childNodeInput" placeholder="输入子节点文字..." autofocus></textarea>
    </div>
  `, `
    <button class="btn btn-primary" onclick="confirmAddChild('${nodeId}')">添加</button>
  `);
  setTimeout(() => document.getElementById('childNodeInput')?.focus(), 300);
}

function confirmAddChild(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  const text = document.getElementById('childNodeInput').value.trim();
  if (text && node) {
    node.collapsed = false;
    node.children = node.children || [];
    node.children.push(createNode(text));
    saveData();
    renderMindmap();
    closeSheet();
    showToast('已添加子节点');
  }
}

function addSiblingNode(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (nodeId === mm.root.id) {
    showToast('根节点无法添加同级');
    return;
  }
  const parent = findParent(mm.root, nodeId);
  if (!parent) return;
  openSheet('添加同级节点', `
    <div class="form-group">
      <label class="form-label">同级节点文字</label>
      <textarea class="form-textarea" id="siblingNodeInput" placeholder="输入同级节点文字..." autofocus></textarea>
    </div>
  `, `
    <button class="btn btn-primary" onclick="confirmAddSibling('${nodeId}')">添加</button>
  `);
  setTimeout(() => document.getElementById('siblingNodeInput')?.focus(), 300);
}

function confirmAddSibling(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const parent = findParent(mm.root, nodeId);
  const text = document.getElementById('siblingNodeInput').value.trim();
  if (text && parent) {
    const idx = parent.children.findIndex(c => c.id === nodeId);
    parent.children.splice(idx + 1, 0, createNode(text));
    saveData();
    renderMindmap();
    closeSheet();
    showToast('已添加同级节点');
  }
}

function deleteNode(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (nodeId === mm.root.id) {
    showToast('根节点不可删除');
    return;
  }
  if (!confirm('确认删除此节点及其所有子节点？')) return;
  const parent = findParent(mm.root, nodeId);
  if (parent) {
    parent.children = parent.children.filter(c => c.id !== nodeId);
    saveData();
    renderMindmap();
    closeSheet();
    showToast('已删除');
  }
}

function cycleNodeStatus(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (!node) return;
  const cycle = ['none', 'red', 'yellow', 'green'];
  const idx = cycle.indexOf(node.status);
  node.status = cycle[(idx + 1) % cycle.length];
  saveData();
  renderMindmap();
  closeSheet();
  const labels = { none: '未标记', red: '🔴 未掌握', yellow: '🟡 待复习', green: '🟢 已掌握' };
  showToast('状态：' + labels[node.status]);
}

function editNodeLink(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (!node) return;
  openSheet('编辑超链接', `
    <div class="form-group">
      <label class="form-label">链接地址（URL）</label>
      <input type="url" class="form-input" id="nodeLinkInput" placeholder="https://..." value="${escapeHtml(node.link || '')}">
    </div>
  `, `
    <div class="btn-row">
      ${node.link ? '<button class="btn btn-danger" onclick="removeNodeLink(\'' + nodeId + '\')">删除链接</button>' : ''}
      <button class="btn btn-primary" onclick="saveNodeLink('${nodeId}')">保存</button>
    </div>
  `);
  setTimeout(() => document.getElementById('nodeLinkInput')?.focus(), 300);
}

function saveNodeLink(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  const link = document.getElementById('nodeLinkInput').value.trim();
  if (node) {
    node.link = link;
    saveData();
    renderMindmap();
    closeSheet();
    showToast('链接已保存');
  }
}

function removeNodeLink(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (node) {
    node.link = '';
    saveData();
    renderMindmap();
    closeSheet();
    showToast('链接已删除');
  }
}

function openNodeLink(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (node && node.link) {
    window.open(node.link, '_blank');
    closeSheet();
  }
}

function editNodeNote(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (!node) return;
  openSheet('编辑备注', `
    <div class="form-group">
      <label class="form-label">详细备注/解释</label>
      <textarea class="form-textarea" id="nodeNoteInput" placeholder="输入详细解释..." style="min-height:160px;">${escapeHtml(node.note || '')}</textarea>
    </div>
  `, `
    <div class="btn-row">
      ${node.note ? '<button class="btn btn-danger" onclick="removeNodeNote(\'' + nodeId + '\')">清空备注</button>' : ''}
      <button class="btn btn-primary" onclick="saveNodeNote('${nodeId}')">保存</button>
    </div>
  `);
  setTimeout(() => document.getElementById('nodeNoteInput')?.focus(), 300);
}

function saveNodeNote(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  const note = document.getElementById('nodeNoteInput').value;
  if (node) {
    node.note = note;
    saveData();
    renderMindmap();
    closeSheet();
    showToast('备注已保存');
  }
}

function removeNodeNote(nodeId) {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  const node = findNode(mm.root, nodeId);
  if (node) {
    node.note = '';
    saveData();
    renderMindmap();
    closeSheet();
    showToast('备注已清空');
  }
}

// 展开/折叠
function mmExpandAll() {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;
  countNodes(mm.root, n => n.collapsed = false);
  saveData();
  renderMindmap();
}

function mmCollapseAll() {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;
  countNodes(mm.root, n => {
    if (n.children && n.children.length > 0) n.collapsed = true;
  });
  mm.root.collapsed = false; // 根不折叠
  saveData();
  renderMindmap();
}

// 回忆模式
function mmToggleRecall() {
  recallMode = !recallMode;
  document.getElementById('recallBtn').classList.toggle('active', recallMode);
  renderMindmap();
  showToast(recallMode ? '回忆模式：已隐藏子节点，用于自测' : '退出回忆模式');
}

// 随机抽查
function mmRandomQuiz() {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;
  const allNodes = [];
  countNodes(mm.root, n => {
    if (n.id !== mm.root.id) allNodes.push(n);
  });
  if (allNodes.length === 0) {
    showToast('没有可抽查的节点');
    return;
  }
  const random = allNodes[Math.floor(Math.random() * allNodes.length)];
  openSheet('🎲 随机抽查', `
    <div class="quiz-card">
      <div class="quiz-label">抽到的节点</div>
      <div class="quiz-content">${escapeHtml(random.text)}</div>
      ${random.note ? `
        <button class="btn btn-secondary" id="quizShowNoteBtn" onclick="document.getElementById('quizNoteDiv').classList.add('show'); this.style.display='none';">查看备注/答案</button>
        <div class="quiz-note" id="quizNoteDiv">${escapeHtml(random.note)}</div>
      ` : '<p style="color:var(--text-secondary);">此节点没有备注</p>'}
      ${random.link ? `<button class="btn btn-outline" style="margin-top:10px;" onclick="window.open('${escapeHtml(random.link)}', '_blank')">🔗 打开相关链接</button>` : ''}
    </div>
  `, `
    <button class="btn btn-primary" onclick="closeSheet(); mmRandomQuiz();">再抽一个</button>
  `);
}

// ==================== 脑书模式 ====================
function mmToggleOutline() {
  outlineModeActive = !outlineModeActive;
  document.getElementById('outlineToggleBtn').classList.toggle('active', outlineModeActive);

  if (outlineModeActive) {
    // 生成大纲文本
    const mm = findMindmap(currentSubjectId, currentMindmapId);
    if (!mm) return;
    const text = nodeToOutline(mm.root, 0);
    document.getElementById('outlineTextarea').value = text;
    document.getElementById('outlineMode').classList.remove('hidden');
    document.getElementById('mmCanvas').classList.add('hidden');
  } else {
    document.getElementById('outlineMode').classList.add('hidden');
    document.getElementById('mmCanvas').classList.remove('hidden');
    renderMindmap();
  }
}

function nodeToOutline(node, level) {
  let prefix = '';
  if (level > 0) prefix = '  '.repeat(level);
  let text = prefix + node.text;
  if (node.status === 'red') text += ' [未掌握]';
  else if (node.status === 'yellow') text += ' [待复习]';
  else if (node.status === 'green') text += ' [已掌握]';
  if (node.link) text += ` {${node.link}}`;
  if (node.note) text += ` <${node.note}>`;
  let lines = [text];
  if (node.children) {
    node.children.forEach(c => {
      lines.push(nodeToOutline(c, level + 1));
    });
  }
  return lines.join('\n');
}

function applyOutline() {
  const text = document.getElementById('outlineTextarea').value;
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;

  let root = null;

  // 智能识别格式
  if (text.trim().startsWith('{') && text.includes('"root"')) {
    try {
      const data = JSON.parse(text);
      if (data.root) root = normalizeNode(data.root);
    } catch(e) {}
  }
  if (!root && (text.includes('<opml') || text.includes('<outline'))) {
    try { root = parseOPML(text); } catch(e) {}
  }
  if (!root && (text.includes('<map') || text.includes('<node '))) {
    try { root = parseFreeMindMM(text); } catch(e) {}
  }

  // 默认按缩进文本解析
  if (!root) {
    const lines = text.split('\n');
    root = parseOutline(lines);
  }

  if (root) {
    root.id = mm.root.id;
    mm.root = root;
    saveData();
    outlineModeActive = false;
    document.getElementById('outlineToggleBtn').classList.remove('active');
    document.getElementById('outlineMode').classList.add('hidden');
    document.getElementById('mmCanvas').classList.remove('hidden');
    renderMindmap();
    showToast('已同步到导图');
  } else {
    showToast('解析失败，请检查格式');
  }
}

function parseOutline(lines) {
  if (lines.length === 0) return null;

  function getIndent(line) {
    let count = 0;
    for (let ch of line) {
      if (ch === ' ') count++;
      else if (ch === '\t') count += 4;
      else break;
    }
    return count;
  }

  function parseLine(line) {
    let text = line.replace(/^\s+/, '');
    let status = 'none', link = '', note = '';

    const statusMatch = text.match(/\s*\[(未掌握|待复习|已掌握)\]\s*$/);
    if (statusMatch) {
      const label = statusMatch[1];
      status = label === '未掌握' ? 'red' : label === '待复习' ? 'yellow' : 'green';
      text = text.replace(statusMatch[0], '');
    }

    const linkMatch = text.match(/\s*\{([^}]+)\}\s*$/);
    if (linkMatch) {
      link = linkMatch[1];
      text = text.replace(linkMatch[0], '');
    }

    const noteMatch = text.match(/\s*<([^>]+)>\s*$/);
    if (noteMatch) {
      note = noteMatch[1];
      text = text.replace(noteMatch[0], '');
    }

    return { text: text.trim(), status, link, note };
  }

  const rootData = parseLine(lines[0]);
  const root = createNode(rootData.text);
  root.status = rootData.status;
  root.link = rootData.link;
  root.note = rootData.note;

  const stack = [{ node: root, indent: getIndent(lines[0]) }];

  for (let i = 1; i < lines.length; i++) {
    if (lines[i].trim() === '') continue;
    const indent = getIndent(lines[i]);
    const data = parseLine(lines[i]);
    const newNode = createNode(data.text);
    newNode.status = data.status;
    newNode.link = data.link;
    newNode.note = data.note;

    // 找到父节点
    while (stack.length > 1 && stack[stack.length - 1].indent >= indent) {
      stack.pop();
    }

    const parent = stack[stack.length - 1];
    parent.node.children = parent.node.children || [];
    parent.node.children.push(newNode);
    stack.push({ node: newNode, indent: indent });
  }

  return root;
}

// ==================== 导入大纲生成导图 ====================
function mmImportToCurrent() {
  openSheet('导入大纲生成', `
    <div class="import-area" onclick="document.getElementById('importOutlineFile').click()">
      <div class="emoji">📄</div>
      <div style="font-size:16px; font-weight:600; margin-bottom:4px;">点击上传 TXT/MD/OPML/MM/JSON</div>
      <div style="font-size:13px; color:var(--text-secondary);">或直接在下方粘贴文本</div>
    </div>
    <div class="form-group">
      <label class="form-label">大纲文本（空格/Tab/# 缩进表示层级）</label>
      <textarea class="form-textarea" id="importOutlineText" placeholder="中心主题&#10;  第一章&#10;    第一节&#10;      知识点1&#10;    第二节" style="min-height:200px;"></textarea>
    </div>
    <div style="background:var(--primary-ultra-light); border-radius:10px; padding:12px; font-size:13px; color:var(--text-secondary); margin-bottom:12px;">
      💡 支持格式：<br>
      • TXT/MD：空格/Tab 缩进 或 Markdown # 标题<br>
      • OPML：Workflowy 等大纲工具导出<br>
      • MM：FreeMind XML 格式<br>
      • JSON：本应用导出的导图数据<br>
      📌 图片/PDF/PPT 请先提取文字，再粘贴到上方文本框。
    </div>
  `, `
    <div class="btn-row">
      <button class="btn btn-secondary" onclick="document.getElementById('importOutlineFile').click()">选择文件</button>
      <button class="btn btn-primary" onclick="confirmImportOutline()">导入并生成</button>
    </div>
  `);
}

function handleOutlineFile(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    const content = e.target.result;
    const ext = file.name.split('.').pop().toLowerCase();
    let parsedText = content;

    // 如果是结构化文件，先解析为大纲文本
    try {
      if (ext === 'opml' || ext === 'xml') {
        const root = parseOPML(content);
        parsedText = nodeToOutline(root, 0);
      } else if (ext === 'mm') {
        const root = parseFreeMindMM(content);
        parsedText = nodeToOutline(root, 0);
      } else if (ext === 'json') {
        const data = JSON.parse(content);
        if (data.root) {
          const root = normalizeNode(data.root);
          parsedText = nodeToOutline(root, 0);
        }
      }
    } catch(err) {
      showToast('结构化解析失败，按文本导入：' + err.message);
    }
    document.getElementById('importOutlineText').value = parsedText;
  };
  reader.readAsText(file);
  event.target.value = '';
}

function confirmImportOutline() {
  const text = document.getElementById('importOutlineText').value.trim();
  if (!text) {
    showToast('请输入或上传大纲文本');
    return;
  }

  let root = null;
  // 尝试 JSON
  if (text.startsWith('{') || text.startsWith('[')) {
    try {
      const data = JSON.parse(text);
      if (data.root) {
        root = normalizeNode(data.root);
      } else if (data.subjects) {
        showToast('检测到全量备份，请到设置页导入');
        return;
      }
    } catch(e) {
      // 不是 JSON，按文本处理
    }
  }

  // 尝试 XML/OPML
  if (!root && (text.includes('<opml') || text.includes('<outline'))) {
    try {
      root = parseOPML(text);
    } catch(e) { /* 忽略 */ }
  }
  if (!root && (text.includes('<map') || text.includes('<node '))) {
    try {
      root = parseFreeMindMM(text);
    } catch(e) { /* 忽略 */ }
  }

  // 按文本大纲解析
  if (!root) {
    const lines = text.split('\n');
    root = parseAutoOutline(lines.join('\n'));
  }

  if (!root) {
    showToast('解析失败，请检查格式');
    return;
  }
  const subject = findSubject(currentSubjectId);
  const newMm = {
    id: genId(),
    title: root.text,
    root: root,
    starred: false,
    createdAt: Date.now(),
    updatedAt: Date.now()
  };
  subject.mindmaps.push(newMm);
  saveData();
  closeSheet();
  showToast('导入成功，已生成新导图');
  renderSubjectDetail();
}

// ==================== 导出 ====================
function mmExportPNG() {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;

  // 递归布局
  const layout = layoutTree(mm.root);
  const canvas = document.createElement('canvas');
  canvas.width = layout.maxX + 100;
  canvas.height = layout.maxY + 100;
  const ctx = canvas.getContext('2d');

  // 背景
  ctx.fillStyle = '#F2F2F7';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // 绘制连线
  drawConnections(ctx, layout.root, 50, 50);

  // 绘制节点
  drawNodes(ctx, layout.root, 50, 50);

  // 下载
  canvas.toBlob(function(blob) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = mm.title + '.png';
    a.click();
    URL.revokeObjectURL(url);
    showToast('PNG 已导出');
  });
}

function layoutTree(root) {
  let yCursor = 0;
  let maxX = 0;
  const nodeWidth = 140;
  const nodeHeight = 36;
  const xGap = 60;
  const yGap = 10;

  function layout(node, depth) {
    node._x = depth * (nodeWidth + xGap);
    node._height = nodeHeight;
    node._children = [];

    if (node.children && node.children.length > 0 && !node.collapsed) {
      let childY = yCursor;
      node.children.forEach(child => {
        layout(child, depth + 1);
        node._children.push(child);
      });
      // 节点 y = 子节点范围中心
      const firstY = node._children[0]._y;
      const lastY = node._children[node._children.length - 1]._y;
      node._y = (firstY + lastY) / 2;
    } else {
      node._y = yCursor;
      yCursor += nodeHeight + yGap;
    }

    if (node._x + nodeWidth > maxX) maxX = node._x + nodeWidth;
  }

  layout(root, 0);
  return { root: root, maxX: maxX, maxY: yCursor + 50 };
}

function drawConnections(ctx, node, offsetX, offsetY) {
  if (node._children) {
    node._children.forEach(child => {
      const x1 = offsetX + node._x + 140;
      const y1 = offsetY + node._y + 18;
      const x2 = offsetX + child._x;
      const y2 = offsetY + child._y + 18;
      ctx.strokeStyle = '#C7C7CC';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(x1, y1);
      ctx.bezierCurveTo(x1 + 30, y1, x2 - 30, y2, x2, y2);
      ctx.stroke();
      drawConnections(ctx, child, offsetX, offsetY);
    });
  }
}

function drawNodes(ctx, node, offsetX, offsetY) {
  const x = offsetX + node._x;
  const y = offsetY + node._y;
  const w = 140, h = 36;

  // 节点背景
  let borderColor = '#88A0A8';
  if (node.status === 'red') borderColor = '#FF3B30';
  else if (node.status === 'yellow') borderColor = '#FFCC00';
  else if (node.status === 'green') borderColor = '#34C759';

  ctx.fillStyle = '#FFFFFF';
  ctx.strokeStyle = borderColor;
  ctx.lineWidth = 2;
  roundRect(ctx, x, y, w, h, 10, true, true);

  // 文字
  ctx.fillStyle = '#1C1C1E';
  ctx.font = '14px -apple-system, sans-serif';
  ctx.textBaseline = 'middle';
  let text = node.text;
  if (text.length > 10) text = text.substring(0, 10) + '…';
  ctx.fillText(text, x + 10, y + h / 2);

  // 状态圆点
  if (node.status !== 'none') {
    ctx.beginPath();
    ctx.arc(x + w - 12, y + h / 2, 5, 0, Math.PI * 2);
    ctx.fillStyle = borderColor;
    ctx.fill();
  }

  if (node._children) {
    node._children.forEach(child => drawNodes(ctx, child, offsetX, offsetY));
  }
}

function roundRect(ctx, x, y, w, h, r, fill, stroke) {
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.arcTo(x + w, y, x + w, y + h, r);
  ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r);
  ctx.arcTo(x, y, x + w, y, r);
  ctx.closePath();
  if (fill) ctx.fill();
  if (stroke) ctx.stroke();
}

function mmExportTXT() {
  const mm = findMindmap(currentSubjectId, currentMindmapId);
  if (!mm) return;
  const text = nodeToOutline(mm.root, 0);
  const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = mm.title + '.txt';
  a.click();
  URL.revokeObjectURL(url);
  showToast('大纲已导出');
}

// ==================== 新建导图（FAB） ====================
function fabAction() {
  const activePage = document.querySelector('.page.active');
  if (!activePage) return;

  if (activePage.id === 'page-home') {
    // 新建科目
    openSheet('新建科目', `
      <div class="form-group">
        <label class="form-label">科目名称</label>
        <input type="text" class="form-input" id="newSubjectName" placeholder="如：影视批评史">
      </div>
      <div class="form-group">
        <label class="form-label">图标</label>
        <div style="display:flex; flex-wrap:wrap; gap:8px;" id="iconPicker">
          ${['📖','🎭','🎬','🍿','✍️','🎵','🎨','📐','🧪','💻','🌍','📜','🏛️','🔬','📊','🎯'].map(emoji =>
            `<button class="subject-action-btn" style="font-size:22px; width:44px; height:44px;" onclick="selectIcon('${emoji}')">${emoji}</button>`
          ).join('')}
        </div>
      </div>
      <div class="form-group">
        <label class="form-label">颜色</label>
        <div style="display:flex; flex-wrap:wrap; gap:8px;" id="colorPicker">
          ${['color-teal','color-blue','color-purple','color-orange','color-red','color-green','color-pink','color-indigo'].map(c =>
            `<button class="subject-action-btn ${c}" style="width:44px; height:44px; border-radius:10px;" onclick="selectColor('${c}')"></button>`
          ).join('')}
        </div>
      </div>
    `, `
      <button class="btn btn-primary" onclick="createSubject()">创建科目</button>
    `);
    setTimeout(() => {
      document.getElementById('newSubjectName')?.focus();
      // 默认选中
      selectIcon('📖');
      selectColor('color-teal');
    }, 300);
  } else if (activePage.id === 'page-subject') {
    // 科目页：选择新建或导入
    openSheet('新建 / 导入思维导图', `
      <div class="settings-group" style="margin:0 0 16px;">
        <button class="action-item" onclick="fabNewMindmap()">
          <span class="icon">🆕</span>
          <span>新建空白导图</span>
          <span class="arrow">›</span>
        </button>
        <button class="action-item" onclick="showImportSheet()">
          <span class="icon">📥</span>
          <span>从文件导入（TXT/MD/OPML/MM/JSON）</span>
          <span class="arrow">›</span>
        </button>
        <button class="action-item" onclick="showImportFromText()">
          <span class="icon">📋</span>
          <span>从粘贴文本导入大纲</span>
          <span class="arrow">›</span>
        </button>
        <button class="action-item" onclick="showImportFromTemplate()">
          <span class="icon">📋</span>
          <span>从模板创建</span>
          <span class="arrow">›</span>
        </button>
      </div>
      <div style="padding:14px; background:var(--primary-ultra-light); border-radius:12px; font-size:13px; color:var(--text-secondary); line-height:1.6;">
        💡 支持导入的格式：<br>
        • TXT/MD：缩进文本（空格/Tab/#）<br>
        • OPML：大纲标记语言（Workflowy 等）<br>
        • MM：FreeMind/XML 格式<br>
        • JSON：本应用导出的导图数据
      </div>
    `, '');
  } else {
    showToast('请在首页新建科目，或在科目页新建/导入导图');
  }
}

let selectedIcon = '📖';
let selectedColor = 'color-teal';

function selectIcon(emoji) {
  selectedIcon = emoji;
  document.querySelectorAll('#iconPicker button').forEach(b => b.style.background = '');
  event.target.style.background = 'var(--primary-ultra-light)';
}

function selectColor(color) {
  selectedColor = color;
  document.querySelectorAll('#colorPicker button').forEach(b => b.style.outline = 'none');
  event.target.style.outline = '3px solid var(--primary)';
}

// ==================== 新建/导入思维导图辅助 ====================

function fabNewMindmap() {
  openSheet('新建思维导图', `
    <div class="form-group">
      <label class="form-label">导图标题</label>
      <input type="text" class="form-input" id="newMindmapTitle" placeholder="如：第一章 艺术的本质">
    </div>
    <div class="form-group">
      <label class="form-label">中心主题</label>
      <input type="text" class="form-input" id="newMindmapRoot" placeholder="如：艺术的本质">
    </div>
  `, `
    <button class="btn btn-primary" onclick="createMindmap()">创建导图</button>
  `);
  setTimeout(() => document.getElementById('newMindmapTitle')?.focus(), 300);
}

function showImportSheet() {
  // 在科目页触发文件导入
  document.getElementById('importMmFile').click();
}

function showImportFromText() {
  // 从粘贴文本导入（用于当前科目）
  openSheet('从文本导入大纲', `
    <div class="import-area" onclick="document.getElementById('importOutlineFile').click()">
      <div class="emoji">📄</div>
      <div style="font-size:16px; font-weight:600; margin-bottom:4px;">点击上传 TXT/MD/OPML/MM/JSON</div>
      <div style="font-size:13px; color:var(--text-secondary);">或直接在下方粘贴文本</div>
    </div>
    <div class="form-group">
      <label class="form-label">大纲文本（空格/Tab/# 缩进表示层级）</label>
      <textarea class="form-textarea" id="importOutlineText" placeholder="中心主题&#10;  第一章&#10;    第一节&#10;      知识点1&#10;    第二节" style="min-height:200px;"></textarea>
    </div>
    <div style="background:var(--primary-ultra-light); border-radius:10px; padding:12px; font-size:13px; color:var(--text-secondary); margin-bottom:12px;">
      💡 支持格式：缩进文本、Markdown # 标题、OPML、FreeMind .mm、本应用 JSON<br>
      📌 图片/PDF/PPT 请先提取文字，再粘贴到上方文本框。
    </div>
  `, `
    <div class="btn-row">
      <button class="btn btn-secondary" onclick="document.getElementById('importOutlineFile').click()">上传文件</button>
      <button class="btn btn-primary" onclick="confirmImportOutline()">导入并生成</button>
    </div>
  `);
}

function showImportFromTemplate() {
  // 模板库
  const templates = [
    {
      name: '章节复习模板',
      title: '章节复习',
      root: '本章主题',
      children: [
        { text: '核心概念', children: [{text:'定义'},{text:'特征'},{text:'分类'}] },
        { text: '重点难点', children: [{text:'难点1'},{text:'难点2'}] },
        { text: '典型例题', children: [{text:'题目'},{text:'解题思路'}] },
        { text: '应用拓展', children: [{text:'实例'},{text:'延伸阅读'}] },
        { text: '自测要点', children: [{text:'问答题'},{text:'论述题'}] }
      ]
    },
    {
      name: '知识点对比模板',
      title: '知识对比',
      root: '对比主题',
      children: [
        { text: '概念A', children: [{text:'定义'},{text:'特点'},{text:'适用场景'}] },
        { text: '概念B', children: [{text:'定义'},{text:'特点'},{text:'适用场景'}] },
        { text: '相同点', children: [{text:'共性1'}] },
        { text: '不同点', children: [{text:'差异1'},{text:'差异2'}] },
        { text: '联系', children: [{text:'相互关系'}] }
      ]
    },
    {
      name: '论述题答题框架',
      title: '论述题',
      root: '题目核心',
      children: [
        { text: '破题', children: [{text:'关键词解读'},{text:'考查方向'}] },
        { text: '论点', children: [{text:'总论点'},{text:'分论点1'},{text:'分论点2'},{text:'分论点3'}] },
        { text: '论据', children: [{text:'理论依据'},{text:'作品实例'},{text:'史实'}] },
        { text: '论证', children: [{text:'逻辑链条'},{text:'因果分析'}] },
        { text: '结论', children: [{text:'总结提升'},{text:'价值判断'}] }
      ]
    },
    {
      name: '艺术概论框架',
      title: '艺术概论总览',
      root: '艺术概论',
      children: [
        { text: '艺术本质', children: [{text:'艺术与社会'},{text:'艺术的起源'},{text:'艺术的特征'}] },
        { text: '艺术门类', children: [{text:'实用艺术'},{text:'造型艺术'},{text:'综合艺术'},{text:'语言艺术'}] },
        { text: '艺术创作', children: [{text:'艺术家'},{text:'创作过程'},{text:'创作心理'}] },
        { text: '艺术作品', children: [{text:'艺术层次'},{text:'典型与意境'},{text:'艺术风格'}] },
        { text: '艺术接受', children: [{text:'艺术鉴赏'},{text:'艺术批评'},{text:'艺术教育'}] }
      ]
    }
  ];

  let templateHTML = '<div class="settings-group" style="margin:0;">';
  templates.forEach((t, i) => {
    templateHTML += `<button class="action-item" onclick="createMindmapFromTemplate(${i})">
      <span class="icon">📋</span>
      <span>${escapeHtml(t.name)}</span>
      <span class="arrow">›</span>
    </button>`;
  });
  templateHTML += '</div>';

  window._templates = templates;
  openSheet('选择模板', templateHTML, '');
}

function createMindmapFromTemplate(idx) {
  const t = window._templates[idx];
  function buildNode(data) {
    const node = createNode(data.text);
    if (data.children) {
      node.children = data.children.map(buildNode);
    }
    return node;
  }
  const root = buildNode({ text: t.root, children: t.children });
  const subject = findSubject(currentSubjectId);
  const newMm = {
    id: genId(),
    title: t.title,
    root: root,
    starred: false,
    createdAt: Date.now(),
    updatedAt: Date.now()
  };
  subject.mindmaps.push(newMm);
  saveData();
  closeSheet();
  renderSubjectDetail();
  showToast('已从模板创建');
}

// 处理思维导图文件导入
function handleMmFile(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    const content = e.target.result;
    const fileName = file.name;
    const ext = fileName.split('.').pop().toLowerCase();
    let root = null;
    let title = fileName.replace(/\.[^/.]+$/, '');

    try {
      if (ext === 'json') {
        const data = JSON.parse(content);
        // 本应用导出的导图 JSON 或备份
        if (data.root) {
          root = normalizeNode(data.root);
          if (data.title) title = data.title;
        } else if (data.subjects) {
          // 全量备份，提示用户去设置页导入
          showToast('检测到全量备份，请到设置页导入');
          event.target.value = '';
          return;
        }
      } else if (ext === 'opml' || ext === 'xml') {
        root = parseOPML(content);
      } else if (ext === 'mm') {
        root = parseFreeMindMM(content);
      } else {
        // txt/md
        root = parseAutoOutline(content);
      }

      if (!root) {
        showToast('无法解析该文件，请检查格式');
        event.target.value = '';
        return;
      }

      const subject = findSubject(currentSubjectId);
      const newMm = {
        id: genId(),
        title: title,
        root: root,
        starred: false,
        createdAt: Date.now(),
        updatedAt: Date.now()
      };
      subject.mindmaps.push(newMm);
      saveData();
      showToast('✅ 导入成功：' + title);
      renderSubjectDetail();
    } catch(err) {
      console.error(err);
      showToast('解析失败：' + err.message);
    }
    event.target.value = '';
  };
  reader.readAsText(file);
}

// 规范化节点（确保字段完整）
function normalizeNode(data) {
  const node = createNode(data.text || '未命名');
  node.id = data.id || genId();
  node.status = data.status || 'none';
  node.link = data.link || '';
  node.note = data.note || '';
  node.collapsed = data.collapsed || false;
  if (data.children && Array.isArray(data.children)) {
    node.children = data.children.map(normalizeNode);
  }
  return node;
}

// 解析 OPML 格式
function parseOPML(content) {
  const parser = new DOMParser();
  const doc = parser.parseFromString(content, 'text/xml');
  const parseError = doc.querySelector('parsererror');
  if (parseError) throw new Error('XML 格式错误');

  function buildFromOutline(el) {
    const text = el.getAttribute('text') || el.getAttribute('title') || '未命名';
    const node = createNode(text);
    node.note = el.getAttribute('note') || el.getAttribute('_note') || '';
    const childrenEls = el.querySelectorAll(':scope > outline');
    // :scope 在 XML 中可能不支持，改用 children 过滤
    const allChildren = Array.from(el.children).filter(c => c.tagName.toLowerCase() === 'outline');
    if (allChildren.length > 0) {
      node.children = allChildren.map(buildFromOutline);
    }
    return node;
  }

  const body = doc.querySelector('body');
  if (!body) throw new Error('OPML 缺少 body');
  const rootOutline = body.querySelector('outline');
  if (!rootOutline) throw new Error('OPML 未找到节点');
  return buildFromOutline(rootOutline);
}

// 解析 FreeMind .mm 格式（XML）
function parseFreeMindMM(content) {
  const parser = new DOMParser();
  const doc = parser.parseFromString(content, 'text/xml');
  const parseError = doc.querySelector('parsererror');
  if (parseError) throw new Error('XML 格式错误');

  function buildFromNode(el) {
    const text = el.getAttribute('TEXT') || '未命名';
    const node = createNode(text);
    const link = el.getAttribute('LINK');
    if (link) node.link = link;
    // FreeMind 的 richcontent 备注
    const richContent = el.querySelector(':scope > richcontent');
    const rc = Array.from(el.children).find(c => c.tagName.toLowerCase() === 'richcontent');
    if (rc) {
      const textContent = rc.textContent.trim();
      if (textContent) node.note = textContent;
    }
    const childNodes = Array.from(el.children).filter(c => c.tagName.toLowerCase() === 'node');
    if (childNodes.length > 0) {
      node.children = childNodes.map(buildFromNode);
    }
    return node;
  }

  const rootEl = doc.querySelector('map > node');
  if (!rootEl) throw new Error('FreeMind .mm 未找到根节点');
  return buildFromNode(rootEl);
}

// 自动解析文本大纲（支持缩进 / Markdown # / - 列表）
function parseAutoOutline(content) {
  const lines = content.split('\n').filter(l => l.trim());
  if (lines.length === 0) return null;

  // 判断是否为 Markdown 标题格式（# 开头）
  const mdHeadingCount = lines.filter(l => /^#{1,6}\s/.test(l)).length;
  const mdListItemCount = lines.filter(l => /^(\s*)[-*+]\s/.test(l)).length;

  if (mdHeadingCount >= 2 && mdHeadingCount > mdListItemCount) {
    return parseMarkdownHeadings(lines);
  }
  // 否则按缩进文本解析
  return parseOutline(lines);
}

// 解析 Markdown # 标题
function parseMarkdownHeadings(lines) {
  function getLevel(line) {
    const m = line.match(/^(#{1,6})\s/);
    return m ? m[1].length : 0;
  }
  function getText(line) {
    return line.replace(/^#{1,6}\s+/, '').replace(/\s*\[([^]]+)\]\s*$/, '').trim();
  }
  // 第一个 # 标题作为根
  const firstHeadingIdx = lines.findIndex(l => /^#{1,6}\s/.test(l));
  if (firstHeadingIdx < 0) return null;

  const root = createNode(getText(lines[firstHeadingIdx]) || '中心主题');
  const stack = [{ node: root, level: getLevel(lines[firstHeadingIdx]) }];

  for (let i = firstHeadingIdx + 1; i < lines.length; i++) {
    const level = getLevel(lines[i]);
    if (level === 0) continue;
    const text = getText(lines[i]);
    const newNode = createNode(text);

    while (stack.length > 1 && stack[stack.length - 1].level >= level) {
      stack.pop();
    }
    const parent = stack[stack.length - 1];
    parent.node.children = parent.node.children || [];
    parent.node.children.push(newNode);
    stack.push({ node: newNode, level: level });
  }
  return root;
}

function createSubject() {
  const name = document.getElementById('newSubjectName').value.trim();
  if (!name) { showToast('请输入科目名称'); return; }
  const subject = {
    id: genId(),
    name: name,
    icon: selectedIcon,
    color: selectedColor,
    mindmaps: []
  };
  appData.subjects.push(subject);
  saveData();
  closeSheet();
  renderHome();
  showToast('科目已创建');
}

function createMindmap() {
  const title = document.getElementById('newMindmapTitle').value.trim();
  const rootText = document.getElementById('newMindmapRoot').value.trim() || title;
  if (!title) { showToast('请输入导图标题'); return; }
  const subject = findSubject(currentSubjectId);
  const mm = {
    id: genId(),
    title: title,
    root: createNode(rootText),
    starred: false,
    pinned: false,
    createdAt: Date.now(),
    updatedAt: Date.now()
  };
  subject.mindmaps.push(mm);
  saveData();
  closeSheet();
  renderSubjectDetail();
  showToast('导图已创建');
}

// ==================== 科目管理 ====================
function editSubject(subjectId) {
  const subject = findSubject(subjectId);
  if (!subject) return;
  openSheet('编辑科目', `
    <div class="form-group">
      <label class="form-label">科目名称</label>
      <input type="text" class="form-input" id="editSubjectName" value="${escapeHtml(subject.name)}">
    </div>
    <div class="form-group">
      <label class="form-label">图标</label>
      <div style="display:flex; flex-wrap:wrap; gap:8px;" id="iconPicker2">
        ${['📖','🎭','🎬','🍿','✍️','🎵','🎨','📐','🧪','💻','🌍','📜','🏛️','🔬','📊','🎯'].map(emoji =>
          `<button class="subject-action-btn" style="font-size:22px; width:44px; height:44px;" data-icon="${emoji}" onclick="selectIcon2('${emoji}')">${emoji}</button>`
        ).join('')}
      </div>
    </div>
    <div class="form-group">
      <label class="form-label">颜色</label>
      <div style="display:flex; flex-wrap:wrap; gap:8px;" id="colorPicker2">
        ${['color-teal','color-blue','color-purple','color-orange','color-red','color-green','color-pink','color-indigo'].map(c =>
          `<button class="subject-action-btn ${c}" data-color="${c}" style="width:44px; height:44px; border-radius:10px;" onclick="selectColor2('${c}')"></button>`
        ).join('')}
      </div>
    </div>
  `, `
    <div class="btn-row">
      <button class="btn btn-danger" onclick="deleteSubject('${subjectId}')">删除科目</button>
      <button class="btn btn-primary" onclick="saveSubjectEdit('${subjectId}')">保存</button>
    </div>
  `);
  // 初始化选中
  selectedIcon = subject.icon;
  selectedColor = subject.color;
  setTimeout(() => {
    document.querySelectorAll('#iconPicker2 button').forEach(b => {
      if (b.dataset.icon === subject.icon) b.style.background = 'var(--primary-ultra-light)';
    });
    document.querySelectorAll('#colorPicker2 button').forEach(b => {
      if (b.dataset.color === subject.color) b.style.outline = '3px solid var(--primary)';
    });
  }, 100);
}

function selectIcon2(emoji) {
  selectedIcon = emoji;
  document.querySelectorAll('#iconPicker2 button').forEach(b => b.style.background = '');
  event.target.style.background = 'var(--primary-ultra-light)';
}

function selectColor2(color) {
  selectedColor = color;
  document.querySelectorAll('#colorPicker2 button').forEach(b => b.style.outline = 'none');
  event.target.style.outline = '3px solid var(--primary)';
}

function saveSubjectEdit(subjectId) {
  const subject = findSubject(subjectId);
  const name = document.getElementById('editSubjectName').value.trim();
  if (!name) { showToast('请输入科目名称'); return; }
  subject.name = name;
  subject.icon = selectedIcon;
  subject.color = selectedColor;
  saveData();
  closeSheet();
  renderHome();
  showToast('已保存');
}

function deleteSubject(subjectId) {
  if (!confirm('删除科目将同时删除其下所有导图，确认？')) return;
  appData.subjects = appData.subjects.filter(s => s.id !== subjectId);
  saveData();
  closeSheet();
  renderHome();
  showToast('科目已删除');
}

function manageSubjects() {
  navigateTo('home');
  showToast('在首页点击科目旁的 ✏️ 可编辑/删除');
}

// ==================== 备份/恢复 ====================
function openBackupSheet() {
  openSheet('数据备份', `
    <div class="settings-group" style="margin:0;">
      <button class="action-item" onclick="exportBackup()">
        <span class="icon">📤</span><span>导出全部数据（JSON）</span>
      </button>
      <button class="action-item" onclick="document.getElementById('importBackupFile2').click()">
        <span class="icon">📥</span><span>导入备份恢复</span>
      </button>
    </div>
    <input type="file" id="importBackupFile2" accept=".json" class="file-input-hidden" onchange="importBackup(event)">
    <div style="margin-top:16px; padding:14px; background:var(--primary-ultra-light); border-radius:12px; font-size:14px; color:var(--text-secondary); line-height:1.6;">
      💡 建议定期导出备份，以防数据丢失。导入备份会覆盖当前数据。
    </div>
  `, '');
}

function exportBackup() {
  const data = JSON.stringify(appData, null, 2);
  const blob = new Blob([data], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = '专业课小能手_备份_' + new Date().toISOString().slice(0,10) + '.json';
  a.click();
  URL.revokeObjectURL(url);
  showToast('备份已导出');
  closeSheet();
}

function importBackup(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    try {
      const data = JSON.parse(e.target.result);
      if (!data.subjects) throw new Error('格式错误');
      if (!confirm('导入将覆盖当前所有数据，确认？')) return;
      appData = data;
      saveData();
      closeSheet();
      navigateTo('home');
      showToast('备份已恢复');
    } catch(err) {
      showToast('文件格式错误');
    }
  };
  reader.readAsText(file);
  event.target.value = '';
}

function clearAllData() {
  if (!confirm('确认清空所有数据？此操作不可恢复！')) return;
  if (!confirm('再次确认：所有科目和导图将被删除！')) return;
  localStorage.removeItem(STORAGE_KEY);
  appData = { subjects: [], settings: {} };
  initDefaultData();
  navigateTo('home');
  showToast('数据已清空，已恢复默认科目');
}

// ==================== Sheet 弹窗 ====================
function openSheet(title, bodyHTML, actionsHTML) {
  document.getElementById('sheetTitle').textContent = title;
  document.getElementById('sheetBody').innerHTML = bodyHTML;
  document.getElementById('sheetActions').innerHTML = actionsHTML || '';
  document.getElementById('sheet').classList.add('open');
  document.getElementById('sheetOverlay').classList.add('open');
}

function closeSheet() {
  document.getElementById('sheet').classList.remove('open');
  document.getElementById('sheetOverlay').classList.remove('open');
}

// ==================== Toast ====================
function showToast(msg) {
  const toast = document.getElementById('toast');
  toast.textContent = msg;
  toast.classList.add('show');
  clearTimeout(toast._timer);
  toast._timer = setTimeout(() => toast.classList.remove('show'), 2500);
}

// ==================== 番茄钟 ====================
let pomodoroDuration = 25 * 60;
let pomodoroRemaining = 25 * 60;
let pomodoroRunning = false;
let pomodoroTimer = null;
let pomodoroMode = '专注';
let pomodoroBreakTime = 5;

function setPomodoroMode(work, brk, label) {
  pomodoroDuration = work * 60;
  pomodoroBreakTime = brk;
  pomodoroMode = label;
  pomodoroRemaining = work * 60;
  pomodoroRunning = false;
  clearInterval(pomodoroTimer);
  updatePomodoroDisplay();
  document.querySelectorAll('.pomodoro-settings .chip').forEach(c => c.classList.remove('active'));
  event.target.classList.add('active');
  document.getElementById('pomodoroStartBtn').textContent = '▶ 开始专注';
}

function togglePomodoro() {
  if (pomodoroRunning) {
    clearInterval(pomodoroTimer);
    pomodoroRunning = false;
    document.getElementById('pomodoroStartBtn').textContent = '▶ 继续';
    document.getElementById('pomodoroStatus').textContent = '已暂停';
  } else {
    pomodoroRunning = true;
    document.getElementById('pomodoroStartBtn').textContent = '⏸ 暂停';
    document.getElementById('pomodoroStatus').textContent = pomodoroMode + '中...';
    pomodoroTimer = setInterval(() => {
      pomodoroRemaining--;
      if (pomodoroRemaining <= 0) {
        clearInterval(pomodoroTimer);
        pomodoroRunning = false;
        document.getElementById('pomodoroStartBtn').textContent = '▶ 开始';
        document.getElementById('pomodoroStatus').textContent = '🎉 时间到！休息一下';
        try { navigator.vibrate && navigator.vibrate([200, 100, 200, 100, 200]); } catch(e) {}
        alert('🎉 时间到！专注完成，休息一下。');
        pomodoroRemaining = pomodoroBreakTime * 60;
      }
      updatePomodoroDisplay();
    }, 1000);
  }
}

function resetPomodoro() {
  clearInterval(pomodoroTimer);
  pomodoroRunning = false;
  pomodoroRemaining = pomodoroDuration;
  document.getElementById('pomodoroStartBtn').textContent = '▶ 开始专注';
  document.getElementById('pomodoroStatus').textContent = '准备开始专注';
  updatePomodoroDisplay();
}

function updatePomodoroDisplay() {
  const m = Math.floor(pomodoroRemaining / 60);
  const s = pomodoroRemaining % 60;
  const timeStr = String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0');
  document.getElementById('pomodoroTime').textContent = timeStr;
  const circumference = 565.48;
  const progress = 1 - pomodoroRemaining / pomodoroDuration;
  document.getElementById('pomodoroProgress').setAttribute('stroke-dashoffset', circumference * progress);
}

// ==================== AI 助手 ====================
function aiGenerateQuiz() {
  // 找到最近的导图
  let lastMm = null;
  appData.subjects.forEach(s => {
    s.mindmaps.forEach(m => {
      if (!lastMm || (m.updatedAt || 0) > (lastMm.updatedAt || 0)) lastMm = m;
    });
  });
  if (!lastMm) {
    document.getElementById('aiOutput').textContent = '没有可用的导图，请先创建。';
    return;
  }
  const allNodes = [];
  countNodes(lastMm.root, n => { if (n.id !== lastMm.root.id) allNodes.push(n); });
  if (allNodes.length === 0) {
    document.getElementById('aiOutput').textContent = '导图没有子节点，无法出题。';
    return;
  }
  const random = allNodes[Math.floor(Math.random() * allNodes.length)];
  let output = `🎲 随机抽查\n\n`;
  output += `从导图「${lastMm.title}」中抽取：\n\n`;
  output += `📌 节点内容：${random.text}\n\n`;
  if (random.note) {
    output += `📝 参考/答案：\n${random.note}\n`;
  } else {
    output += `（此节点没有备注，尝试回忆其上下文）\n`;
  }
  if (random.link) output += `\n🔗 延伸阅读：${random.link}\n`;
  document.getElementById('aiOutput').textContent = output;
}

function aiSummary() {
  let output = '📊 复习进度总览\n\n';
  let totalNodes = 0, totalMastered = 0;
  appData.subjects.forEach(s => {
    const stats = getSubjectStats(s);
    totalNodes += stats.total;
    totalMastered += stats.mastered;
    output += `${s.icon || '📖'} ${s.name}\n`;
    output += `   导图数：${stats.mindmapCount}，节点：${stats.total}，已掌握：${stats.mastered}（${stats.percent}%）\n\n`;
  });
  const overall = totalNodes === 0 ? 0 : Math.round(totalMastered / totalNodes * 100);
  output += `──────────\n`;
  output += `总计：${totalNodes} 节点，${totalMastered} 已掌握，整体进度 ${overall}%\n`;
  document.getElementById('aiOutput').textContent = output;
}

function aiTips() {
  const tips = [
    '💡 专业课复习建议\n\n',
    '1. 🧠 主动回忆：用「回忆模式」隐藏子节点，逐级自测。研究表明主动回忆比被动阅读高效 3 倍。\n\n',
    '2. 🎲 随机抽查：利用随机抽查功能，打乱顺序检验掌握程度，发现薄弱环节。\n\n',
    '3. 🚦 状态标记：每次复习后及时更新节点掌握程度，红色重点攻克，绿色可降低复习频率。\n\n',
    '4. 📐 间隔重复：对红色节点 1 天后复习，黄色 3 天后，绿色 7 天后。番茄钟辅助专注。\n\n',
    '5. 📝 善用备注：将关键定义、例子、论述要点写入备注，形成自己的知识库。\n\n',
    '6. 🔗 链接关联：为节点添加相关网页/论文链接，拓展理解深度。\n\n',
    '7. 📖 脑书模式：长文复习时可切换大纲视图，快速浏览整体结构，发现知识盲区。\n\n',
    '8. 📥 导入生成：将教材目录复制粘贴生成导图框架，再逐步填充内容。'
  ];
  document.getElementById('aiOutput').textContent = tips.join('');
}

// ==================== 工具函数 ====================
function escapeHtml(text) {
  if (!text) return '';
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

// ==================== 初始化 ====================
loadData();
renderHome();

// PWA 安装提示
let deferredPrompt = null;
window.addEventListener('beforeinstallprompt', function(e) {
  e.preventDefault();
  deferredPrompt = e;
  showToast('📌 点击"添加到主屏幕"即可安装为 App');
});

// 防止双击缩放
document.addEventListener('touchend', function(e) {
  const now = Date.now();
  if (now - (window._lastTouch || 0) <= 300) {
    e.preventDefault();
  }
  window._lastTouch = now;
}, { passive: false });

// 禁止手势缩放
document.addEventListener('gesturestart', function(e) {
  e.preventDefault();
});

</script>
</body>
</html>

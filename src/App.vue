<template>
  <div class="app">
    <!-- 顶部导航栏 -->
    <header class="header">
      <div class="header-content">
        <!-- 左侧：Logo和名称 -->
        <div class="header-left">
          <div class="logo">
            <span>🏦</span>
            <span>数据门户平台</span>
          </div>
        </div>
        
        <!-- 中部：导航菜单 -->
        <div class="header-nav">
          <ul class="nav-menu">
            <li class="nav-item active">首页</li>
            <li class="nav-item">数据中心</li>
            <li class="nav-item">开发中心</li>
            <li class="nav-item">资产中心</li>
            <li class="nav-item">AI助手</li>
            <li class="nav-item">AI分析</li>
            <li class="nav-item">个人中心</li>
          </ul>
        </div>
        
        <!-- 右侧：用户信息和通知 -->
        <div class="header-right">
          <div class="user-info">
            <span class="user-avatar">张</span>
            <span class="user-name">张三</span>
          </div>
          <div class="message-center">
            <button class="message-btn" @click="toggleMessageCenter">
              <span>🔔</span>
              <span class="message-badge">3</span>
            </button>
          </div>
          <div class="theme-toggle">
            <span>🌙</span>
          </div>
        </div>
      </div>
    </header>
    
    <!-- 主横幅区域 -->
    <section class="main-banner">
      <div class="banner-content">
        <div class="banner-search">
          <div class="search-tabs">
            <span class="search-tab active">自然客户</span>
            <span class="search-tab">测试AI助手</span>
          </div>
          <div class="search-box">
            <input type="text" placeholder="立即可得数据，数据服务，需求大厅，数据分析报告" />
            <button class="search-btn">🔍</button>
          </div>
        </div>
      </div>
    </section>
    
    <!-- 主内容区 -->
    <main class="container">
      <!-- 核心功能区 -->
      <section class="core-functions">
        <div class="function-header">
          <h2 class="section-title">平台产品</h2>
          <div class="function-tabs">
            <span class="function-tab active">用数据</span>
            <span class="function-tab">查资产</span>
            <span class="function-tab">提需求</span>
            <span class="function-tab">智分析</span>
            <span class="function-tab">做治理</span>
          </div>
        </div>
        <div class="function-grid">
          <!-- 农商e查 -->
          <div class="function-card">
            <div class="function-icon">💳</div>
            <h3 class="function-name">农商e查</h3>
          </div>
          
          <!-- 信贷人员画像 -->
          <div class="function-card">
            <div class="function-icon">👤</div>
            <h3 class="function-name">信贷人员画像</h3>
          </div>
          
          <!-- 智能问数 -->
          <div class="function-card">
            <div class="function-icon">🤖</div>
            <h3 class="function-name">智能问数</h3>
          </div>
        </div>
      </section>
      
      <!-- 常用文档和待办事项区域 -->
      <section class="common-documents-todo">
        <div class="common-documents-todo-container">
          <!-- 左侧：常用文档 -->
          <div class="common-documents">
            <div class="section-header">
              <h2 class="section-title">常用文档</h2>
              <span class="section-more">更多</span>
            </div>
            <div class="document-tabs">
              <span class="document-tab active">常用文档</span>
              <span class="document-tab">数据词典-指标导入模板</span>
              <span class="document-tab">数据字典与外部系统对接数据</span>
              <span class="document-tab">江苏农商行开放DataS平台升...</span>
              <span class="document-tab">文档</span>
              <span class="document-tab">灾备演练脚本导入模板</span>
              <span class="document-tab">应急预案</span>
              <span class="document-tab">授权委托贷款管理系统设计...</span>
            </div>
          </div>
          
          <!-- 右侧：待办事项 -->
          <div class="todo-section">
            <div class="section-header">
              <h2 class="section-title">待办事项</h2>
              <span class="section-more">更多</span>
            </div>
            <div class="todo-tabs">
              <span class="todo-tab active">全部</span>
              <span class="todo-tab">项目需求</span>
              <span class="todo-tab">研发任务</span>
              <span class="todo-tab">测试任务</span>
              <span class="todo-tab">服务订阅</span>
              <span class="todo-tab">数据申请</span>
              <span class="todo-tab">岗位管理</span>
              <span class="todo-tab">其他</span>
            </div>
            <div class="todo-counts">
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
              <span class="todo-count">0</span>
            </div>
          </div>
        </div>
      </section>
      
      <!-- 推荐与公告区 -->
      <section class="recommendation-announcement">
        <div class="recommendation-announcement-container">
          <!-- 左侧：公告栏 -->
          <div class="announcement-section">
            <h2 class="section-title">公告栏</h2>
            <div class="announcement-tabs">
              <span class="announcement-tab" :class="{ active: activeAnnouncementTab === '平台公告' }" @click="activeAnnouncementTab = '平台公告'">平台公告</span>
              <span class="announcement-tab" :class="{ active: activeAnnouncementTab === '数据公告' }" @click="activeAnnouncementTab = '数据公告'">数据公告</span>
              <span class="announcement-tab" :class="{ active: activeAnnouncementTab === '监管通知' }" @click="activeAnnouncementTab = '监管通知'">监管通知</span>
            </div>
            <div class="announcement-list">
              <div class="announcement-item" v-for="announcement in filteredAnnouncements" :key="announcement.id">
                <div class="announcement-title">{{ announcement.title }}</div>
                <div class="announcement-date">{{ announcement.date }}</div>
              </div>
            </div>
          </div>
          
          <!-- 右侧：推荐内容 -->
          <div class="recommendation-section">
            <h2 class="section-title">推荐内容</h2>
            <div class="recommendation-tabs">
              <span class="recommendation-tab" :class="{ active: activeRecommendationTab === '热门数据' }" @click="activeRecommendationTab = '热门数据'">热门数据</span>
              <span class="recommendation-tab" :class="{ active: activeRecommendationTab === '热门报表' }" @click="activeRecommendationTab = '热门报表'">热门报表</span>
            </div>
            
            <!-- 热门数据 -->
            <div class="recommendation-content" v-if="activeRecommendationTab === '热门数据'">
              <div class="hot-data-list">
                <div class="hot-data-item" v-for="(data, index) in hotData" :key="index" @click="viewDataDetail(data.name)">
                  <div class="hot-data-name">{{ data.name }}</div>
                  <div class="hot-data-count">使用次数：{{ data.count }}次</div>
                </div>
              </div>
            </div>
            
            <!-- 热门报表 -->
            <div class="recommendation-content" v-if="activeRecommendationTab === '热门报表'">
              <div class="hot-report-list">
                <div class="hot-report-item" v-for="(report, index) in hotReports" :key="index" @click="viewReportDetail(report.name)">
                  <div class="hot-report-name">{{ report.name }}</div>
                  <div class="hot-report-owner">负责人：{{ report.owner }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- 页脚 -->
      <footer class="footer">
        <div class="footer-content">
          <div class="footer-info">
            <div class="footer-item">平台说明：农商银行数据资产门户系统</div>
            <div class="footer-item">技术支持单位：信息科技部</div>
            <div class="footer-item">联系方式：010-12345678</div>
            <div class="footer-item">版权信息：© 2026 农商银行 版权所有</div>
          </div>
        </div>
      </footer>
    </main>
    
    <!-- 功能详情弹窗 -->
    <div class="function-modal" v-if="showModal">
      <div class="modal-content">
        <div class="modal-header">
          <h3>{{ selectedFunction }}详情</h3>
          <button class="modal-close" @click="closeModal">×</button>
        </div>
        <div class="modal-body">
          <p>这里是{{ selectedFunction }}的详细信息和功能介绍。</p>
        </div>
        <div class="modal-footer">
          <button class="modal-btn" @click="closeModal">关闭</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      // 搜索标签
      selectedTag: '',
      // 消息中心
      showMessageCenter: false,
      // 用户菜单
      showUserMenu: false,
      // 核心功能
      showModal: false,
      selectedFunction: '',
      // 待办事项
      todos: [
        { name: '数据资产盘点审批', status: '待审批', completed: false },
        { name: '指标异常处理', status: '处理中', completed: false }
      ],
      // 提醒
      reminders: [
        { type: '指标异常', content: '不良贷款率指标出现异常波动', read: false },
        { type: '数据更新', content: '2026年1月存款数据已更新', read: false }
      ],
      // 常用报表
      reports: [
        { name: '月度经营分析报表', views: 128 },
        { name: '客户结构分析报表', views: 96 }
      ],
      // 公告
      announcements: [
        { id: 1, title: '关于数据门户系统升级的通知', date: '2026-02-01', category: '平台公告' },
        { id: 2, title: '2026年第一季度数据质量报告发布', date: '2026-01-15', category: '数据公告' },
        { id: 3, title: '关于加强数据安全管理的通知', date: '2026-01-10', category: '监管通知' }
      ],
      activeAnnouncementTab: '平台公告',
      // 推荐内容
      activeRecommendationTab: '热门数据',
      hotData: [
        { name: '客户存款数据', count: 128 },
        { name: '贷款规模分析', count: 96 }
      ],
      hotReports: [
        { name: '月度经营分析报表', owner: '王经理' },
        { name: '客户结构分析报表', owner: '李经理' }
      ]
    }
  },
  computed: {
    filteredAnnouncements() {
      return this.announcements.filter(item => item.category === this.activeAnnouncementTab)
    }
  },
  methods: {
    // 搜索标签
    selectSearchTag(tag) {
      this.selectedTag = this.selectedTag === tag ? '' : tag
    },
    // 消息中心
    toggleMessageCenter() {
      this.showMessageCenter = !this.showMessageCenter
      this.showUserMenu = false
    },
    // 用户菜单
    toggleUserMenu() {
      this.showUserMenu = !this.showUserMenu
      this.showMessageCenter = false
    },
    // 核心功能
    showFunctionDetail(func) {
      this.selectedFunction = func
      this.showModal = true
    },
    closeModal() {
      this.showModal = false
    },
    // 待办事项
    toggleTodoStatus(index) {
      this.todos[index].completed = !this.todos[index].completed
    },
    // 提醒
    markReminderAsRead(index) {
      this.reminders[index].read = true
    },
    // 常用报表
    openReport(name) {
      console.log('打开报表：', name)
    },
    // 快速功能
    openQuickFunction(name) {
      console.log('打开功能：', name)
    },
    // 热门数据
    viewDataDetail(name) {
      console.log('查看数据详情：', name)
    },
    // 热门报表
    viewReportDetail(name) {
      console.log('查看报表详情：', name)
    }
  }
}
</script>

<style>
/* 全局样式已在style.css中定义 */

/* 交互样式 */
.search-tag.active {
  color: var(--primary-color);
  background-color: rgba(22, 93, 255, 0.2);
  font-weight: 500;
}

.message-dropdown,
.user-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 8px;
  background-color: var(--bg-white);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  padding: 8px 0;
  min-width: 200px;
  z-index: 1000;
}

.message-item,
.user-menu-item {
  padding: 12px 16px;
  cursor: pointer;
  transition: var(--transition);
}

.message-item:hover,
.user-menu-item:hover {
  background-color: var(--bg-blue);
}

.message-time {
  font-size: 12px;
  color: var(--text-light);
  margin-top: 4px;
}

.function-detail {
  margin-top: 16px;
  padding-top: 12px;
  border-top: 1px solid var(--border-color);
}

.function-features {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.function-features span {
  font-size: 12px;
  color: var(--primary-color);
  background-color: rgba(22, 93, 255, 0.1);
  padding: 4px 12px;
  border-radius: 12px;
}

.todo-checkbox {
  width: 20px;
  height: 20px;
  border: 2px solid var(--border-color);
  border-radius: 4px;
  margin-right: 12px;
  cursor: pointer;
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
}

.todo-checkbox.checked {
  background-color: var(--primary-color);
  border-color: var(--primary-color);
  color: white;
}

.todo-checkbox.checked::after {
  content: '✓';
  font-size: 12px;
  font-weight: bold;
}

.todo-info.completed .todo-name {
  text-decoration: line-through;
  color: var(--text-light);
}

.reminder-read {
  font-size: 12px;
  color: var(--text-light);
  margin-left: 8px;
}

.report-views {
  font-size: 12px;
  color: var(--text-light);
  margin-top: 4px;
}

.announcement-tabs,
.recommendation-tabs {
  display: flex;
  gap: 24px;
  margin-bottom: 20px;
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 12px;
}

.announcement-tab,
.recommendation-tab {
  font-size: 14px;
  color: var(--text-secondary);
  cursor: pointer;
  padding-bottom: 8px;
  border-bottom: 2px solid transparent;
  transition: var(--transition);
}

.announcement-tab:hover,
.recommendation-tab:hover {
  color: var(--primary-color);
}

.announcement-tab.active,
.recommendation-tab.active {
  color: var(--primary-color);
  border-bottom-color: var(--primary-color);
  font-weight: 500;
}

.function-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.modal-content {
  background-color: var(--bg-white);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  width: 400px;
  max-width: 90%;
}

.modal-header {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.modal-header h3 {
  margin: 0;
  font-size: 16px;
  font-weight: bold;
}

.modal-close {
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  color: var(--text-secondary);
}

.modal-body {
  padding: 20px;
}

.modal-footer {
  padding: 16px 20px;
  border-top: 1px solid var(--border-color);
  display: flex;
  justify-content: flex-end;
}

.modal-btn {
  padding: 8px 16px;
  border: 1px solid var(--border-color);
  border-radius: var(--border-radius);
  background-color: var(--bg-white);
  cursor: pointer;
  transition: var(--transition);
}

.modal-btn:hover {
  border-color: var(--primary-color);
  color: var(--primary-color);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .message-dropdown,
  .user-dropdown {
    right: -10px;
  }
}
</style>
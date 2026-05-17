<template>
  <div class="app">
    <el-container>
      <!-- 侧边栏 -->
      <el-aside width="220px" class="sidebar">
        <div class="logo">
          <h3>校园智慧影像</h3>
        </div>
        <el-menu
          :default-active="activeMenu"
          @select="handleMenuSelect"
          background-color="#304156"
          text-color="#bfcbd9"
          active-text-color="#409EFF"
        >
          <el-menu-item index="upload">
            <el-icon><Upload /></el-icon>
            <span>上传影像</span>
          </el-menu-item>
          <el-menu-item index="gallery">
            <el-icon><Picture /></el-icon>
            <span>影像库</span>
          </el-menu-item>
          <el-menu-item index="category">
            <el-icon><Folder /></el-icon>
            <span>分类管理</span>
          </el-menu-item>
          <el-menu-item index="statistics">
            <el-icon><DataAnalysis /></el-icon>
            <span>数据统计</span>
          </el-menu-item>
        </el-menu>
      </el-aside>

      <!-- 主内容区 -->
      <el-container>
        <el-header class="header">
          <h2>校园智慧影像管理系统</h2>
          <div class="user-info">
            <el-dropdown>
              <span class="user-name">管理员</span>
              <template #dropdown>
                <el-dropdown-menu>
                  <el-dropdown-item>个人中心</el-dropdown-item>
                  <el-dropdown-item>退出登录</el-dropdown-item>
                </el-dropdown-menu>
              </template>
            </el-dropdown>
          </div>
        </el-header>

        <el-main class="main-content">
          <!-- 上传组件 -->
          <div v-if="activeMenu === 'upload'">
            <el-card>
              <el-form :inline="true">
                <el-form-item label="选择分类">
                  <el-select v-model="uploadCategory" placeholder="请选择分类">
                    <el-option
                      v-for="cat in categories"
                      :key="cat.name"
                      :label="cat.label"
                      :value="cat.name"
                    />
                  </el-select>
                </el-form-item>
              </el-form>

              <el-upload
                class="upload-area"
                drag
                :action="uploadUrl"
                :data="{ category: uploadCategory, uploaderId: 1 }"
                :on-success="handleUploadSuccess"
                :on-error="handleUploadError"
                multiple
              >
                <el-icon class="upload-icon"><Upload /></el-icon>
                <div class="upload-text">将文件拖到此处，或点击上传</div>
                <div class="upload-hint">支持jpg、png、jpeg格式，单个文件不超过100MB</div>
              </el-upload>
            </el-card>
          </div>

          <!-- 影像库 -->
          <div v-if="activeMenu === 'gallery'">
            <el-card>
              <div class="search-bar">
                <el-input
                  v-model="searchKeyword"
                  placeholder="搜索标签或名称"
                  style="width: 300px"
                  @keyup.enter="searchImages"
                >
                  <template #append>
                    <el-button @click="searchImages">搜索</el-button>
                  </template>
                </el-input>
                <el-select v-model="filterCategory" placeholder="全部分类" clearable style="width: 150px; margin-left: 10px">
                  <el-option
                    v-for="cat in categories"
                    :key="cat.name"
                    :label="cat.label"
                    :value="cat.name"
                  />
                </el-select>
                <el-button type="primary" @click="loadImages" style="margin-left: 10px">刷新</el-button>
              </div>

              <div class="hot-tags">
                <span class="tag-title">热门标签：</span>
                <el-tag
                  v-for="tag in hotTags"
                  :key="tag.name"
                  size="small"
                  style="margin-right: 10px; cursor: pointer"
                  @click="searchKeyword = tag.name; searchImages()"
                >
                  {{ tag.name }} ({{ tag.count }})
                </el-tag>
              </div>

              <el-row :gutter="20" v-loading="loading">
                <el-col :span="6" v-for="img in imageList" :key="img.id" style="margin-bottom: 20px">
                  <el-card class="image-card" :body-style="{ padding: '0px' }">
                    <img :src="'http://localhost:8080' + img.url" class="image">
                    <div class="image-info">
                      <p class="image-name">{{ img.name }}</p>
                      <div class="image-tags">
                        <el-tag
                          v-for="tag in getTagList(img.tags)"
                          :key="tag"
                          size="small"
                          type="info"
                          style="margin-right: 5px"
                        >
                          {{ tag }}
                        </el-tag>
                      </div>
                      <div class="image-stats">
                        <span>👁 {{ img.viewCount }}</span>
                        <span>❤️ {{ img.likeCount }}</span>
                      </div>
                      <div class="image-actions">
                        <el-button size="small" @click="editTags(img)">编辑标签</el-button>
                        <el-button size="small" type="danger" @click="deleteImage(img.id)">删除</el-button>
                      </div>
                    </div>
                  </el-card>
                </el-col>
              </el-row>

              <el-pagination
                v-model:current-page="currentPage"
                v-model:page-size="pageSize"
                :total="total"
                :page-sizes="[10, 20, 50]"
                layout="total, sizes, prev, pager, next"
                @size-change="loadImages"
                @current-change="loadImages"
              />
            </el-card>
          </div>

          <!-- 分类管理 -->
          <div v-if="activeMenu === 'category'">
            <el-card>
              <el-button type="primary" @click="showAddCategory = true">添加分类</el-button>
              <el-table :data="categories" style="margin-top: 20px">
                <el-table-column prop="id" label="ID" width="80"></el-table-column>
                <el-table-column prop="label" label="分类名称"></el-table-column>
                <el-table-column prop="name" label="标识"></el-table-column>
                <el-table-column prop="sortOrder" label="排序"></el-table-column>
                <el-table-column prop="status" label="状态">
                  <template #default="{ row }">
                    <el-tag :type="row.status === 1 ? 'success' : 'danger'">
                      {{ row.status === 1 ? '启用' : '禁用' }}
                    </el-tag>
                  </template>
                </el-table-column>
                <el-table-column label="操作" width="150">
                  <template #default="{ row }">
                    <el-button size="small" @click="editCategory(row)">编辑</el-button>
                    <el-button size="small" type="danger" @click="deleteCategory(row.id)">删除</el-button>
                  </template>
                </el-table-column>
              </el-table>
            </el-card>
          </div>

          <!-- 数据统计 -->
          <div v-if="activeMenu === 'statistics'">
            <el-row :gutter="20">
              <el-col :span="12">
                <el-card>
                  <h3>影像分类统计</h3>
                  <div id="categoryChart" style="height: 400px"></div>
                </el-card>
              </el-col>
              <el-col :span="12">
                <el-card>
                  <h3>热门标签TOP10</h3>
                  <div id="tagChart" style="height: 400px"></div>
                </el-card>
              </el-col>
            </el-row>
          </div>
        </el-main>
      </el-container>
    </el-container>

    <!-- 编辑标签对话框 -->
    <el-dialog v-model="showTagDialog" title="编辑标签" width="500px">
      <el-select v-model="selectedTags" multiple filterable allow-create default-first-option placeholder="请输入标签" style="width: 100%">
        <el-option v-for="tag in commonTags" :key="tag" :label="tag" :value="tag" />
      </el-select>
      <template #footer>
        <el-button @click="showTagDialog = false">取消</el-button>
        <el-button type="primary" @click="saveTags">保存</el-button>
      </template>
    </el-dialog>

    <!-- 添加分类对话框 -->
    <el-dialog v-model="showAddCategory" title="添加分类" width="400px">
      <el-form :model="newCategory">
        <el-form-item label="分类名称">
          <el-input v-model="newCategory.label" placeholder="例如：校园活动" />
        </el-form-item>
        <el-form-item label="标识">
          <el-input v-model="newCategory.name" placeholder="例如：activity" />
        </el-form-item>
        <el-form-item label="排序">
          <el-input-number v-model="newCategory.sortOrder" :min="1" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="showAddCategory = false">取消</el-button>
        <el-button type="primary" @click="addCategory">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script>
import axios from 'axios'
import * as echarts from 'echarts'

export default {
  data() {
    return {
      activeMenu: 'gallery',
      uploadCategory: 'activity',
      uploadUrl: 'http://localhost:8080/api/image/upload',

      categories: [],
      imageList: [],
      loading: false,
      currentPage: 1,
      pageSize: 10,
      total: 0,

      searchKeyword: '',
      filterCategory: '',

      hotTags: [],
      commonTags: ['校园', '活动', '风景', '人物', '会议', '比赛', '毕业', '迎新'],

      showTagDialog: false,
      currentImage: null,
      selectedTags: [],

      showAddCategory: false,
      newCategory: {
        label: '',
        name: '',
        sortOrder: 1,
        status: 1
      }
    }
  },
  mounted() {
    this.loadCategories()
    this.loadImages()
    this.loadHotTags()
  },
  methods: {
    handleMenuSelect(index) {
      this.activeMenu = index
      if (index === 'gallery') {
        this.loadImages()
        this.loadHotTags()
      } else if (index === 'statistics') {
        this.loadStatistics()
      }
    },

    loadCategories() {
      axios.get('/api/category/list').then(res => {
        this.categories = res.data.data || []
      })
    },

    loadImages() {
      this.loading = true
      let url = `/api/image/list?page=${this.currentPage}&size=${this.pageSize}`
      if (this.filterCategory) {
        url += `&category=${this.filterCategory}`
      }
      axios.get(url).then(res => {
        this.imageList = res.data.data?.records || []
        this.total = res.data.data?.total || 0
        this.loading = false
      }).catch(() => {
        this.loading = false
      })
    },

    loadHotTags() {
      axios.get('/api/image/hot-tags').then(res => {
        this.hotTags = res.data.data || []
      })
    },

    searchImages() {
      if (this.searchKeyword) {
        axios.get(`/api/image/search?keyword=${this.searchKeyword}&page=1&size=20`).then(res => {
          this.imageList = res.data.data?.records || []
        })
      } else {
        this.loadImages()
      }
    },

    handleUploadSuccess(response) {
      if (response.code === 200) {
        this.$message.success('上传成功')
        this.loadImages()
      } else {
        this.$message.error(response.message)
      }
    },

    handleUploadError() {
      this.$message.error('上传失败')
    },

    getTagList(tags) {
      if (!tags) return []
      return tags.split(',')
    },

    editTags(image) {
      this.currentImage = image
      this.selectedTags = this.getTagList(image.tags)
      this.showTagDialog = true
    },

    saveTags() {
      axios.put('/api/image/tags', {
        imageId: this.currentImage.id,
        tags: this.selectedTags
      }).then(res => {
        if (res.data.code === 200) {
          this.$message.success('标签更新成功')
          this.showTagDialog = false
          this.loadImages()
        }
      })
    },

    deleteImage(id) {
      this.$confirm('确定删除这张图片吗？', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        axios.delete(`/api/image/${id}`).then(res => {
          if (res.data.code === 200) {
            this.$message.success('删除成功')
            this.loadImages()
          }
        })
      })
    },

    addCategory() {
      axios.post('/api/category/add', this.newCategory).then(res => {
        if (res.data.code === 200) {
          this.$message.success('添加成功')
          this.showAddCategory = false
          this.newCategory = { label: '', name: '', sortOrder: 1, status: 1 }
          this.loadCategories()
        }
      })
    },

    deleteCategory(id) {
      this.$confirm('确定删除这个分类吗？', '提示').then(() => {
        axios.delete(`/api/category/${id}`).then(res => {
          if (res.data.code === 200) {
            this.$message.success('删除成功')
            this.loadCategories()
          }
        })
      })
    },

    loadStatistics() {
      axios.get('/api/image/statistics').then(res => {
        const data = res.data.data || {}
        const chart = echarts.init(document.getElementById('categoryChart'))
        chart.setOption({
          tooltip: { trigger: 'item' },
          legend: { top: '5%', left: 'center' },
          series: [{
            name: '影像数量',
            type: 'pie',
            radius: ['40%', '70%'],
            data: Object.entries(data).map(([name, value]) => ({ name, value }))
          }]
        })
      })

      axios.get('/api/image/hot-tags').then(res => {
        const tags = res.data.data || []
        const chart = echarts.init(document.getElementById('tagChart'))
        chart.setOption({
          tooltip: { trigger: 'axis' },
          xAxis: { type: 'category', data: tags.map(t => t.name) },
          yAxis: { type: 'value' },
          series: [{
            data: tags.map(t => t.count),
            type: 'bar'
          }]
        })
      })
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app {
  height: 100vh;
}

.sidebar {
  background-color: #304156;
}

.logo {
  height: 60px;
  line-height: 60px;
  text-align: center;
  color: white;
  border-bottom: 1px solid #1f2d3d;
}

.header {
  background: #409EFF;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.user-name {
  cursor: pointer;
}

.main-content {
  background-color: #f0f2f6;
  padding: 20px;
}

.upload-area {
  text-align: center;
  margin: 20px 0;
}

.upload-icon {
  font-size: 67px;
  color: #c0c4cc;
  margin: 40px 0 16px;
}

.upload-text {
  font-size: 14px;
  color: #606266;
}

.upload-hint {
  font-size: 12px;
  color: #909399;
  margin-top: 8px;
}

.image-card {
  cursor: pointer;
  transition: transform 0.3s;
}

.image-card:hover {
  transform: translateY(-5px);
}

.image {
  width: 100%;
  height: 150px;
  object-fit: cover;
}

.image-info {
  padding: 10px;
}

.image-name {
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 8px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.image-tags {
  margin-bottom: 8px;
}

.image-stats {
  display: flex;
  gap: 15px;
  font-size: 12px;
  color: #909399;
  margin-bottom: 10px;
}

.image-actions {
  display: flex;
  gap: 10px;
}

.search-bar {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.hot-tags {
  margin-bottom: 20px;
  padding: 10px;
  background: #f5f7fa;
  border-radius: 4px;
}

.tag-title {
  font-size: 14px;
  color: #606266;
  margin-right: 10px;
}
</style>

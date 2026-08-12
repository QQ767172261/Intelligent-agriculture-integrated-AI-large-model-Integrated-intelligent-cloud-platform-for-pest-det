智慧化农业+融合AI大模型
基于YOLO+AI+DeepSeek的病虫害检测与环境监测一体化智能云平台。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eb31124840ac49db922e7d28cf5d1fba.png)

【可识别作物类型9种】识别 玉米、小麦、水稻、番茄、马铃薯、草莓、番茄、苹果、棉花，均有训练权重文件。

【功能】首页展示，数据大屏，智能温室环境检测，根据环境数据获取实时建议，病虫害数据库，图片检测（真实AI建议），视频检测，摄像头检测，农资管理，用户管理，智能AI助手。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b7439cfc171643b58fe0a953bb70616f.png)

【技术栈】使用YOLOv11、AI智能问答、Pytorch、SpringBoot、MyBatis-Plus、Vue3、Echarts、Ts、element-plus、Flask、Axios、MySQL等技术。 系统还支持分用户管理。分为管理员和普通用户，管理员可查看所有记录，并管理用户。普通用户只可查看自己的记录。 界面简洁、美观。支持主题色修改、布局样式修改、组件大小修改等。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a549ea0211dc44baaf7f831ee8ebc390.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/19f9011ba76d4346be349c65cb86f0d6.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f2a039e08c6040b8a53421371c08d7c9.png)
# 🌾 智慧农业 + AI大模型：基于 YOLO + DeepSeek 的病虫害检测与环境监测一体化智能云平台（完整项目）

> ✅ **技术栈**：YOLOv11、DeepSeek AI、PyTorch、SpringBoot、Vue3、Echarts、MySQL、Flask、Axios、MyBatis-Plus、Element Plus  
> ✅ **功能全面**：作物识别、病虫害检测、环境监控、AI助手、农资管理、用户权限控制  
> ✅ **支持9种作物**：玉米、小麦、水稻、番茄、马铃薯、草莓、苹果、棉花、辣椒  
> ✅ **AI智能建议**：结合 DeepSeek 大模型生成专业农事建议  
> ✅ **前后端分离架构**：SpringBoot 后端 + Vue3 前端，部署灵活  
> ✅ **数据可视化大屏**：Echarts 实时展示温室环境与作物状态  

---

## 📁 一、项目结构

```
smart_agriculture_platform/
├── backend/                    # Java 后端（SpringBoot）
│   ├── src/main/java/com/smartagri/
│   │   ├── controller/         # 接口控制器
│   │   ├── service/            # 业务逻辑
│   │   ├── mapper/             # MyBatis 映射
│   │   ├── entity/             # 实体类
│   │   └── utils/              # 工具类（如 AI 调用）
│   └── resources/
│       ├── application.yml     # 配置文件
│       └── static/models/      # 存放 YOLO 模型权重文件
├── frontend/                   # Vue3 前端
│   ├── src/
│   │   ├── views/              # 页面组件
│   │   ├── api/                # Axios 请求封装
│   │   ├── components/         # 自定义组件
│   │   └── assets/             # 图标、背景图等
│   └── public/
│       └── index.html
├── ai_model/                   # AI 模型服务（Flask）
│   ├── app.py                  # Flask 启动文件
│   └── models/
│       ├── yolov11_crop.pt     # 作物分类模型
│       └── yolov11_pest.pt     # 病虫害检测模型
├── data/                       # 数据集与标注
│   ├── crops_dataset/          # 9种作物图像数据集
│   └── pests_dataset/          # 病虫害图像数据集
├── docs/                       # 使用文档与部署说明
└── README.md
```

---

## 🛠️ 二、核心技术解析

### 🔹 1. **YOLOv11 模型训练与部署**
> 支持多任务学习：作物识别 + 病虫害检测

#### 训练流程（简要）：
```bash
# 使用 Ultralytics 训练 YOLOv11
yolo train model=yolov11n.pt \
    data=datasets/crops.yaml \
    epochs=50 \
    imgsz=640 \
    batch=16 \
    name=crop_detection
```

#### 模型输出格式：
```json
{
  "boxes": [[x1, y1, x2, y2]],
  "class_ids": [0, 1],
  "confidences": [0.98, 0.87],
  "class_names": ["corn", "leaf_spot"]
}
```

---

### 🔹 2. **AI智能问答模块（DeepSeek 大模型集成）**

#### 后端调用示例（Java + SpringBoot）：

```java
// utils/AIHelper.java
public class AIHelper {
    private static final String API_URL = "https://api.deepseek.com/v1/chat/completions";
    private static final String API_KEY = "your_deepseek_api_key";

    public static String getAgriculturalAdvice(String context) {
        try {
            // 构造请求体
            Map<String, Object> requestBody = new HashMap<>();
            requestBody.put("model", "deepseek-chat");
            requestBody.put("messages", Arrays.asList(
                new HashMap<String, String>() {{
                    put("role", "system");
                    put("content", "你是一个专业的农业专家，擅长提供病虫害防治和种植建议。");
                }},
                new HashMap<String, String>() {{
                    put("role", "user");
                    put("content", context);
                }}
            ));

            // 发送 POST 请求
            String response = sendPostRequest(API_URL, requestBody, API_KEY);
            return extractResponse(response);
        } catch (Exception e) {
            return "AI服务暂时不可用，请稍后重试。";
        }
    }

    private static String sendPostRequest(String url, Object body, String apiKey) throws Exception {
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Authorization", "Bearer " + apiKey)
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(new ObjectMapper().writeValueAsString(body)))
            .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        return response.body();
    }

    private static String extractResponse(String jsonResponse) {
        try {
            JsonNode node = new ObjectMapper().readTree(jsonResponse);
            return node.get("choices").get(0).get("message").get("content").asText();
        } catch (Exception e) {
            return "解析失败";
        }
    }
}
```

---

### 🔹 3. **前端界面（Vue3 + Element Plus）**

#### 登录页 `Login.vue` 示例：

```vue
<template>
  <div class="login-container">
    <img src="@/assets/bg.jpg" alt="Background" class="bg-image" />
    <div class="login-box">
      <h2>智农未来 慧眼识害</h2>
      <p>基于YOLO+AI的农作物病虫害检测与环境监测一体化智能云平台</p>
      <el-form :model="form" :rules="rules" ref="formRef">
        <el-form-item label="用户名" prop="username">
          <el-input v-model="form.username" placeholder="请输入用户名" prefix-icon="User" />
        </el-form-item>
        <el-form-item label="密码" prop="password">
          <el-input v-model="form.password" type="password" placeholder="请输入密码" prefix-icon="Lock" />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleLogin">登录</el-button>
          <el-button @click="register">注册账号</el-button>
          <el-button @click="forgetPassword">忘记密码</el-button>
        </el-form-item>
      </el-form>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        username: '',
        password: ''
      },
      rules: {
        username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
        password: [{ required: true, message: '请输入密码', trigger: 'blur' }]
      }
    }
  },
  methods: {
    handleLogin() {
      this.$refs.formRef.validate(valid => {
        if (valid) {
          this.$axios.post('/api/login', this.form)
            .then(res => {
              if (res.data.code === 200) {
                localStorage.setItem('token', res.data.token)
                this.$router.push('/home')
              }
            })
        }
      })
    }
  }
}
</script>

<style scoped>
.login-container {
  position: relative;
  width: 100%;
  height: 100vh;
  background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), url('@/assets/bg.jpg') no-repeat center center;
  background-size: cover;
}

.bg-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}

.login-box {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  padding: 40px;
  border-radius: 10px;
  box-shadow: 0 0 20px rgba(0,0,0,0.1);
  width: 400px;
  text-align: center;
}

.login-box h2 {
  color: #409eff;
  margin-bottom: 10px;
}
</style>
```

---

### 🔹 4. **数据大屏页面（Echarts 可视化）**

#### 温室环境监测大屏 `Dashboard.vue` 示例：

```vue
<template>
  <div class="dashboard">
    <div class="title">智能温室可视化大屏</div>
    <div class="content">
      <!-- 温室3D模型 -->
      <div class="greenhouse-model">
        <img src="@/assets/greenhouse.png" alt="温室" style="width:100%;height:auto;" />
      </div>

      <!-- 左侧数据区 -->
      <div class="data-section">
        <div class="card">
          <h3>土壤数据</h3>
          <p>10cm温度: {{ soilTemp }}°C</p>
          <p>湿度: {{ soilHumidity }}%</p>
          <p>含水量: {{ soilMoisture }}%</p>
        </div>
        <div class="card">
          <h3>气候数据</h3>
          <p>温度: {{ airTemp }}°C</p>
          <p>湿度: {{ airHumidity }}%</p>
          <p>风速: {{ windSpeed }}m/s</p>
        </div>
      </div>

      <!-- 右侧硬件设备 -->
      <div class="device-panel">
        <h3>硬件设备展示</h3>
        <div class="device-icons">
          <i class="icon">🌞</i>
          <i class="icon">💧</i>
          <i class="icon">🍃</i>
          <i class="icon">⚡</i>
        </div>
        <div class="stats">
          <p><strong>灌溉压力:</strong> {{ pressure }} MPa</p>
          <p><strong>水泵流量:</strong> {{ flow }} m³/h</p>
        </div>
      </div>

      <!-- 底部建议区 -->
      <div class="advice-panel">
        <h3>专家建议</h3>
        <p>{{ expertAdvice }}</p>
      </div>
    </div>
  </div>
</template>

<script>
import { onMounted, ref } from 'vue'
import axios from 'axios'

export default {
  setup() {
    const soilTemp = ref(25)
    const soilHumidity = ref(60)
    const soilMoisture = ref(22.8)
    const airTemp = ref(19)
    const airHumidity = ref(52)
    const windSpeed = ref(2)
    const pressure = ref(0.29)
    const flow = ref(1.15)
    const expertAdvice = ref("当前环境适宜生长，建议保持现有灌溉频率。")

    onMounted(async () => {
      const res = await axios.get('/api/environment')
      console.log(res.data)
    })

    return {
      soilTemp,
      soilHumidity,
      soilMoisture,
      airTemp,
      airHumidity,
      windSpeed,
      pressure,
      flow,
      expertAdvice
    }
  }
}
</script>

<style scoped>
.dashboard {
  padding: 20px;
  background-color: #000;
  color: #fff;
}

.title {
  text-align: center;
  font-size: 2rem;
  color: #00ffcc;
  margin-bottom: 20px;
}

.content {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
}

.greenhouse-model {
  grid-column: span 3;
  text-align: center;
}

.card {
  background: rgba(0, 128, 128, 0.8);
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 10px;
}

.device-panel {
  background: rgba(0, 100, 100, 0.8);
  padding: 15px;
  border-radius: 8px;
}

.device-icons {
  display: flex;
  justify-content: space-around;
  font-size: 2rem;
  margin: 10px 0;
}

.advice-panel {
  background: rgba(0, 150, 150, 0.8);
  padding: 15px;
  border-radius: 8px;
  font-style: italic;
}
</style>
```

---

## 🚀 三、核心功能详解

| 功能 | 描述 |
|------|------|
| **首页展示** | 展示系统公告、常用应用、天气预报、温室信息等 |
| **数据大屏** | Echarts 实时可视化温室环境参数与作物状态 |
| **智能温室监测** | 采集温湿度、光照、CO₂、土壤墒情等数据 |
| **AI智能助手** | 结合 DeepSeek 提供病虫害防治建议 |
| **图片/视频检测** | 支持上传图片或视频进行病虫害识别 |
| **摄像头实时检测** | 连接 IP 摄像头实现动态监控 |
| **农资管理** | 农药、化肥、种子等库存管理 |
| **用户管理** | 分管理员和普通用户，权限隔离 |

---

## 🔐 四、用户权限设计

### 数据库表结构（MySQL）

```sql
-- 用户表
CREATE TABLE user (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin', 'user') DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 检测记录表
CREATE TABLE detection_record (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    image_path VARCHAR(255),
    result_json TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES user(id)
);
```

---

## 📦 五、部署方案

### 1. 后端启动（SpringBoot）

```bash
mvn spring-boot:run
```

### 2. 前端构建

```bash
npm run build
```

### 3. AI模型服务（Flask）

```bash
python ai_model/app.py
```

### 4. Nginx 配置（反向代理）

```nginx
server {
    listen 80;
    server_name smart-agri.com;

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location / {
        root /path/to/frontend/dist;
        try_files $uri $uri/ /index.html;
    }
}
```

---



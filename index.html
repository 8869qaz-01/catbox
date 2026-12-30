<!DOCTYPE html>
<html lang="zh-CN">
<head>
 <meta charset="UTF-8" />
 <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
 <title>栖喵随行箱 - 智能交互控制</title>
 <!-- 引入 MQTT.js -->
 <script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
 <style>
   :root {
     --bg-pink: #fff5f7;
     --card-bg: #ffffff;
     --primary: #f697a8;
     --primary-dark: #e87b90;
     --mint: #89d5cd;
     --text-main: #4a3f42;
     --text-sub: #9e8f93;
     --danger: #ff5b57;
     --safe: #55c57a;
     --shadow: 0 8px 24px rgba(246, 151, 168, 0.14);
   }
 
   * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
 
   body {
     font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", Arial, sans-serif;
     background: #f0e6e8;
     display: flex;
     justify-content: center;
     align-items: center;
     min-height: 100vh;
     color: var(--text-main);
   }
 
   /* 模拟浅色手机外壳 */
   .phone-frame {
     width: 100%;
     max-width: 414px;
     height: 100vh;
     max-height: 844px;
     background: linear-gradient(180deg, #fff0f3 0%, #fff9fa 45%, #f7fbfb 100%);
     position: relative;
     overflow: hidden;
     display: flex;
     flex-direction: column;
     box-shadow: 0 20px 50px rgba(0, 0, 0, 0.08);
   }
 
   @media (min-width: 450px) {
     .phone-frame {
       border-radius: 40px;
       border: 8px solid #f4f1f2;
       height: 820px;
     }
   }
 
   /* 背景猫爪装饰 */
   .paw-bg {
     position: absolute;
     font-size: 64px;
     opacity: 0.07;
     pointer-events: none;
     user-select: none;
   }
 
   /* 页面切换 */
   .page {
     display: none;
     flex-direction: column;
     flex: 1;
     overflow-y: auto;
     padding: 20px 18px 86px;
     position: relative;
     z-index: 1;
   }
   .page.active { display: flex; }
 
   /* 顶部标题栏 */
   .header {
     display: flex;
     justify-content: space-between;
     align-items: center;
     margin-bottom: 16px;
   }
   .header-title h1 { font-size: 20px; font-weight: 700; color: var(--primary-dark); }
   .header-title p { font-size: 11px; color: var(--text-sub); margin-top: 2px; }
 
   .status-pill {
     display: flex;
     align-items: center;
     gap: 6px;
     background: rgba(255,255,255,0.9);
     padding: 6px 12px;
     border-radius: 20px;
     font-size: 11px;
     font-weight: 600;
     box-shadow: 0 2px 10px rgba(0,0,0,0.04);
   }
   .dot { width: 8px; height: 8px; border-radius: 50%; background: #ccc; }
   .dot.online { background: var(--safe); box-shadow: 0 0 6px var(--safe); }
   .dot.offline { background: var(--danger); }
 
   /* 登录页 */
   #page-login {
     justify-content: center;
     align-items: center;
     text-align: center;
     padding-bottom: 40px;
   }
   .logo-paw { font-size: 38px; margin-bottom: 8px; }
   .login-title { font-size: 30px; font-weight: 800; color: var(--primary-dark); letter-spacing: 2px; }
   .login-sub { font-size: 13px; color: var(--text-sub); margin: 8px 0 28px; }
   .carrier-illust {
     width: 210px;
     height: 180px;
     margin: 0 auto 34px;
     border-radius: 36px;
     background: linear-gradient(145deg, #fffdf9, #f7efe8);
     border: 6px solid #fff;
     box-shadow: 0 18px 36px rgba(232,123,144,0.18);
     display: flex;
     flex-direction: column;
     align-items: center;
     justify-content: center;
     position: relative;
   }
   .carrier-ear-l, .carrier-ear-r {
     position: absolute;
     top: -20px;
     width: 48px;
     height: 44px;
     background: #fffdf9;
     border-radius: 24px 24px 0 0;
   }
   .carrier-ear-l { left: 22px; transform: rotate(-14deg); }
   .carrier-ear-r { right: 22px; transform: rotate(14deg); }
   .carrier-window {
     width: 112px;
     height: 92px;
     border-radius: 22px;
     border: 5px solid #f7c6d0;
     background: linear-gradient(180deg, #e5e8ec, #d4d8df);
     display: flex;
     align-items: center;
     justify-content: center;
     font-size: 42px;
   }
   .carrier-tray {
     width: 132px;
     height: 18px;
     border-radius: 8px;
     background: var(--mint);
     margin-top: 12px;
   }
 
   .btn-primary {
     width: 82%;
     padding: 15px 0;
     border: none;
     border-radius: 30px;
     background: linear-gradient(135deg, #ffa7b7, #f4879c);
     color: #fff;
     font-size: 16px;
     font-weight: 700;
     cursor: pointer;
     box-shadow: 0 10px 22px rgba(244, 135, 156, 0.35);
     transition: transform 0.15s;
   }
   .btn-primary:active { transform: scale(0.97); }
   .btn-link {
     margin-top: 16px;
     background: none;
     border: none;
     color: var(--text-sub);
     font-size: 13px;
     text-decoration: underline;
     cursor: pointer;
   }
 
   /* 宠物档案页 */
   .avatar-wrap {
     display: flex;
     flex-direction: column;
     align-items: center;
     margin: 6px 0 18px;
   }
   .avatar-circle {
     width: 92px;
     height: 92px;
     border-radius: 50%;
     border: 2px dashed var(--primary);
     background: #fff0f3;
     display: flex;
     align-items: center;
     justify-content: center;
     font-size: 44px;
   }
   .form-card {
     background: var(--card-bg);
     border-radius: 18px;
     padding: 12px 16px;
     margin-bottom: 12px;
     box-shadow: var(--shadow);
   }
   .form-card label {
     display: block;
     font-size: 12px;
     color: var(--text-sub);
     margin-bottom: 6px;
     font-weight: 600;
   }
   .form-card input, .form-card select {
     width: 100%;
     border: none;
     outline: none;
     font-size: 15px;
     color: var(--text-main);
     background: transparent;
   }
   .gender-group { display: flex; gap: 10px; }
   .gender-btn {
     flex: 1;
     padding: 8px;
     border-radius: 12px;
     border: 1px solid #f0e2e5;
     background: #fff9fa;
     font-size: 13px;
     cursor: pointer;
     color: var(--text-main);
   }
   .gender-btn.active {
     background: #ffe3e9;
     border-color: var(--primary);
     color: var(--primary-dark);
     font-weight: 700;
   }
 
   /* 通用卡片 */
   .card {
     background: var(--card-bg);
     border-radius: 22px;
     padding: 16px;
     margin-bottom: 14px;
     box-shadow: var(--shadow);
   }
 
   /* 温湿度双卡 */
   .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 14px; }
   .stat-card {
     background: var(--card-bg);
     border-radius: 20px;
     padding: 14px;
     box-shadow: var(--shadow);
     display: flex;
     flex-direction: column;
     gap: 4px;
   }
   .stat-label { font-size: 12px; color: var(--text-sub); }
   .stat-val { font-size: 26px; font-weight: 800; color: var(--text-main); }
   .stat-badge { font-size: 11px; color: var(--safe); font-weight: 600; }
 
   /* 风扇控制区 */
   .card-head {
     display: flex;
     justify-content: space-between;
     align-items: center;
     margin-bottom: 12px;
   }
   .card-title { font-size: 15px; font-weight: 700; display: flex; align-items: center; gap: 6px; }
   .mode-switch {
     display: flex;
     background: #f6eff1;
     border-radius: 20px;
     padding: 4px;
     margin-bottom: 16px;
   }
   .mode-btn {
     flex: 1;
     border: none;
     background: transparent;
     padding: 8px 0;
     border-radius: 16px;
     font-size: 13px;
     font-weight: 600;
     color: var(--text-sub);
     cursor: pointer;
     transition: all 0.2s;
   }
   .mode-btn.active {
     background: linear-gradient(135deg, #ffa7b7, #f4879c);
     color: #fff;
     box-shadow: 0 4px 10px rgba(244, 135, 156, 0.35);
   }
 
   /* 圆弧风速显示 */
   .fan-gauge {
     display: flex;
     flex-direction: column;
     align-items: center;
     margin: 6px 0 14px;
   }
   .fan-circle {
     width: 116px;
     height: 116px;
     border-radius: 50%;
     border: 9px solid #fde6ea;
     border-top-color: var(--primary);
     border-right-color: var(--primary);
     display: flex;
     flex-direction: column;
     align-items: center;
     justify-content: center;
     margin-bottom: 8px;
     position: relative;
   }
   .fan-icon {
     font-size: 38px;
     display: inline-block;
     transition: transform 0.2s;
   }
   @keyframes spin {
     from { transform: rotate(0deg); }
     to { transform: rotate(360deg); }
   }
   .fan-rpm { font-size: 15px; font-weight: 800; color: var(--primary-dark); }
   .fan-pct { font-size: 12px; color: var(--text-sub); }
 
   /* 滑块 */
   .slider-wrap { display: flex; align-items: center; gap: 10px; margin-top: 8px; }
   .slider-wrap input[type=range] {
     flex: 1;
     accent-color: var(--primary-dark);
     height: 6px;
     cursor: pointer;
   }
   .slider-wrap input:disabled { opacity: 0.45; cursor: not-allowed; }
   .slider-num { font-size: 13px; font-weight: 700; width: 38px; text-align: right; color: var(--primary-dark); }
 
   /* 颠簸警告卡片 */
   .bump-card {
     border-radius: 22px;
     padding: 16px;
     margin-bottom: 14px;
     box-shadow: var(--shadow);
     background: #ffffff;
     border: 2px solid transparent;
     transition: all 0.25s;
   }
   .bump-card.alert {
     background: #fff0f0;
     border-color: var(--danger);
     animation: pulse 0.9s infinite alternate;
   }
   @keyframes pulse {
     from { box-shadow: 0 0 0 rgba(255, 91, 87, 0.2); }
     to { box-shadow: 0 0 18px rgba(255, 91, 87, 0.45); }
   }
   .bump-title { font-size: 16px; font-weight: 800; display: flex; align-items: center; gap: 8px; }
   .bump-card.alert .bump-title { color: var(--danger); }
   .bump-desc { font-size: 12px; color: var(--text-sub); margin-top: 6px; line-height: 1.5; }
 
   /* 底部导航栏 */
   .tab-bar {
     position: absolute;
     bottom: 0;
     left: 0;
     right: 0;
     height: 68px;
     background: rgba(255, 255, 255, 0.94);
     backdrop-filter: blur(8px);
     display: none;
     justify-content: space-around;
     align-items: center;
     border-top: 1px solid #f5e6e9;
     z-index: 10;
   }
   .tab-bar.show { display: flex; }
   .tab-item {
     display: flex;
     flex-direction: column;
     align-items: center;
     gap: 3px;
     font-size: 11px;
     color: var(--text-sub);
     cursor: pointer;
   }
   .tab-item.active { color: var(--primary-dark); font-weight: 700; }
   .tab-item span { font-size: 20px; }
 </style>
</head>
<body>
 
<div class="phone-frame">
 <div class="paw-bg" style="top:18%; left:-14px;">🐾</div>
 <div class="paw-bg" style="top:38%; right:-10px;">🐾</div>
 
 <!-- 1. 登录页 -->
 <div id="page-login" class="page active">
   <div class="logo-paw">🐾</div>
   <div class="login-title">栖喵随行箱</div>
   <div class="login-sub">智能守护 · 安心出行</div>
 
   <div class="carrier-illust">
     <div class="carrier-ear-l"></div>
     <div class="carrier-ear-r"></div>
     <div class="carrier-window">🐱</div>
     <div class="carrier-tray"></div>
   </div>
 
   <button class="btn-primary" onclick="goPage('page-profile')">登录开启</button>
   <button class="btn-link" onclick="goPage('page-home')">暂不登录，直接进入</button>
 </div>
 
 <!-- 2. 填写宠物资料页 -->
 <div id="page-profile" class="page">
   <div class="header">
     <div class="header-title">
       <h1>填写宠物资料</h1>
       <p>为爱宠建立专属档案</p>
     </div>
     <div class="status-pill" onclick="goPage('page-home')" style="cursor:pointer;">跳过 ›</div>
   </div>
 
   <div class="avatar-wrap">
     <div class="avatar-circle">🐱</div>
   </div>
 
   <div class="form-card">
     <label>宠物姓名</label>
     <input id="pet-name" type="text" placeholder="请输入宠物名字，如：布丁" value="布丁" />
   </div>
 
   <div class="form-card">
     <label>宠物年龄</label>
     <input id="pet-age" type="text" placeholder="请输入年龄，如：1岁半" value="2岁" />
   </div>
 
   <div class="form-card">
     <label>宠物性别</label>
     <div class="gender-group">
       <button class="gender-btn active" onclick="selectGender(this, '公（男孩）')">公（男孩）</button>
       <button class="gender-btn" onclick="selectGender(this, '母（女孩）')">母（女孩）</button>
     </div>
   </div>
 
   <div class="form-card">
     <label>宠物品种</label>
     <select id="pet-breed">
       <option>布偶猫</option>
       <option>英国短毛猫</option>
       <option>美国短毛猫</option>
       <option>中华田园猫</option>
       <option>其他</option>
     </select>
   </div>
 
   <button class="btn-primary" style="width:100%; margin-top:10px;" onclick="saveProfile()">确定并进入首页 →</button>
 </div>
 
 <!-- 3. 首页：实时监控与控制（真连 MQTT） -->
 <div id="page-home" class="page">
   <div class="header">
     <div class="header-title">
       <h1 id="home-pet-title">栖喵随行箱</h1>
       <p>智能守护 · 安心出行</p>
     </div>
     <div class="status-pill">
       <span class="dot offline" id="mqtt-dot"></span>
       <span id="mqtt-text">连接中...</span>
     </div>
   </div>
 
   <!-- 温湿度双卡 -->
   <div class="grid-2">
     <div class="stat-card">
       <div class="stat-label">🌡️ 当前温度</div>
       <div class="stat-val" id="val-temp">--.-°C</div>
       <div class="stat-badge" id="temp-tip">等待设备数据</div>
     </div>
     <div class="stat-card">
       <div class="stat-label">💧 当前湿度</div>
       <div class="stat-val" id="val-humi">--%</div>
       <div class="stat-badge" style="color:var(--mint);" id="humi-tip">等待设备数据</div>
     </div>
   </div>
 
   <!-- 风扇控制卡 -->
   <div class="card">
     <div class="card-head">
       <div class="card-title">🌀 风扇控制</div>
       <span style="font-size:11px; color:var(--text-sub);" id="mode-tip">＞26℃自启（无回差）</span>
     </div>
 
     <div class="mode-switch">
       <button class="mode-btn active" id="btn-auto" onclick="setMode('auto')">自动模式</button>
       <button class="mode-btn" id="btn-manual" onclick="setMode('manual')">手动模式</button>
     </div>
 
     <div class="fan-gauge">
       <div class="fan-circle">
         <div class="fan-icon" id="fan-icon">❋</div>
       </div>
       <div class="fan-rpm" id="val-rpm">0 RPM</div>
       <div class="fan-pct" id="val-pct">估算占空比：0%</div>
     </div>
 
     <div class="slider-wrap">
       <span style="font-size:12px; color:var(--text-sub);">风速调节</span>
       <input type="range" id="fan-slider" min="0" max="100" value="0" disabled oninput="onSliderInput(this.value)" onchange="onSliderChange(this.value)" />
       <span class="slider-num" id="slider-val">0%</span>
     </div>
   </div>
 
   <!-- 颠簸检测预警卡 -->
   <div class="bump-card" id="bump-card">
     <div class="bump-title" id="bump-title">✅ 颠簸检测：平稳运行</div>
     <div class="bump-desc" id="bump-desc">三轴加速度传感器实时监测中，偏离基线＞0.5g 将触发预警。</div>
   </div>
 </div>
 
 <!-- 底部导航 -->
 <div class="tab-bar" id="tab-bar">
   <div class="tab-item active" onclick="goPage('page-home')">
     <span>🏠</span>首页
   </div>
   <div class="tab-item" onclick="goPage('page-profile')">
     <span>🐱</span>档案
   </div>
 </div>
</div>
 
<script>
 // MQTT 主题配置（与 ESP32 MicroPython 代码完全一致）
 const MQTT_URL = 'wss://broker.emqx.io:8084/mqtt';
 const TOPIC_TEMP  = 'petbox/temperature';
 const TOPIC_HUMI  = 'petbox/humidity';
 const TOPIC_FAN   = 'petbox/fan_report';
 const TOPIC_MODE  = 'petbox/mode';
 const TOPIC_SPEED = 'petbox/fan_speed';
 const TOPIC_BUMP  = 'petbox/bump';
 const TOPIC_ALERT = 'petbox/alert';
 
 let client = null;
 let currentMode = 'auto';
 let petGender = '公（男孩）';
 
 function goPage(pageId) {
   document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
   document.getElementById(pageId).classList.add('active');
   const tabBar = document.getElementById('tab-bar');
   if (pageId === 'page-home' || pageId === 'page-profile') {
     tabBar.classList.add('show');
   } else {
     tabBar.classList.remove('show');
   }
   const items = tabBar.querySelectorAll('.tab-item');
   items[0].classList.toggle('active', pageId === 'page-home');
   items[1].classList.toggle('active', pageId === 'page-profile');
 }
 
 function selectGender(btn, val) {
   document.querySelectorAll('.gender-btn').forEach(b => b.classList.remove('active'));
   btn.classList.add('active');
   petGender = val;
 }
 
 function saveProfile() {
   const name = document.getElementById('pet-name').value.trim() || '爱宠';
   document.getElementById('home-pet-title').textContent = name + '的随行箱';
   goPage('page-home');
 }
 
 // 更新风扇图标转速动画
 function updateFanUI(rpm) {
   rpm = parseInt(rpm, 10) || 0;
   const pct = Math.round((rpm / 3000) * 100);
   document.getElementById('val-rpm').textContent = rpm + ' RPM';
   document.getElementById('val-pct').textContent = '估算占空比：' + pct + '%';
 
   const icon = document.getElementById('fan-icon');
   if (rpm > 0) {
     const dur = Math.max(0.25, 1.8 - (pct / 100) * 1.45);
     icon.style.animation = `spin ${dur}s linear infinite`;
   } else {
     icon.style.animation = 'none';
   }
 }
 
 // 切换模式
 function setMode(mode, publish = true) {
   currentMode = mode;
   document.getElementById('btn-auto').classList.toggle('active', mode === 'auto');
   document.getElementById('btn-manual').classList.toggle('active', mode === 'manual');
 
   const slider = document.getElementById('fan-slider');
   const modeTip = document.getElementById('mode-tip');
   if (mode === 'auto') {
     slider.disabled = true;
     modeTip.textContent = '＞26℃自启（无回差）';
   } else {
     slider.disabled = false;
     modeTip.textContent = '手动滑块控制风速';
   }
 
   if (publish && client && client.connected) {
     client.publish(TOPIC_MODE, mode);
   }
 }
 
 function onSliderInput(val) {
   document.getElementById('slider-val').textContent = val + '%';
 }
 
 function onSliderChange(val) {
   if (client && client.connected && currentMode === 'manual') {
     client.publish(TOPIC_SPEED, String(val));
   }
 }
 
 // 连接 MQTT
 function initMQTT() {
   const dot = document.getElementById('mqtt-dot');
   const txt = document.getElementById('mqtt-text');
   const clientId = 'petbox-web-' + Math.random().toString(16).slice(2, 10);
 
   client = mqtt.connect(MQTT_URL, {
     clientId,
     clean: true,
     reconnectPeriod: 3000
   });
 
   client.on('connect', () => {
     dot.className = 'dot online';
     txt.textContent = '设备已连接';
     client.subscribe([TOPIC_TEMP, TOPIC_HUMI, TOPIC_FAN, TOPIC_MODE, TOPIC_BUMP, TOPIC_ALERT]);
   });
 
   client.on('offline', () => {
     dot.className = 'dot offline';
     txt.textContent = '已断开';
   });
 
   client.on('error', () => {
     dot.className = 'dot offline';
     txt.textContent = '连接失败';
   });
 
   client.on('message', (topic, payload) => {
     const msg = payload.toString().trim();
 
     if (topic === TOPIC_TEMP) {
       const t = parseFloat(msg);
       document.getElementById('val-temp').textContent = isNaN(t) ? msg : t.toFixed(1) + '°C';
       const tip = document.getElementById('temp-tip');
       if (!isNaN(t) && t > 26) {
         tip.textContent = '高于26℃，风扇应开启';
         tip.style.color = '#e87b90';
       } else {
         tip.textContent = '● 温度正常';
         tip.style.color = '#55c57a';
       }
     } else if (topic === TOPIC_HUMI) {
       document.getElementById('val-humi').textContent = msg + '%';
       document.getElementById('humi-tip').textContent = '● 实时同步';
     } else if (topic === TOPIC_FAN) {
       updateFanUI(msg);
     } else if (topic === TOPIC_MODE) {
       if (msg.toLowerCase().includes('auto')) setMode('auto', false);
       else if (msg.toLowerCase().includes('manual')) setMode('manual', false);
     } else if (topic === TOPIC_BUMP) {
       const card = document.getElementById('bump-card');
       const title = document.getElementById('bump-title');
       if (msg === '1') {
         card.classList.add('alert');
         title.textContent = '⚠️ 检测到颠簸！';
       } else {
         card.classList.remove('alert');
         title.textContent = '✅ 颠簸检测：平稳运行';
       }
     } else if (topic === TOPIC_ALERT) {
       document.getElementById('bump-desc').textContent = msg;
     }
   });
 }
 
 initMQTT();
</script>
 
</body>
</html>

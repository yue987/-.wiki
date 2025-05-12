Welcome to the - wiki!<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>AI创意LOGO生成器</title>
    <style>
        /* 响应式布局 */
        .design-panel {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 20px;
            padding: 20px;
        }
 
        /* 参数控制区 */
        .controls {
            background: #f5f5f5;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
 
        /* 实时预览区 */
        #logo-preview {
            min-height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: white;
            border: 2px dashed #ddd;
        }
 
        /* 动态参数调节 */
        .param-slider {
            display: flex;
            margin: 15px 0;
            align-items: center;
        }
        .param-slider label {
            width: 80px;
        }
    </style>
</head>
<body>
    <div class="design-panel">
        <!-- 参数控制区 -->
        <div class="controls">
            <h2>LOGO参数设置</h2>
            
            <div class="input-group">
                <label>品牌名称：</label>
                <input type="text" id="brandName" placeholder="输入品牌名称">
            </div>
 
            <div class="param-slider">
                <label>图标尺寸：</label>
                <input type="range" id="iconSize" min="50" max="200" value="100">
            </div>
 
            <div class="color-picker">
                <label>主色调：</label>
                <input type="color" id="mainColor" value="#3174f0">
            </div>
 
            <button onclick="generateLogo()">生成LOGO</button>
        </div>
 
        <!-- 实时预览区 -->
        <div id="logo-preview">
            <svg id="logo-svg" width="300" height="300" viewBox="0 0 100 100">
                <!-- 动态生成SVG元素 -->
            </svg>
        </div>
    </div>
 
    <script>
        // 动态生成LOGO的核心逻辑 
        function generateLogo() {
            const brandName = document.getElementById('brandName').value; 
            const iconSize = document.getElementById('iconSize').value; 
            const mainColor = document.getElementById('mainColor').value; 
 
            const svg = document.getElementById('logo-svg'); 
            svg.innerHTML  = `
                <rect x="10" y="10" width="80" height="80" fill="${mainColor}" rx="15"/>
                <text x="50%" y="50%" 
                      text-anchor="middle" 
                      dominant-baseline="middle"
                      font-size="${iconSize/3}px"
                      fill="white">
                    ${brandName}
                </text>
            `;
        }
 
        // 初始化生成 
        generateLogo();
    </script>
</body>
</html>
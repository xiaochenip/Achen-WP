<template>
  <div class="fixed inset-0 flex">    
    <!-- 左侧模板选择区 -->
    <div class="template-area w-64 bg-white p-4 shadow-md overflow-y-auto h-screen">
      <div class="template-list grid grid-cols-2 gap-2">
        <div 
          v-for="template in templates" 
          :key="template.id"
          class="template-item relative border-2 rounded-md overflow-hidden cursor-pointer transition-all"
          :class="{ 'active': activeTemplate === template.id }"
          @click="activeTemplate = template.id"
        >
          <img :src="template.thumbnail" alt="模板" class="w-full aspect-[3/4] object-cover">
          <div class="absolute top-0 right-0 w-4 h-4 bg-green-500 rounded-full -mt-1 -mr-1" v-if="activeTemplate === template.id"></div>
        </div>
      </div>
    </div>

    <!-- 中央预览区 -->
    <div class="preview-area flex-1 flex flex-col items-center justify-center overflow-hidden relative p-8">
      <!-- 背景框 -->
      <div 
        ref="backgroundFrame"
        class="relative w-full max-w-[600px] aspect-[3/4] flex items-center justify-center rounded-lg transition-all duration-300 overflow-hidden"
      >
        <!-- 背景层（单独应用模糊） -->
        <div 
          class="absolute inset-0 transition-all duration-300"
          :style="backgroundLayerStyle"
        ></div>
        
        <!-- 内容层（不应用模糊） -->
        <div class="phone-mockup relative z-10">
          <div class="phone-frame relative">
            <!-- 手机屏幕 -->
            <div class="phone-screen absolute top-0 left-0 right-0 bottom-0 flex items-center justify-center overflow-hidden z-5">
              <div class="w-[305px] h-[650px] rounded-[50px] overflow-hidden bg-gradient-to-b from-blue-200 to-green-100 relative">
                <!-- 顶部状态栏 -->
                <div v-if="config.showStatusBar" class="status-bar absolute top-[10px] left-0 right-0 h-8 flex items-center justify-between px-[25px] z-30">
                  <div class="text-white text-xs font-medium">{{ config.time }}</div>
                  <div class="flex items-center gap-2">
                    <!-- 信号图标 -->
                    <img src="/assets/images/icons/xinghao.png" alt="信号" class="w-4 h-4 object-contain">
                    <!-- WiFi图标 -->
                    <img src="/assets/images/icons/wifi.png" alt="WiFi" class="w-4 h-4 object-contain">
                    <!-- 电量图标 -->
                    <img src="/assets/images/icons/dl.png" alt="电量" class="w-4 h-4 object-contain">
                  </div>
                </div>
                <!-- 时间和日期 -->
                <div class="preview-info absolute top-[70px] left-0 right-0 text-center z-20">
                  <div class="text-lg mb-0 text-white/70">{{ config.month }}月{{ config.day }}日 {{ config.week }}</div>
                  <div class="time-display text-[270px] font-light mb-2 -mt-[90px] text-white/70 tracking-tight">{{ config.time }}</div>
                </div>
                <!-- 壁纸 -->
                <img :src="wallpaperUrl" alt="壁纸预览" class="w-full h-full object-cover">
                
                <!-- 底部指示器 -->
                <div class="absolute bottom-4 left-1/2 transform -translate-x-1/2 w-20 h-1 bg-white rounded-full opacity-70"></div>
              </div>
            </div>
            <!-- 样机模板 -->
            <img src="/templates/presets/iPhone iOS 26.webp" alt="iPhone iOS 26" class="w-auto h-[670px] relative z-10">
          </div>
        </div>
        
        <!-- 水印图标 - 在背景框内 -->
        <div 
          v-if="config.showWatermark"
          v-for="(watermark, index) in watermarks" 
          :key="index"
          class="absolute cursor-move"
          :style="{ 
            left: watermark.x + '%', 
            top: watermark.y + '%',
            width: watermark.size + 'px',
            height: watermark.size + 'px',
            zIndex: watermark.zIndex || 30
          }"
          @mousedown="startWatermarkDrag($event, index)"
        >
          <!-- Apple图标 -->
          <svg v-if="watermark.type === 'apple'" class="w-full h-full text-white/80" viewBox="0 0 24 24" fill="currentColor">
            <path d="M18.71 19.5c-.83 1.24-1.71 2.45-3.05 2.47-1.34.03-1.77-.79-3.29-.79-1.53 0-2 .77-3.27.82-1.31.05-2.3-1.32-3.14-2.53C4.25 17 2.94 12.45 4.7 9.39c.87-1.52 2.43-2.48 4.12-2.51 1.28-.02 2.5.87 3.29.87.78 0 2.26-1.07 3.81-.91.65.03 2.47.26 3.64 1.98-.09.06-2.17 1.28-2.15 3.81.03 3.02 2.65 4.03 2.68 4.04-.03.07-.42 1.44-1.38 2.83M13 3.5c.73-.83 1.94-1.46 2.94-1.5.13 1.17-.34 2.35-1.04 3.19-.69.85-1.83 1.51-2.95 1.42-.15-1.15.41-2.35 1.05-3.11z"/>
          </svg>
          <!-- HD图标 -->
          <div v-if="watermark.type === 'hd'" class="w-full h-full flex items-center justify-center bg-black/60 rounded text-white font-bold text-xs">HD</div>
          <!-- 8K+图标 -->
          <div v-if="watermark.type === '8k'" class="w-full h-full flex items-center justify-center bg-black/60 rounded text-white font-bold text-xs">8K+</div>
          <!-- 自定义水印 -->
          <img v-if="watermark.type === 'custom'" :src="watermark.src" class="w-full h-full object-contain">
          <!-- 删除按钮 -->
          <div 
            class="absolute -top-2 -right-2 w-5 h-5 bg-red-500 rounded-full flex items-center justify-center text-white text-xs cursor-pointer opacity-0 hover:opacity-100 transition-opacity"
            @click.stop="removeWatermark(index)"
          >×</div>
        </div>
        
        <!-- 版权说明 -->
        <div 
          v-if="config.showCopyright"
          class="absolute z-20 cursor-move select-none"
          :style="{ 
            left: copyrightPosition.x + 'px', 
            top: copyrightPosition.y + 'px',
            fontSize: config.fontSize + 'px',
            color: config.fontColor
          }"
          @mousedown="startDrag"
        >
          {{ config.copyrightText }}
        </div>
        
      </div>
    </div>

    <!-- 右侧设置区 -->
    <div class="setting-area w-80 bg-white p-4 shadow-md overflow-y-auto h-screen">
        <!-- 顶部按钮 -->
        <div class="flex gap-2 mb-4">
          <button class="px-3 py-1 bg-green-500 text-white rounded-md text-sm">锁屏</button>
          <button class="px-3 py-1 bg-gray-200 text-gray-700 rounded-md text-sm">桌面</button>
          <button class="px-3 py-1 bg-gray-200 text-gray-700 rounded-md text-sm">仅样机</button>
        </div>

        <!-- 壁纸上传 -->
        <div class="mb-6">
          <div class="flex justify-between items-center mb-2">
            <span class="text-sm font-medium">在这里上传您的壁纸</span>
            <label class="inline-flex items-center cursor-pointer gap-2">
              <span class="text-sm text-gray-700">同步</span>
              <input type="checkbox" class="sr-only peer">
              <div class="relative w-9 h-5 bg-gray-200 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-green-300 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-green-500"></div>
            </label>
          </div>
          <button class="w-full py-2 border-2 border-dashed border-gray-300 rounded-md text-sm text-gray-500 flex items-center justify-center gap-2 mb-2" @click="triggerFileInput">
            <span class="text-xl">+</span>
            上传壁纸
          </button>
          <input type="file" ref="fileInput" accept="image/jpeg,image/jpg,image/png,image/gif,image/webp,image/bmp,image/tiff" class="hidden" @change="handleFileUpload" multiple>
          <!-- 上传图片缩略图 -->
          <div v-if="uploadedImages.length > 0" class="mb-2">
            <div class="text-xs text-gray-500 mb-1">已上传 {{ uploadedImages.length }} 张图片</div>
            <div class="max-h-32 overflow-y-auto pr-1">
              <div class="grid grid-cols-4 gap-2">
                <div 
                  v-for="(image, index) in uploadedImages" 
                  :key="index"
                  class="relative border rounded-md overflow-hidden cursor-pointer group"
                  :class="{ 'ring-2 ring-green-500': wallpaperUrl === image }"
                  @click="wallpaperUrl = image"
                >
                  <img :src="image" alt="上传的壁纸" class="w-full h-12 object-cover">
                  <div class="absolute top-0.5 right-0.5 w-4 h-4 bg-red-500 rounded-full flex items-center justify-center text-white text-xs cursor-pointer opacity-0 group-hover:opacity-100 transition-opacity"
                       @click.stop="removeUploadedImage(index)">
                    ×
                  </div>
                  <div v-if="wallpaperUrl === image" class="absolute bottom-0 left-0 right-0 bg-green-500 text-white text-[10px] text-center py-0.5">
                    当前
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="flex gap-2">
            <button class="flex-1 py-1 bg-gray-200 text-gray-700 rounded-md text-sm">同步到设备</button>
            <button class="flex-1 py-1 bg-gray-200 text-gray-700 rounded-md text-sm" @click="clearWallpaper">一键清除</button>
          </div>
        </div>

        <!-- 状态栏设置 -->
        <div class="mb-6">
          <div class="flex justify-between items-center mb-2">
            <span class="text-sm font-medium">状态栏</span>
            <label class="relative inline-flex items-center cursor-pointer">
              <input type="checkbox" class="sr-only peer" v-model="config.showStatusBar">
              <div class="w-9 h-5 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-green-500"></div>
            </label>
          </div>
        </div>

        <!-- 日期时间设置 -->
        <div class="mb-6">
          <div class="flex justify-between items-center mb-2">
            <span class="text-sm font-medium">日期设置</span>
            <select class="text-sm border rounded px-2 py-1">
              <option>中文</option>
              <option>English</option>
            </select>
          </div>
          <div class="grid grid-cols-3 gap-2 mb-2">
            <input type="text" class="text-sm border rounded px-2 py-1" v-model="config.month" placeholder="月份">
            <input type="text" class="text-sm border rounded px-2 py-1" v-model="config.day" placeholder="日期">
            <select class="text-sm border rounded px-2 py-1" v-model="config.week">
              <option value="星期一">星期一</option>
              <option value="星期二">星期二</option>
              <option value="星期三">星期三</option>
              <option value="星期四">星期四</option>
              <option value="星期五">星期五</option>
              <option value="星期六">星期六</option>
              <option value="星期日">星期日</option>
            </select>
          </div>
          <div class="mb-2 relative">
            <span class="text-sm font-medium">时间</span>
            <div class="mt-1 relative">
              <!-- 时间显示（默认显示，点击后弹出选择器） -->
              <div 
                class="flex items-center justify-center py-2 border rounded-md cursor-pointer hover:bg-gray-50"
                @click="showTimePicker = !showTimePicker"
              >
                <span class="text-lg font-medium">{{ config.time }}</span>
              </div>
              <!-- 滚动选择器（悬浮显示） -->
              <div v-if="showTimePicker" class="absolute top-full left-0 right-0 mt-1 bg-white border rounded-md p-2 shadow-lg z-50">
                <div class="flex gap-4 justify-center mb-2">
                  <!-- 小时选择 -->
                  <div class="w-16 h-32 overflow-hidden">
                    <div class="flex flex-col items-center py-2 space-y-1 overflow-y-auto max-h-32">
                      <div 
                        v-for="h in 24" 
                        :key="h-1" 
                        class="w-full text-center py-1 cursor-pointer rounded"
                        :class="{ 'bg-green-500 text-white': hour === (h-1).toString().padStart(2, '0') }"
                        @click="hour = (h-1).toString().padStart(2, '0'); updateTime()"
                      >
                        {{ (h-1).toString().padStart(2, '0') }}
                      </div>
                    </div>
                  </div>
                  <!-- 分钟选择 -->
                  <div class="w-16 h-32 overflow-hidden">
                    <div class="flex flex-col items-center py-2 space-y-1 overflow-y-auto max-h-32">
                      <div 
                        v-for="m in 60" 
                        :key="m-1" 
                        class="w-full text-center py-1 cursor-pointer rounded"
                        :class="{ 'bg-green-500 text-white': minute === (m-1).toString().padStart(2, '0') }"
                        @click="minute = (m-1).toString().padStart(2, '0'); updateTime()"
                      >
                        {{ (m-1).toString().padStart(2, '0') }}
                      </div>
                    </div>
                  </div>
                </div>
                <!-- 按钮 -->
                <div class="flex gap-2">
                  <button class="flex-1 py-1 bg-gray-200 text-gray-700 rounded-md text-sm" @click="setCurrentTime">此刻</button>
                  <button class="flex-1 py-1 bg-green-500 text-white rounded-md text-sm" @click="showTimePicker = false">确认</button>
                </div>
              </div>
            </div>
          </div>
          <div class="mb-4">
            <span class="text-sm font-medium">时间格式</span>
            <div class="flex gap-2 mt-1">
              <button class="px-3 py-1 bg-green-500 text-white rounded-md text-sm" style="font-family: 'Terrakota sans', sans-serif;">12:00</button>
              <button class="px-3 py-1 bg-gray-200 text-gray-700 rounded-md text-sm">12:00</button>
            </div>
          </div>
        </div>

        <!-- 个性化设置 -->
        <div class="mb-6">
          <div class="flex items-center justify-between mb-4">
            <span class="text-sm font-medium">个性化设置</span>
          </div>
          
          <!-- 版权说明 -->
          <div class="flex items-center justify-between mb-3">
            <span class="text-sm">版权说明</span>
            <label class="relative inline-flex items-center cursor-pointer">
              <input type="checkbox" class="sr-only peer" v-model="config.showCopyright">
              <div class="w-11 h-6 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-green-500"></div>
            </label>
          </div>
          
          <!-- 版权内容 -->
          <div class="mb-4">
            <input type="text" class="w-full text-sm border rounded px-3 py-2" v-model="config.copyrightText" placeholder="@阿辰壁纸样机">
          </div>
          
          <!-- 提示文字 -->
          <div class="mb-4 text-xs text-red-500">
            <span>@您可以使用鼠标拖动版权内容到任意位置</span>
          </div>
          
          <!-- 字体大小和颜色 -->
          <div class="grid grid-cols-2 gap-4 mb-4">
            <div>
              <span class="text-sm block mb-2">字体大小</span>
              <div class="flex items-center border rounded">
                <input type="number" class="flex-1 text-sm px-3 py-2 outline-none" v-model="config.fontSize" min="12" max="72">
                <div class="flex border-l">
                  <button class="px-2 py-2 hover:bg-gray-100" @click="config.fontSize--">−</button>
                  <button class="px-2 py-2 hover:bg-gray-100 border-l" @click="config.fontSize++">+</button>
                </div>
              </div>
            </div>
            <div>
              <span class="text-sm block mb-2">字体颜色</span>
              <input type="color" class="w-full h-10 border rounded cursor-pointer" v-model="config.fontColor">
            </div>
          </div>
          
          <!-- 水印 -->
          <div class="flex items-center justify-between mb-3">
            <span class="text-sm">水印</span>
            <label class="relative inline-flex items-center cursor-pointer">
              <input type="checkbox" class="sr-only peer" v-model="config.showWatermark">
              <div class="w-11 h-6 bg-gray-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-green-500"></div>
            </label>
          </div>
          
          <!-- 图标/文字选项卡 -->
          <div class="flex border rounded-md mb-4">
            <button 
              class="flex-1 py-2 text-sm rounded-md transition-colors"
              :class="{ 'bg-white shadow-sm': config.watermarkType === 'icon', 'bg-gray-100': config.watermarkType !== 'icon' }"
              @click="config.watermarkType = 'icon'"
            >
              图标
            </button>
            <button 
              class="flex-1 py-2 text-sm rounded-md transition-colors"
              :class="{ 'bg-white shadow-sm': config.watermarkType === 'text', 'bg-gray-100': config.watermarkType !== 'text' }"
              @click="config.watermarkType = 'text'"
            >
              文字
            </button>
          </div>
          
          <!-- 图标选择区域 -->
          <div v-if="config.watermarkType === 'icon'" class="grid grid-cols-4 gap-3">
            <div class="flex flex-col items-center">
              <div class="w-14 h-14 bg-gray-100 rounded-lg flex items-center justify-center mb-2 cursor-pointer hover:bg-gray-200" @click="selectWatermarkIcon('apple')">
                <svg class="w-8 h-8 text-gray-600" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M18.71 19.5c-.83 1.24-1.71 2.45-3.05 2.47-1.34.03-1.77-.79-3.29-.79-1.53 0-2 .77-3.27.82-1.31.05-2.3-1.32-3.14-2.53C4.25 17 2.94 12.45 4.7 9.39c.87-1.52 2.43-2.48 4.12-2.51 1.28-.02 2.5.87 3.29.87.78 0 2.26-1.07 3.81-.91.65.03 2.47.26 3.64 1.98-.09.06-2.17 1.28-2.15 3.81.03 3.02 2.65 4.03 2.68 4.04-.03.07-.42 1.44-1.38 2.83M13 3.5c.73-.83 1.94-1.46 2.94-1.5.13 1.17-.34 2.35-1.04 3.19-.69.85-1.83 1.51-2.95 1.42-.15-1.15.41-2.35 1.05-3.11z"/>
                </svg>
              </div>
              <button class="px-3 py-1 bg-green-100 text-green-600 rounded-full text-xs">添加</button>
            </div>
            <div class="flex flex-col items-center">
              <div class="w-14 h-14 bg-gray-100 rounded-lg flex items-center justify-center mb-2 cursor-pointer hover:bg-gray-200" @click="selectWatermarkIcon('hd')">
                <span class="text-lg font-bold text-gray-600">HD</span>
              </div>
              <button class="px-3 py-1 bg-green-100 text-green-600 rounded-full text-xs">添加</button>
            </div>
            <div class="flex flex-col items-center">
              <div class="w-14 h-14 bg-gray-100 rounded-lg flex items-center justify-center mb-2 cursor-pointer hover:bg-gray-200" @click="selectWatermarkIcon('8k')">
                <span class="text-sm font-bold text-gray-600">8K+</span>
              </div>
              <button class="px-3 py-1 bg-green-100 text-green-600 rounded-full text-xs">添加</button>
            </div>
            <!-- 自定义上传 -->
            <div class="flex flex-col items-center">
              <div 
                class="w-14 h-14 bg-gray-100 rounded-lg flex items-center justify-center mb-2 cursor-pointer hover:bg-gray-200 border-2 border-dashed border-gray-300"
                @click="$refs.watermarkFileInput.click()"
              >
                <span class="text-2xl text-gray-400">+</span>
              </div>
              <input 
                ref="watermarkFileInput"
                type="file"
                accept="image/jpeg,image/jpg,image/png,image/gif,image/webp,image/bmp,image/tiff"
                class="hidden"
                @change="handleWatermarkUpload"
              >
              <button class="px-3 py-1 bg-green-100 text-green-600 rounded-full text-xs">上传</button>
            </div>
          </div>
          
          <!-- 已上传的自定义水印 -->
          <div v-if="customWatermarks.length > 0" class="mt-4">
            <span class="text-sm block mb-2">我的水印</span>
            <div class="grid grid-cols-4 gap-3">
              <div 
                v-for="(watermark, index) in customWatermarks" 
                :key="index"
                class="flex flex-col items-center relative"
              >
                <div class="relative">
                  <div 
                    class="w-14 h-14 bg-gray-100 rounded-lg flex items-center justify-center mb-2 cursor-pointer hover:bg-gray-200 overflow-hidden"
                    @click="selectCustomWatermark(index)"
                  >
                    <img :src="watermark" class="w-full h-full object-contain">
                  </div>
                  <button 
                    class="absolute -top-1 -right-1 w-5 h-5 bg-red-500 rounded-full flex items-center justify-center text-white text-xs cursor-pointer"
                    @click.stop="removeCustomWatermark(index)"
                  >×</button>
                </div>
                <button 
                  class="px-3 py-1 bg-green-100 text-green-600 rounded-full text-xs"
                  @click="selectCustomWatermark(index)"
                >
                  添加
                </button>
              </div>
            </div>
          </div>
          
          <!-- 水印大小和位置控制 -->
          <div v-if="watermarks.length > 0" class="mt-4">
            <span class="text-sm block mb-2">水印设置</span>
            <div v-for="(watermark, index) in watermarks" :key="index" class="mb-4 p-3 bg-gray-50 rounded">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-medium">水印 {{ index + 1 }}</span>
                <button class="text-xs text-red-500" @click="removeWatermark(index)">删除</button>
              </div>
              <div class="grid grid-cols-2 gap-2 mb-2">
                <div>
                  <span class="text-xs block mb-1">X</span>
                  <input 
                    type="number" 
                    class="w-full text-xs border rounded px-2 py-1" 
                    v-model.number="watermark.x" 
                    min="0" 
                    max="100"
                    step="0.1"
                  >
                </div>
                <div>
                  <span class="text-xs block mb-1">Y</span>
                  <input 
                    type="number" 
                    class="w-full text-xs border rounded px-2 py-1" 
                    v-model.number="watermark.y" 
                    min="0" 
                    max="100"
                    step="0.1"
                  >
                </div>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <div>
                  <span class="text-xs block mb-1">H</span>
                  <input 
                    type="number" 
                    class="w-full text-xs border rounded px-2 py-1" 
                    v-model.number="watermark.size" 
                    min="10" 
                    max="200"
                  >
                </div>
                <div>
                  <span class="text-xs block mb-1">层级</span>
                  <input 
                    type="number" 
                    class="w-full text-xs border rounded px-2 py-1" 
                    v-model.number="watermark.zIndex" 
                    min="1" 
                    max="100"
                  >
                </div>
              </div>
            </div>
          </div>
          
          <!-- 文字水印输入 -->
          <div v-if="config.watermarkType === 'text'" class="mt-2">
            <input type="text" class="w-full text-sm border rounded px-3 py-2" v-model="config.watermarkText" placeholder="输入水印文字">
          </div>
        </div>

        <!-- 背景设置 -->
        <div class="mb-6">
          <div class="flex justify-between items-center mb-2">
            <span class="text-sm font-medium">背景</span>
            <span class="text-xs text-gray-500">1200 × 1600 (3:4)</span>
          </div>
          
          <!-- 背景类型选项卡 -->
          <div class="flex bg-gray-100 rounded-lg p-1 mb-3 relative z-10">
            <button 
              v-for="type in ['solid', 'gradient', 'image', 'transparent']" 
              :key="type"
              class="flex-1 py-1.5 text-xs rounded-md transition-colors relative z-20"
              :class="config.backgroundType === type ? 'bg-white text-gray-900 shadow-sm' : 'text-gray-600 hover:text-gray-900'"
              @click.stop="config.backgroundType = type"
            >
              {{ type === 'solid' ? '纯色' : type === 'gradient' ? '渐变' : type === 'image' ? '图片' : '透明' }}
            </button>
          </div>
          
          <!-- 纯色背景 -->
          <div v-if="config.backgroundType === 'solid'" class="mb-3">
            <!-- 颜色选择器 -->
            <div class="flex items-center gap-2 mb-3">
              <input 
                type="color" 
                v-model="config.backgroundColor"
                class="w-10 h-10 rounded border cursor-pointer"
              >
              <input 
                type="text" 
                v-model="config.backgroundColor"
                class="flex-1 text-sm border rounded px-3 py-2 uppercase"
                placeholder="#FFFFFF"
              >
            </div>
            
            <!-- 智能推荐配色 -->
            <div class="border rounded-lg p-3 bg-gray-50">
              <div class="text-xs text-gray-500 mb-2">智能推荐（基于当前壁纸）</div>
              <div class="grid grid-cols-5 gap-2">
                <div 
                  v-for="(color, index) in extractedColors" 
                  :key="index"
                  class="h-8 rounded-lg cursor-pointer border-2 transition-all"
                  :class="config.backgroundColor === color ? 'border-green-500' : 'border-transparent'"
                  :style="{ backgroundColor: color }"
                  @click="config.backgroundColor = color"
                ></div>
              </div>
              <button 
                v-if="wallpaperUrl"
                class="w-full mt-3 py-1.5 bg-green-500 text-white text-xs rounded-md hover:bg-green-600 transition-colors"
                @click="extractColorsFromWallpaper"
              >
                重新提取配色
              </button>
            </div>
          </div>
          
          <!-- 渐变背景 -->
          <div v-if="config.backgroundType === 'gradient'" class="mb-3">
            <!-- 预设渐变 -->
            <div class="grid grid-cols-5 gap-2 mb-3">
              <div 
                v-for="(gradient, index) in presetGradients" 
                :key="index"
                class="h-10 rounded-lg cursor-pointer border-2 transition-all"
                :class="config.backgroundGradient === gradient ? 'border-green-500' : 'border-transparent'"
                :style="{ background: gradient }"
                @click="config.backgroundGradient = gradient"
              ></div>
            </div>
            
            <!-- 自定义渐变 -->
            <div class="border rounded-lg p-3 bg-gray-50">
              <div class="text-xs text-gray-500 mb-2">自定义渐变</div>
              
              <!-- 渐变角度 -->
              <div class="mb-3">
                <div class="flex justify-between items-center mb-1">
                  <span class="text-xs text-gray-600">角度</span>
                  <span class="text-xs text-gray-500">{{ config.gradientAngle }}°</span>
                </div>
                <input 
                  type="range" 
                  v-model.number="config.gradientAngle"
                  min="0" 
                  max="360" 
                  step="1"
                  class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer"
                >
              </div>
              
              <!-- 起始颜色 -->
              <div class="flex items-center gap-2 mb-2">
                <span class="text-xs text-gray-600 w-14">起始颜色</span>
                <input 
                  type="color" 
                  v-model="config.gradientColor1"
                  class="w-8 h-8 rounded border cursor-pointer"
                >
                <input 
                  type="text" 
                  v-model="config.gradientColor1"
                  class="flex-1 text-xs border rounded px-2 py-1 uppercase"
                  placeholder="#667eea"
                >
              </div>
              
              <!-- 结束颜色 -->
              <div class="flex items-center gap-2">
                <span class="text-xs text-gray-600 w-14">结束颜色</span>
                <input 
                  type="color" 
                  v-model="config.gradientColor2"
                  class="w-8 h-8 rounded border cursor-pointer"
                >
                <input 
                  type="text" 
                  v-model="config.gradientColor2"
                  class="flex-1 text-xs border rounded px-2 py-1 uppercase"
                  placeholder="#764ba2"
                >
              </div>
              
              <!-- 应用自定义渐变按钮 -->
              <button 
                class="w-full mt-3 py-2 bg-green-500 text-white text-xs rounded-md hover:bg-green-600 transition-colors"
                @click="applyCustomGradient"
              >
                应用自定义渐变
              </button>
            </div>
          </div>
          
          <!-- 图片背景 -->
          <div v-if="config.backgroundType === 'image'" class="mb-3">
            <!-- 使用当前壁纸作为背景 -->
            <div class="flex items-center justify-between mb-3 p-2 bg-gray-50 rounded-lg">
              <span class="text-sm text-gray-700">使用当前壁纸作为背景</span>
              <label class="relative inline-flex items-center cursor-pointer">
                <input type="checkbox" class="sr-only peer" v-model="config.useWallpaperAsBackground">
                <div class="w-9 h-5 bg-gray-200 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-green-300 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-green-500"></div>
              </label>
            </div>
            
            <!-- 自定义背景图片上传 -->
            <div v-if="!config.useWallpaperAsBackground" class="border-2 border-dashed border-gray-300 rounded-lg p-4 text-center cursor-pointer hover:border-green-500 transition-colors mb-3" @click="$refs.bgImageInput.click()">
              <svg class="w-8 h-8 mx-auto text-gray-400 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
              </svg>
              <span class="text-sm text-gray-500">点击选择或拖拽到此</span>
            </div>
            <input 
              ref="bgImageInput"
              type="file" 
              accept="image/*"
              class="hidden"
              @change="handleBackgroundImageUpload"
            >
            
            <!-- 模糊开关和调节 -->
            <div class="flex items-center justify-between mt-3">
              <span class="text-sm text-gray-700">模糊</span>
              <label class="relative inline-flex items-center cursor-pointer">
                <input type="checkbox" class="sr-only peer" v-model="config.enableBlur">
                <div class="w-9 h-5 bg-gray-200 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-green-300 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-green-500"></div>
              </label>
            </div>
            <!-- 模糊值调节 -->
            <div v-if="config.enableBlur" class="mt-2">
              <input 
                type="range" 
                v-model.number="config.backgroundBlur"
                min="0" 
                max="20" 
                step="1"
                class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer"
              >
            </div>
          </div>
        </div>

         <!-- 底部按钮 -->
        <div class="flex gap-2">
          <div class="flex-1 relative">
            <!-- 导出设置面板 -->
            <div 
              v-if="showExportSettings"
              class="export-settings-panel absolute bg-white rounded-lg shadow-xl p-3 w-64 z-50"
              style="bottom: calc(100% + 8px); left: 0;"
            >
              <h3 class="text-base font-medium mb-3">导出设置</h3>
              
              <!-- 图片格式 -->
              <div class="mb-3">
                <span class="text-xs block mb-1.5 text-gray-600">图片格式</span>
                <div class="flex gap-2">
                  <button 
                    class="flex-1 py-1.5 rounded text-xs transition-colors"
                    :class="{ 'bg-green-500 text-white': exportSettings.format === 'PNG', 'bg-gray-200 text-gray-700': exportSettings.format !== 'PNG' }"
                    @click="exportSettings.format = 'PNG'"
                  >
                    PNG
                  </button>
                  <button 
                    class="flex-1 py-1.5 rounded text-xs transition-colors"
                    :class="{ 'bg-green-500 text-white': exportSettings.format === 'JPG', 'bg-gray-200 text-gray-700': exportSettings.format !== 'JPG' }"
                    @click="exportSettings.format = 'JPG'"
                  >
                    JPG
                  </button>
                </div>
              </div>
              
              <!-- 放大倍数 -->
              <div class="mb-3">
                <span class="text-xs block mb-1.5 text-gray-600">放大倍数</span>
                <div class="grid grid-cols-4 gap-1.5">
                  <button 
                    class="py-1 rounded text-xs transition-colors text-center"
                    :class="{ 'bg-green-500 text-white': exportSettings.scale === 0.1, 'bg-gray-200 text-gray-700': exportSettings.scale !== 0.1 }"
                    @click="exportSettings.scale = 0.1"
                  >
                    0.1X
                  </button>
                  <button 
                    class="py-1 rounded text-xs transition-colors text-center"
                    :class="{ 'bg-green-500 text-white': exportSettings.scale === 0.5, 'bg-gray-200 text-gray-700': exportSettings.scale !== 0.5 }"
                    @click="exportSettings.scale = 0.5"
                  >
                    0.5X
                  </button>
                  <button 
                    class="py-1 rounded text-xs transition-colors text-center"
                    :class="{ 'bg-green-500 text-white': exportSettings.scale === 1, 'bg-gray-200 text-gray-700': exportSettings.scale !== 1 }"
                    @click="exportSettings.scale = 1"
                  >
                    1X
                  </button>
                  <button 
                    class="py-1 rounded text-xs transition-colors text-center"
                    :class="{ 'bg-green-500 text-white': exportSettings.scale === 2, 'bg-gray-200 text-gray-700': exportSettings.scale !== 2 }"
                    @click="exportSettings.scale = 2"
                  >
                    2X
                  </button>
                </div>
              </div>
              
              <!-- 输出分辨率 -->
              <div>
                <span class="text-xs block mb-1.5 text-gray-600">输出分辨率</span>
                <div class="bg-gray-100 rounded p-1.5 text-center text-xs">
                  1200 × 1600
                </div>
              </div>
            </div>
            <div class="flex bg-green-500 rounded-md overflow-hidden h-10">
              <button class="flex-1 flex flex-col items-center justify-center text-white text-xs leading-none" @click="generateMockup">
                <div class="flex items-center">
                  <svg class="w-3.5 h-3.5 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path>
                  </svg>
                  <span>导出</span>
                </div>
                <div class="text-[10px] opacity-90 mt-0.5">{{ exportSettings.scale }}X {{ exportSettings.format }}</div>
              </button>
              <button 
                ref="settingsButton" 
                class="w-10 flex items-center justify-center border-l border-green-400" 
                @click="showExportSettings = !showExportSettings"
              >
                <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                </svg>
              </button>
            </div>
          </div>
          <button 
            class="flex-1 flex flex-col items-center justify-center bg-orange-500 text-white text-xs leading-none rounded-md h-10"
            @click="batchExport"
          >
            <div class="flex items-center">
              <svg class="w-3.5 h-3.5 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"></path>
              </svg>
              <span>批量操作</span>
            </div>
            <div class="text-[10px] opacity-90 mt-0.5">多模板、多设备</div>
          </button>
        </div>
      </div>
    </div>
    
    <!-- Toast提示 -->
    <div 
      v-if="toast.show"
      class="fixed inset-0 flex items-center justify-center z-50 pointer-events-auto"
      @click="hideToast"
    >
      <div 
        class="px-6 py-3 rounded-lg shadow-lg text-white font-medium transform transition-all duration-300"
        :class="toast.type === 'success' ? 'bg-green-500' : 'bg-red-500'"
        @click.stop
      >
        {{ toast.message }}
      </div>
    </div>
</template>

<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import * as htmlToImage from 'html-to-image'

// 模板数据
const templates = [
  { id: 'ios26', thumbnail: '/assets/images/templates/IOS26.png' }
]

// 响应式数据
const activeTemplate = ref('ios26')
const wallpaperUrl = ref('https://picsum.photos/800/1400?random=1')
const uploadStatus = ref('上传壁纸')
const fileInput = ref(null)
const backgroundFrame = ref(null)
const uploadedImages = ref([])
const hour = ref('12')
const minute = ref('00')
const showTimePicker = ref(false)
const copyrightPosition = ref({ x: 20, y: 20 })
const isDragging = ref(false)
const dragOffset = ref({ x: 0, y: 0 })
const watermarks = ref([])
const watermarkDragIndex = ref(-1)
const customWatermarks = ref([])
const exportSettings = ref({
  format: 'PNG',
  scale: 2
})
const showExportSettings = ref(false)

// 从壁纸提取的颜色
const extractedColors = ref(['#667eea', '#764ba2', '#f093fb', '#f5576c', '#4facfe', '#00f2fe', '#43e97b', '#38f9d7', '#fa709a', '#fee140'])

// 预设渐变
const presetGradients = [
  'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
  'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
  'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
  'linear-gradient(135deg, #43e97b 0%, #38f9d7 100%)',
  'linear-gradient(135deg, #fa709a 0%, #fee140 100%)',
  'linear-gradient(135deg, #a8edea 0%, #fed6e3 100%)',
  'linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%)',
  'linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%)',
  'linear-gradient(135deg, #a18cd1 0%, #fbc2eb 100%)',
  'linear-gradient(135deg, #fad0c4 0%, #ffd1ff 100%)'
]

// 背景层样式（带模糊）
const backgroundLayerStyle = computed(() => {
  const blurValue = config.value.enableBlur ? (config.value.backgroundBlur || 0) : 0
  const blurStyle = blurValue > 0 ? `blur(${blurValue}px)` : 'none'
  
  switch (config.value.backgroundType) {
    case 'gradient':
      return { 
        background: config.value.backgroundGradient,
        filter: blurStyle
      }
    case 'image':
      // 如果使用壁纸作为背景且没有上传自定义背景图，使用当前壁纸
      const imageUrl = config.value.useWallpaperAsBackground && !config.value.backgroundImage 
        ? wallpaperUrl.value 
        : config.value.backgroundImage
      return { 
        backgroundImage: `url(${imageUrl})`,
        backgroundSize: 'cover',
        backgroundPosition: 'center',
        filter: blurStyle
      }
    case 'transparent':
      return { backgroundColor: 'transparent' }
    case 'solid':
    default:
      return { 
        backgroundColor: config.value.backgroundColor,
        filter: blurStyle
      }
  }
})

// Toast提示相关
const toast = ref({
  show: false,
  message: '',
  type: 'success'
})
let toastTimer = null

// 配置数据
const config = ref({
  month: 5,
  day: 20,
  week: '星期一',
  time: '12:00',
  sysColor: '#FFFFFFFF',
  showStatusBar: true,
  showBorder: true,
  showMotion: true,
  showBattery: true,
  showSignal: true,
  scaleX: 1,
  scaleY: 1,
  rotate: 36,
  showCopyright: false,
  copyrightText: '@阿辰壁纸样机',
  fontSize: 20,
  fontColor: '#000000',
  showWatermark: false,
  watermarkType: 'icon',
  watermarkText: '',
  watermarkIcon: '',
  backgroundColor: '#ffffff',
  backgroundType: 'solid', // solid, gradient, image, transparent
  backgroundGradient: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
  backgroundImage: '',
  backgroundBlur: 10,
  useWallpaperAsBackground: false,
  enableBlur: false,
  gradientAngle: 135,
  gradientColor1: '#667eea',
  gradientColor2: '#764ba2'
})

// 方法
const triggerFileInput = () => {
  fileInput.value.click()
}

const handleFileUpload = (event) => {
  const files = event.target.files
  if (files.length > 0) {
    Array.from(files).forEach(file => {
      const reader = new FileReader()
      reader.onload = (e) => {
        uploadedImages.value.push(e.target.result)
        // 如果是第一张图片，设置为当前壁纸
        if (uploadedImages.value.length === 1) {
          wallpaperUrl.value = e.target.result
        }
        uploadStatus.value = `上传成功 ${uploadedImages.value.length} 张图片 ✔`
      }
      reader.readAsDataURL(file)
    })
  }
}

const handleBackgroundImageUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    const reader = new FileReader()
    reader.onload = (e) => {
      config.value.backgroundImage = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

const applyCustomGradient = () => {
  const { gradientAngle, gradientColor1, gradientColor2 } = config.value
  config.value.backgroundGradient = `linear-gradient(${gradientAngle}deg, ${gradientColor1} 0%, ${gradientColor2} 100%)`
}

// 从壁纸提取颜色
const extractColorsFromWallpaper = () => {
  if (!wallpaperUrl.value) return
  
  const img = new Image()
  img.crossOrigin = 'anonymous'
  img.onload = () => {
    const canvas = document.createElement('canvas')
    const ctx = canvas.getContext('2d')
    canvas.width = 100
    canvas.height = 100
    ctx.drawImage(img, 0, 0, 100, 100)
    
    try {
      const imageData = ctx.getImageData(0, 0, 100, 100)
      const data = imageData.data
      const colorMap = new Map()
      
      // 采样像素颜色
      for (let i = 0; i < data.length; i += 4) {
        const r = data[i]
        const g = data[i + 1]
        const b = data[i + 2]
        const a = data[i + 3]
        
        // 跳过透明像素
        if (a < 128) continue
        
        // 简化颜色（减少颜色数量）
        const simplifiedR = Math.round(r / 32) * 32
        const simplifiedG = Math.round(g / 32) * 32
        const simplifiedB = Math.round(b / 32) * 32
        
        const hex = `#${simplifiedR.toString(16).padStart(2, '0')}${simplifiedG.toString(16).padStart(2, '0')}${simplifiedB.toString(16).padStart(2, '0')}`
        
        colorMap.set(hex, (colorMap.get(hex) || 0) + 1)
      }
      
      // 按出现频率排序，取前10个
      const sortedColors = Array.from(colorMap.entries())
        .sort((a, b) => b[1] - a[1])
        .slice(0, 10)
        .map(([color]) => color)
      
      // 如果提取的颜色不足10个，补充默认颜色
      const defaultColors = ['#667eea', '#764ba2', '#f093fb', '#f5576c', '#4facfe', '#00f2fe', '#43e97b', '#38f9d7', '#fa709a', '#fee140']
      while (sortedColors.length < 10) {
        sortedColors.push(defaultColors[sortedColors.length])
      }
      
      extractedColors.value = sortedColors
    } catch (error) {
      console.error('提取颜色失败:', error)
    }
  }
  img.src = wallpaperUrl.value
}

const updateTime = () => {
  config.value.time = `${hour.value}:${minute.value}`
}

const setCurrentTime = () => {
  const now = new Date()
  const currentHour = now.getHours().toString().padStart(2, '0')
  const currentMinute = now.getMinutes().toString().padStart(2, '0')
  hour.value = currentHour
  minute.value = currentMinute
  updateTime()
}

const generateMockup = async () => {
  // 使用exportSettings中的设置进行导出
  const { format } = exportSettings.value
  
  // 获取背景框元素
  if (!backgroundFrame.value) {
    alert('未找到背景框')
    return
  }
  
  try {
    // 使用html-to-image生成图片，使用2倍放大生成1200*1600
    const dataUrl = await htmlToImage.toPng(backgroundFrame.value, {
      pixelRatio: 2,
      backgroundColor: config.value.backgroundColor,
      cacheBust: true,
      skipFonts: false
    })
    
    // 导出为指定格式
    let imageData = dataUrl
    if (format === 'JPG') {
      // 转换为JPG格式
      const img = new Image()
      img.src = dataUrl
      await new Promise(resolve => {
        img.onload = resolve
      })
      
      const canvas = document.createElement('canvas')
      canvas.width = img.width
      canvas.height = img.height
      const ctx = canvas.getContext('2d')
      
      // 填充背景色
      ctx.fillStyle = config.value.backgroundColor
      ctx.fillRect(0, 0, canvas.width, canvas.height)
      
      // 绘制图片
      ctx.drawImage(img, 0, 0)
      
      imageData = canvas.toDataURL('image/jpeg', 0.9)
    }
    
    // 创建下载链接
    const link = document.createElement('a')
    link.href = imageData
    link.download = `壁纸样机_${config.value.month}${config.value.day}_${Date.now()}.${format.toLowerCase()}`
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    
    // 关闭导出设置面板
    showExportSettings.value = false
    
    showToastMessage('样机导出成功！✨')
  } catch (error) {
    console.error('导出失败:', error)
    showToastMessage('导出失败，请重试', 'error')
  }
}

const batchExport = async () => {
  // 检查是否有上传的图片
  if (uploadedImages.value.length === 0) {
    showToastMessage('请先上传图片', 'error')
    return
  }
  
  const { format } = exportSettings.value
  const total = uploadedImages.value.length
  let successCount = 0
  let failCount = 0
  
  showToastMessage(`开始批量导出 ${total} 张图片...`)
  
  // 预加载所有图片
  const preloadImages = uploadedImages.value.map(url => {
    return new Promise((resolve, reject) => {
      const img = new Image()
      img.crossOrigin = 'anonymous'
      img.onload = () => resolve(url)
      img.onerror = () => reject(url)
      img.src = url
    })
  })
  
  try {
    await Promise.all(preloadImages)
  } catch (error) {
    console.warn('部分图片预加载失败')
  }
  
  // 遍历所有上传的图片
  for (let i = 0; i < uploadedImages.value.length; i++) {
    const imageUrl = uploadedImages.value[i]
    
    try {
      // 临时设置当前壁纸
      wallpaperUrl.value = imageUrl
      
      // 等待图片渲染（使用 requestAnimationFrame 确保 DOM 更新）
      await new Promise(resolve => requestAnimationFrame(resolve))
      await new Promise(resolve => setTimeout(resolve, 100))
      
      // 生成样机图片
      const dataUrl = await htmlToImage.toPng(backgroundFrame.value, {
        pixelRatio: 2,
        backgroundColor: config.value.backgroundColor,
        cacheBust: false,
        skipFonts: true
      })
      
      // 导出为指定格式
      let imageData = dataUrl
      if (format === 'JPG') {
        const img = new Image()
        img.src = dataUrl
        await new Promise(resolve => {
          img.onload = resolve
        })
        
        const canvas = document.createElement('canvas')
        canvas.width = img.width
        canvas.height = img.height
        const ctx = canvas.getContext('2d')
        
        ctx.fillStyle = config.value.backgroundColor
        ctx.fillRect(0, 0, canvas.width, canvas.height)
        ctx.drawImage(img, 0, 0)
        
        imageData = canvas.toDataURL('image/jpeg', 0.9)
      }
      
      // 下载图片
      const link = document.createElement('a')
      link.href = imageData
      link.download = `壁纸样机_${i + 1}_${Date.now()}.${format.toLowerCase()}`
      document.body.appendChild(link)
      link.click()
      document.body.removeChild(link)
      
      // 减少延迟时间
      await new Promise(resolve => setTimeout(resolve, 100))
      
      successCount++
    } catch (error) {
      console.error(`导出第 ${i + 1} 张图片失败:`, error)
      failCount++
    }
  }
  
  // 恢复第一张图片作为当前显示
  if (uploadedImages.value.length > 0) {
    wallpaperUrl.value = uploadedImages.value[0]
  }
  
  // 显示结果
  if (failCount === 0) {
    showToastMessage(`批量导出成功！共导出 ${successCount} 张图片 ✨`)
  } else {
    showToastMessage(`批量导出完成：成功 ${successCount} 张，失败 ${failCount} 张`, 'error')
  }
}

const removeUploadedImage = (index) => {
  const removedImage = uploadedImages.value[index]
  uploadedImages.value.splice(index, 1)
  
  // 如果删除的是当前显示的壁纸，则恢复默认显示
  if (wallpaperUrl.value === removedImage) {
    if (uploadedImages.value.length > 0) {
      // 如果还有其他上传的图片，显示第一张
      wallpaperUrl.value = uploadedImages.value[0]
    } else {
      // 如果没有上传的图片了，恢复默认壁纸
      wallpaperUrl.value = 'https://picsum.photos/800/1400?random=1'
    }
  }
}

const clearWallpaper = () => {
  // 清空上传的壁纸数组
  uploadedImages.value = []
  // 恢复默认壁纸
  wallpaperUrl.value = 'https://picsum.photos/800/1400?random=1'
  // 显示提示信息
  showToastMessage('壁纸已清除')
}

const showToastMessage = (message, type = 'success') => {
  // 清除之前的定时器
  if (toastTimer) {
    clearTimeout(toastTimer)
  }
  
  // 显示Toast
  toast.value = {
    show: true,
    message,
    type
  }
  
  // 2秒后自动关闭
  toastTimer = setTimeout(() => {
    hideToast()
  }, 2000)
}

const hideToast = () => {
  toast.value.show = false
  if (toastTimer) {
    clearTimeout(toastTimer)
    toastTimer = null
  }
}

const selectWatermarkIcon = (icon) => {
  config.value.watermarkIcon = icon
  // 添加水印到背景框（使用百分比位置）
  watermarks.value.push({
    type: icon,
    x: 10 + Math.random() * 80,
    y: 10 + Math.random() * 80,
    size: 40,
    zIndex: 30
  })
}

const handleWatermarkUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    const reader = new FileReader()
    reader.onload = (e) => {
      customWatermarks.value.push(e.target.result)
    }
    reader.readAsDataURL(file)
  }
  // 清空input以便可以重复上传相同文件
  event.target.value = ''
}

const selectCustomWatermark = (index) => {
  const watermarkUrl = customWatermarks.value[index]
  // 添加自定义水印到背景框
  watermarks.value.push({
    type: 'custom',
    src: watermarkUrl,
    x: 10 + Math.random() * 80,
    y: 10 + Math.random() * 80,
    size: 60,
    zIndex: 30
  })
}

const removeWatermark = (index) => {
  watermarks.value.splice(index, 1)
}

const removeCustomWatermark = (index) => {
  customWatermarks.value.splice(index, 1)
}

const startWatermarkDrag = (e, index) => {
  e.preventDefault()
  e.stopPropagation()
  watermarkDragIndex.value = index
  
  // 记录鼠标按下时的位置
  const startX = e.clientX
  const startY = e.clientY
  
  // 记录水印当前位置（百分比）
  const startWatermarkX = watermarks.value[index].x
  const startWatermarkY = watermarks.value[index].y
  
  const handleMouseMove = (e) => {
    if (watermarkDragIndex.value !== -1) {
      // 获取背景框元素
      const bgElement = document.querySelector('.preview-area > [class*="aspect-"]')
      if (!bgElement) return
      
      const rect = bgElement.getBoundingClientRect()
      const watermarkSize = watermarks.value[watermarkDragIndex.value].size || 40
      
      // 计算鼠标移动的像素距离
      const deltaX = e.clientX - startX
      const deltaY = e.clientY - startY
      
      // 将像素距离转换为百分比
      const deltaXPercent = (deltaX / rect.width) * 100
      const deltaYPercent = (deltaY / rect.height) * 100
      
      // 计算新位置
      let newX = startWatermarkX + deltaXPercent
      let newY = startWatermarkY + deltaYPercent
      
      // 限制在背景框范围内（考虑水印大小，水印位置是左上角坐标）
      // 水印可以移动到背景框边缘，只要不完全移出即可
      const maxX = 100 - (watermarkSize / rect.width) * 100
      
      // 允许水印部分移出背景框，增加可移动范围
      const minX = -(watermarkSize / rect.width) * 50
      const minY = -(watermarkSize / rect.height) * 50
      
      // 扩展下方边界，允许水印移动到更下方
      const extendedMaxY = 100 + (watermarkSize / rect.height) * 50
      
      newX = Math.max(minX, Math.min(maxX, newX))
      newY = Math.max(minY, Math.min(extendedMaxY, newY))
      
      watermarks.value[watermarkDragIndex.value].x = newX
      watermarks.value[watermarkDragIndex.value].y = newY
    }
  }
  
  const handleMouseUp = () => {
    watermarkDragIndex.value = -1
    document.removeEventListener('mousemove', handleMouseMove)
    document.removeEventListener('mouseup', handleMouseUp)
  }
  
  document.addEventListener('mousemove', handleMouseMove)
  document.addEventListener('mouseup', handleMouseUp)
}

const startDrag = (e) => {
  isDragging.value = true
  dragOffset.value = {
    x: e.clientX - copyrightPosition.value.x,
    y: e.clientY - copyrightPosition.value.y
  }
  
  const handleMouseMove = (e) => {
    if (isDragging.value) {
      copyrightPosition.value = {
        x: e.clientX - dragOffset.value.x,
        y: e.clientY - dragOffset.value.y
      }
    }
  }
  
  const handleMouseUp = () => {
    isDragging.value = false
    document.removeEventListener('mousemove', handleMouseMove)
    document.removeEventListener('mouseup', handleMouseUp)
  }
  
  document.addEventListener('mousemove', handleMouseMove)
  document.addEventListener('mouseup', handleMouseUp)
}

// 生命周期
onMounted(() => {
  const savedConfig = localStorage.getItem('phoneMockupConfig')
  if (savedConfig) {
    // 合并保存的配置和默认配置，确保新字段有默认值
    const parsedConfig = JSON.parse(savedConfig)
    config.value = {
      ...config.value,
      ...parsedConfig,
      // 确保新字段有默认值
      backgroundType: parsedConfig.backgroundType || 'solid',
      backgroundGradient: parsedConfig.backgroundGradient || 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
      backgroundImage: parsedConfig.backgroundImage || '',
      backgroundBlur: parsedConfig.backgroundBlur || 10,
      useWallpaperAsBackground: parsedConfig.useWallpaperAsBackground || false,
      enableBlur: parsedConfig.enableBlur || false,
      gradientAngle: parsedConfig.gradientAngle || 135,
      gradientColor1: parsedConfig.gradientColor1 || '#667eea',
      gradientColor2: parsedConfig.gradientColor2 || '#764ba2'
    }
  }
  // 初始化时间选择器的值
  const timeParts = config.value.time.split(':')
  if (timeParts.length === 2) {
    hour.value = timeParts[0]
    minute.value = timeParts[1]
  }
  
  // 延迟提取壁纸颜色（确保图片已加载）
  setTimeout(() => {
    extractColorsFromWallpaper()
  }, 1000)
})

// 监听壁纸变化，重新提取颜色
watch(wallpaperUrl, () => {
  setTimeout(() => {
    extractColorsFromWallpaper()
  }, 500)
})

</script>

<style scoped>
.template-item {
  border-color: #ffffff;
  transition: all 0.3s ease;
}

.template-item:hover {
  border-color: #007bff;
  transform: translateY(-2px);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.template-item.active {
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.3);
}

.preview-info {
  text-color: #ffffff;
}

.time-display {
  font-family: 'Terrakota sans', 'SF Pro Display', -apple-system, BlinkMacSystemFont, sans-serif;
}

button:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

button:active {
  transform: translateY(0);
}
</style>
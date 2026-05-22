<template>
  <ImagePreview v-model="preview" :preview-list="urlList" width="100vw" height="100vh" />
  <div class="box">
    <div class="left">
      <LeftMenu @addMoreType="addMoreType" @addIcon="addIcon" />
    </div>
    <div class="main">
      <a-flex class="top" gap="20">
        <a-button @click="back" :disabled="historyStack.length == 0 || isBackDisabled">撤销</a-button>
        <a-button @click="forward"
          :disabled="currentIndex == historyStack.length - 1 || historyStack.length == 0">恢复</a-button>
        <a-button @click="reset">清空</a-button>
        <a-button @click="handlePreview">预览</a-button>
        <a-button @click="savePng('png')">下载</a-button>
        <a-button @click="save">保存</a-button>
        <a-button @click="exit">退出</a-button>
        <!-- <a-button @click="testJson">测试json数组</a-button> -->
      </a-flex>
      <div class="canvas-main" id="canvas-main">
        <div id="canvas-container">
          <canvas id="canvas" ref="canvas"></canvas>
        </div>
        <div class="canvas-size">
          <a-space>
              <span>{{ Math.round(currentScale * 100) }}%</span>
              <a-radio-button @click="handleCanvasSizeChange('1')"><PlusOutlined /></a-radio-button>
              <a-radio-button @click="handleCanvasSizeChange('2')"><MinusOutlined /></a-radio-button>
              <a-radio-button @click="handleCanvasSizeChange('3')"><FullscreenOutlined /></a-radio-button>
              <a-radio-button @click="handleCanvasSizeChange('4')"><FullscreenExitOutlined /></a-radio-button>
          </a-space>
        </div>
      </div>
    </div>
    <div class="right">
      <RightMenu :selected-info="selectedInfo" @update-object="handleUpdateObject" @align-object="handleAlignObject"
        @object-operation="handleObjectOperation" />
    </div>
  </div>
  <a-modal v-model:open="isTestJson" width="50%" height="50%" title="json数组" @ok="parseJsonArray(form.jsonArray)">
    <a-textarea v-model:value="form.jsonArray" placeholder="请输入"/>
  </a-modal>
</template>
<script setup>
import { fabric } from 'fabric';
import { onMounted, onUnmounted, reactive, ref, getCurrentInstance } from 'vue';
import LeftMenu from './LeftMenu.vue';
import RightMenu from './RightMenu.vue';
import { ImagePreview } from 'view-ui-plus';
import { fabricApi } from '/@/api/finalAssembly/fabric-api.js';
import { PlusOutlined, MinusOutlined, FullscreenOutlined, FullscreenExitOutlined } from '@ant-design/icons-vue';
import { message,Modal } from 'ant-design-vue';

const { appContext } = getCurrentInstance();
const { Bus } = appContext.config.globalProperties;
const props = defineProps({
  operationId: {
    type: Number,
    required: true
  },
  versionId: {
    type: [Number, String],
    required: true
  },
  carModelId: {
    type: Number,
    required: true
  }
})
const state = reactive({
  canvasSize: 0.4
});
// -----------------------------------初始化画布-----------------------------------
let editor = null;
onMounted(() => {
  editor = new fabric.Canvas("canvas", {
    width: 2560,
    height: 2560,
    backgroundColor: "#fff",
    selectable: true,// 是否允许选择
    hasControls: true,// 是否显示控制点
    hasBorders: true,// 是否显示边框
    includeDefaultValues: false,//导出json不需要默认值
    fireRightClick: true,// 禁止
    stopContextMenu: true,// 阻止浏览器菜单
  });
  // 设置选中元素的样式
  fabric.Object.prototype.set({
    borderScaleFactor: 5,// 边框宽度倍数（加粗）
    cornerSize: 20, // 控制角的大小
  });
  // 监听粘贴事件
  document.addEventListener('paste', handlePaste);
  // 监听画布修改事件
  editor.on('object:modified', saveState);//完成变换后(移动旋转拉伸等)触发
  editor.on('object:added', saveState);//添加触发
  editor.on('object:removed', saveState);//移除触发
  //监听选中事件
  editor.on('selection:created', handleSelected);
  editor.on('selection:updated', handleSelected);
  //移除右键操作栏
  editor.on('selection:cleared',()=> removeActionToolbar() );
  editor.on('object:moving',()=> removeActionToolbar() );
  // 添加事件监听器：右键菜单 & 鼠标自由绘制形状与线段 & 画布拖拽
  editor.on('mouse:down', (e) => {
    if (e.button == 3) {
      //禁用整个canvas-main的右键默认事件
      const canvasMain = document.getElementById('canvas-main');
      canvasMain.addEventListener('contextmenu', (event) => event.preventDefault());
      lastRightClickFabricEvent = e;
    }else{
      if (drawType.value === 'line' || drawType.value === 'arrow') {
        onLineMouseDown();
      }
      if (drawType.value === 'rect' || drawType.value === 'circle') {
        onRectMouseDown();
      }
    }
  });
  editor.on('mouse:move', () => {
    if (drawType.value === 'line' || drawType.value === 'arrow') {
      onLineMouseMove();
    }
    if (drawType.value === 'rect' || drawType.value === 'circle') {
      onRectMouseMove();
    }
  });
  editor.on('mouse:up', () => {
    if (drawType.value === 'line' || drawType.value === 'arrow') {
      onLineMouseUp();
    }
    if (drawType.value === 'rect' || drawType.value === 'circle') {
      onRectMouseUp();
    }
  });
  //添加拖拽监听事件
  const canvasContainer = document.getElementById('canvas-container')
  canvasContainer.addEventListener('dragover', handleDragOver);
  canvasContainer.addEventListener('drop', handleDrop);
  //监听滚轮事件
  const canvasMain = document.getElementById('canvas-main');
  canvasMain.addEventListener('wheel', handleWheel);
  //监听画布拖拽移动事件
  canvasMain.addEventListener('mousedown', onCanvasMouseDown);
  canvasMain.addEventListener('mousemove', onCanvasMouseMove);
  canvasMain.addEventListener('mouseup', onCanvasMouseUp);
  // 监听编辑文本对象
  let textbox;
  editor.on('text:editing:entered', function(e) {
    textbox = e.target;
  });
  // 保存原始方法
  const originalUpdatePosition = fabric.IText.prototype.updateTextareaPosition;
  // 覆盖为自定义逻辑，解决文本编辑以及文本框缩放布局问题
  fabric.IText.prototype.updateTextareaPosition = function () {
    // 先让 Fabric 正常计算并设置位置
    originalUpdatePosition.call(this);
    // 然后强制覆盖 top/left
    if (this.hiddenTextarea) {
      // 获取top left
      var canvasElement = document.getElementById('canvas');
      const canvasRect = canvasElement.getBoundingClientRect();
      const viewportTop = canvasRect.top + (this.top * currentScale.value) + window.scrollY;
      const viewportLeft = canvasRect.left + (this.left * currentScale.value) + window.scrollX;
      this.hiddenTextarea.style.top = viewportTop + 'px';
      this.hiddenTextarea.style.left = viewportLeft + 'px';
    }
  };
  // 解析画布json
  Bus.on('queryFabricJson', parseRawEditorJson)
});
onUnmounted(() => {
  Bus.off('queryFabricJson', parseRawEditorJson)
})
// 保存当前画布状态
function saveState() {
  if (isUndoRedoOperation.value || isDrawing.value) {//如果是撤销恢复状态或者绘制形状线段模式先不要保存状态
    return;
  }
  const activeObject = editor.getActiveObject();
  if (activeObject) {
    selectedInfo.value = reactive({
      ...activeObject.toObject(),  // 使用 toObject() 获取可序列化的属性
      type: activeObject.type,     // 确保 type 属性被保留
    });
  }
  const json = JSON.stringify(editor.toJSON());
  if (json !== historyStack[historyStack.length - 1]) {
    historyStack.push(json);
    currentIndex.value = historyStack.length > 0 ? (historyStack.length - 1) : 0;
  }
}
//监听选中操作
const selectedInfo = ref();
const handleSelected = (e) => {
  removeActionToolbar();
  selectedInfo.value = editor.getActiveObject();
}
// 测试ai传入json
const isTestJson = ref(false)
const form = reactive({
  jsonArray: []
})
const testJson = ()=>{
  isTestJson.value = true;
}
//拖拽平移事件----------------------------------------------------------------------
let x1,y1;
let currentLeft = 0, currentTop = 0; // 存储当前容器位置
const DRAG_THRESHOLD = 5; // 触发拖拽的最小移动像素
let lastRightClickFabricEvent = null;
let isRightButtonDown = false;
const isRightDragging = ref(false);
const onCanvasMouseDown = (e) => {
  if(e.button !== 2){
    return;
  }
  isRightButtonDown = true;
  x1 = e.clientX;
  y1 = e.clientY;
  const canvasContainer = document.getElementById('canvas-container');
  // 获取当前的left和top值
  const computedStyle = getComputedStyle(canvasContainer);
  currentLeft = parseFloat(computedStyle.left) || 0;
  currentTop = parseFloat(computedStyle.top) || 0;
};
const onCanvasMouseMove = (e) => {
  if(!isRightButtonDown){
    return;
  }
  const deltaX = e.clientX - x1;
  const deltaY = e.clientY - y1;
  if(!isRightDragging.value){
    // 超过阈值才进入拖拽模式
    if(Math.abs(deltaX) < DRAG_THRESHOLD && Math.abs(deltaY) < DRAG_THRESHOLD){
      return;
    }
    isRightDragging.value = true;
    removeActionToolbar();
    toggleObjectInteractivity(false);
    const canvasMain = document.getElementById('canvas-main');
    canvasMain.style.cursor = 'grabbing';
    editor.defaultCursor = 'grabbing';
  }
  const canvasContainer = document.getElementById('canvas-container');
  // 计算新的位置
  let newLeft = currentLeft + deltaX + 'px';
  let newTop = currentTop + deltaY + 'px';
  canvasContainer.style.left = newLeft;
  canvasContainer.style.top = newTop;
};
const onCanvasMouseUp = (e)=>{
  if(e.button !== 2){
    return;
  }
  isRightButtonDown = false;
  if(isRightDragging.value){
    isRightDragging.value = false;
    toggleObjectInteractivity(true);
    const canvasMain = document.getElementById('canvas-main');
    canvasMain.style.cursor = 'default';
    editor.defaultCursor = 'default';
  }else{
    if(lastRightClickFabricEvent){
      showActionToolbar(lastRightClickFabricEvent);
      lastRightClickFabricEvent = null;
    }
  }
}
//滚轮缩放事件
let currentScale = ref(0.4);
function handleWheel (event) {
    event.preventDefault();
    const canvasContainer = document.getElementById('canvas-container')
    const deltaY = event.deltaY;
    const zoomIntensity = 0.05; // 每次滚动放大缩小的+-值
    if (deltaY < 0) {
      // 向上滚动 → 放大
      currentScale.value += zoomIntensity;
    } else if (deltaY > 0) {
      // 向下滚动 → 缩小
      currentScale.value -= zoomIntensity;
    }
    currentScale.value = Math.max(0.1, Math.min(currentScale.value, 3.0));
    canvasContainer.style.transform = `translate(-50%, -50%) scale(${currentScale.value})`;
}
// 添加按钮处理函数
const handleCanvasSizeChange = (value) => {
  switch(value) {
    case '1':
      currentScale.value += 0.1;
      break;
    case '2':
      currentScale.value -= 0.1;
      break;
    case '3':
      currentScale.value = 1;  // 1:1 比例
      break;
    case '4':
      currentScale.value = 0.2; // 缩小至0.2
      break;
  }
  // 限制缩放范围
  currentScale.value = Math.max(0.1, Math.min(currentScale.value, 3.0));
  const canvasContainer = document.getElementById('canvas-container')
  canvasContainer.style.transform = `translate(-50%, -50%) scale(${currentScale.value})`;
};
// ---------------------------------------解析json------------------------------------------
//解析画布原始json
const parseRawEditorJson=async(operationId)=>{
  reset();
  let editorJson;
  const res = await fabricApi.queryJsonByOperationId(operationId);
  if(typeof res.data === 'string'){
    editorJson = JSON.parse(res.data);
  }else {
    editorJson = res.data;
  }
  editor.loadFromJSON(editorJson, () => {
    editor.renderAll();
    saveState();
  });
}
// 将AI传入的json数组解析至画布
const parseJsonArray =async(jsonArray)=>{
  editor.clear();
  // 如果jsonArray是字符串，则解析为JSON对象
  let parsedArray;
  if(typeof jsonArray === 'string') {
    try {
      parsedArray = JSON.parse(jsonArray);
    } catch (error) {
      console.error('JSON解析失败:', error);
      return;
    }
  } else {
    parsedArray = jsonArray;
  }
  // 按照z_index字段从小到大排序
  parsedArray.sort((a, b) => {
    const zIndexA = a.z_index || 0;
    const zIndexB = b.z_index || 0;
    return zIndexA - zIndexB;
  });
  // parsedArray.forEach(async(item)=>{
  for(const item of parsedArray) {
    let object;
    switch(item.type){
      case('images'):
        await parseImgUrl(item.src, item.left, item.top, item.width, item.height);
        break;
      case('i-text'):
        object =parseIText(item.text, item.left, item.top, item.angle, Math.round(item.fontSize*1.6), item.textColor, item.width, item.fontWeight);
        break;
      case('line'):
        object =parseLine(item.lineMsg, item.left, item.top);
        break;
      case('path'):
        object =parsePath(item.path, item.left, item.top);
        break;
    }
    if(item.type !== 'images'){
      editor.add(object);
      editor.renderAll();
      saveState();
    }
    object = null;
  }
  isTestJson.value = false;
  form.jsonArray=null;
}
// 解析图片url路径
const parseImgUrl = async(src, left, top,width,height,scale) => {
  let imageUrl = src;
  // 如果src不包含'http'，则通过token获取真实URL。
  // 这是为了飞书图片的token转换为url的机制，现在整体迁移过来不需要通过token转换，所以不需要判断。
  // 生产环境下返回的路径是自动将http去除的，代替为/minio-api/路径，如果加了判断会导致报错，所以直接注释掉。
  // 测试环境返回的路径包含http。
  // if (!src.includes('http')) {
  //   try {
  //     const res = await fabricApi.querySrcByToken(src,width,height);
  //     if (res.ok) {
  //       imageUrl = res.data;
  //     }
  //   } catch (error) {
  //     console.error('请求图片URL时发生错误:', error);
  //     return;
  //   }
  // }
  // 将回调函数包装成Promise，确保await生效
  const img = await new Promise((resolve, reject) => {
    fabric.Image.fromURL(imageUrl, (img) => {
      try {
         // 获取原始尺寸
        const originalWidth = img.width;
        const originalHeight = img.height;
        img.set({
          left: left,
          top: top,
          originX: 'center',
          originY: 'center',
          scaleX: scale? 200/originalWidth : 1,
          scaleY: scale? 200/originalHeight : 1
        });
        resolve(img);
      } catch (error) {
        reject(error);
      }
    }, {
      crossOrigin: 'anonymous',  // 处理跨域问题
      onFailure: () => {
        reject(new Error('图片加载失败'));
      }
    });
  });
  
  editor.add(img);
  editor.renderAll();
  saveState();
  return img; // 返回图片对象
}
// 解析文本
const parseIText = (text, left, top, angle, fontSize, textColor, width, fontWeight)=>{
  const textObject = new fabric.Textbox(text, {
    left: left,
    top: top,
    fontSize: fontSize? fontSize : 30,
    fill: textColor? textColor: '#000',
    originX: 'center',
    originY: 'center',
    width: width ? width : 300,
    splitByGrapheme: true,//可按照字符换行
    angle: angle ? 360-angle : 0,
    fontWeight: fontWeight ? fontWeight : 'normal'
  });
  return textObject;
}
// 解析直线
const parseLine = (lineMsg, left, top)=>{
  const lineObject = new fabric.Line(lineMsg, {
    stroke: '#ff0000',
    strokeWidth: 3,
    fill: null,
    // selectable: false
  });
  return lineObject;
}
// 解析箭头路径
const parsePath = (path, left, top)=>{
  const headLen = 20;
  const angle = Math.atan2(path.endY - path.startY, path.endX - path.startX);
  const a1 = angle + Math.PI / 6;
  const a2 = angle - Math.PI / 6;
  const h1x = path.endX - Math.cos(a1) * headLen;
  const h1y = path.endY - Math.sin(a1) * headLen;
  const h2x = path.endX - Math.cos(a2) * headLen;
  const h2y = path.endY - Math.sin(a2) * headLen;

  const pathObject = new fabric.Path(
    `M ${path.startX} ${path.startY} L ${path.endX} ${path.endY} M ${path.endX} ${path.endY} L ${h1x} ${h1y} M ${path.endX} ${path.endY} L ${h2x} ${h2y}`,
    {
      stroke: '#ff0000',
      strokeWidth: 3,
      fill: null,
      // selectable: false
    }
  );
  return pathObject;
}
//-----------------------------------右侧快捷操作-----------------------------------
//锁定、删除、复制、隐藏
const handleObjectOperation = (operation) => {
  if (!editor) return;

  const activeObject = editor.getActiveObject();
  if (activeObject) {
    switch (operation.type) {
      case 'lock': {
        // 锁定对象，使其不可移动、缩放、旋转
        const isCurrentlyLocked = activeObject.lockMovementX === true;
        activeObject.set({
          lockMovementX: !isCurrentlyLocked,
          lockMovementY: !isCurrentlyLocked,
          lockScalingX: !isCurrentlyLocked,
          lockScalingY: !isCurrentlyLocked,
          lockRotation: !isCurrentlyLocked,
          hasControls: isCurrentlyLocked,
        });
        break;
      }
      case 'delete':
        // 删除对象
        if (activeObject.type === 'activeSelection') {
          let targets = activeObject.getObjects();
          editor.discardActiveObject();
          targets.map((item) => editor.remove(item));
        } else {
          editor.remove(activeObject);
        }
        removeActionToolbar();
        break;
      case 'copy':
        // 复制对象
        if (activeObject.type === 'activeSelection') {
          copyActiveSelection(activeObject);
        } else {
          activeObject.clone((cloned) => {
            cloned.set({
              left: cloned.left + 10,
              top: cloned.top + 10,
              evented: true,
            });
            editor.add(cloned);
            editor.setActiveObject(cloned);
            removeActionToolbar();
          });
        }
        break;
      case 'toggle-visibility':
        // 切换可见性
        activeObject.set('visible', !activeObject.visible);
        break;
    }
    editor.renderAll();
    saveState();
  }
};
//位置信息、颜色更新
const handleUpdateObject = (updates) => {
  if (!editor) return;
  const activeObject = editor.getActiveObject();
  if (activeObject) {
    Object.keys(updates).forEach(key => {
      activeObject.set(key, updates[key]);
    });
    editor.renderAll();
    saveState();
  }
};
//居中类操作
const handleAlignObject = (type) => {
  if (!editor) return;

  const activeObject = editor.getActiveObject();
  if (activeObject) {
    // 确保对象使用中心作为变换原点
    activeObject.set({
      originX: 'center',
      originY: 'center'
    });
    switch (type) {
      case 'horizontally-center':
        activeObject.set({
          left: editor.width / 2
        });
        break;
      case 'vertical-center':
        activeObject.set({
          top: editor.height / 2
        });
        break;
      case 'center':
        activeObject.set({
          left: editor.width / 2,
          top: editor.height / 2
        });
        break;
    }
    editor.renderAll();
    saveState();
  }
};
// 复制多选组合
function copyActiveSelection(activeSelection) {
  activeSelection?.clone((cloned) => {
    // 再次进行克隆，处理选择多个对象的情况
    cloned.clone((clonedObj) => {
      editor.discardActiveObject();
      if (clonedObj.left === undefined || clonedObj.top === undefined) return;

      // 将克隆的画布重新赋值
      clonedObj.canvas = editor;
      // 设置位置信息
      clonedObj.set({
        left: clonedObj.left + 10, // 使用10px偏移量
        top: clonedObj.top + 10,
        evented: true,
      });

      clonedObj.forEachObject((obj) => {
        editor.add(obj);
      });
      editor.setActiveObject(clonedObj);
    });
  });
}
//-----------------------------------上方菜单栏操作-----------------------------------
// 定义历史栈
let historyStack = reactive([]);
let currentIndex = ref(0);
let isUndoRedoOperation = ref(false);// 用于判断是否是撤销或重做操作
let isBackDisabled = ref(false);// 用于判断是否禁用回退按钮
// 撤销一步
const back = () => {
  if (currentIndex.value > 0) {
    isUndoRedoOperation.value = true;
    currentIndex.value--;
    const previous = historyStack[currentIndex.value];
    editor.loadFromJSON(previous, () => {
      editor.renderAll();
      isUndoRedoOperation.value = false;
    });
  } else {
    isUndoRedoOperation.value = true;
    editor.clear().renderAll();
    isBackDisabled.value = true;
    currentIndex.value = -1;
    isUndoRedoOperation.value = false;
  }
};
// 前进一步
const forward = () => {
  if (currentIndex.value < historyStack.length - 1) {
    isUndoRedoOperation.value = true;
    currentIndex.value++;
    const next = historyStack[currentIndex.value];
    editor.loadFromJSON(next, () => {
      editor.renderAll();
      isBackDisabled.value = false;
      isUndoRedoOperation.value = false;
    });
  }
};
// 重做
const reset = () => {
  editor.clear().renderAll();
  historyStack = [];
  currentIndex.value = -1;
};
// 预览
const urlList = reactive([])
const preview = ref(false)
const handlePreview = () => {
  removeActionToolbar();
  editor.setBackgroundColor('#ffffff');
  const dataUrl = editor.toDataURL({ format: 'png', multiplier: 1 });

  urlList.length = 0; // 清空数组
  urlList.push(dataUrl)
  preview.value = true;
};
// 保存png并发给后端
const savePng = (type) => {
  //设置白色背景
  editor.setBackgroundColor('#fff');
  let dataUrl  = editor.toDataURL({
    format: 'png',
    multiplier: 1
  });
  
  if(type === 'png'){
    var tmpLink = document.createElement('a');
    tmpLink.download = 'image.png';
    tmpLink.href = dataUrl;
    document.body.appendChild(tmpLink);
    tmpLink.click();
    document.body.removeChild(tmpLink);
  }

  return dataUrl;
};
//保存json和图片
const save = async () => {
  if (!editor) return;
  const canvasData = editor.toJSON();
  const jsonString = JSON.stringify(canvasData, null, 2);//2代表缩进的空格
  
  const dataUrl = savePng('url');
  const [header, base64] = dataUrl.split(',');
  const binary = atob(base64);
  const array = new Uint8Array(binary.length);
  for (let i = 0; i < binary.length; i++) {
    array[i] = binary.charCodeAt(i);
  }
  const file = new File([array], 'my-image.png', { type: 'image/png' });

  let formData = new FormData();
  formData.append('file', file);
  formData.append('processId', props.operationId);
  formData.append('fabricJson', jsonString);
  formData.append('versionId', props.versionId);
  formData.append('vehicleModelId', props.carModelId);
  
  try{
    await fabricApi.uploadJson(formData);
    message.success("保存成功！");
    Bus.emit("updateInformation");     //保存成功后更新状态
    Bus.emit('updatePlanningTreeData');//通知更新树
  }catch(e){
    console.error("保存出错了", e);
  }


  // const blob = new Blob([jsonString], { type: 'application/json' });
  // // 创建下载链接
  // const url = URL.createObjectURL(blob);
  // const link = document.createElement('a');
  // link.href = url;
  // link.download = '画布.json';
  // document.body.appendChild(link);
  // link.click();
  // document.body.removeChild(link);
  // URL.revokeObjectURL(url);
}
//退出
const emit = defineEmits(['exit']);
const exit = () => {
  Modal.confirm({
    title: '若未点击保存，新的数据将不会被保留，确认要退出吗？',
    onOk() {
      removeActionToolbar();
      emit('exit');
      // 通知刷新fabricUrl
      Bus.emit('queryFabricUrl', props.operationId);
    },
    onCancel() {},
  });
};
//-----------------------------------右键操作栏-----------------------------------
// 显示操作栏
const showActionToolbar = (e) => {
  removeActionToolbar();
  const target = editor.getActiveObject();
  if(!target){
    return;
  }
  //如果鼠标右键位置不在选中对象的范围内，也不显示操作栏
  const pointer = editor.getPointer(e.e);
  if(!target.containsPoint(pointer)){
    return;
  }

  // 获取选中对象的位置信息
  const canvasCoords = editor.getElement().getBoundingClientRect();// 获取画布的坐标

  // 创建操作栏容器
  const toolbar = document.createElement('div');
  toolbar.id = 'action-toolbar';
  toolbar.style.position = 'absolute';
  toolbar.style.left = (canvasCoords.left + e.pointer.x * currentScale.value)+ 'px';
  toolbar.style.top = (canvasCoords.top + e.pointer.y * currentScale.value)+ 'px';
  toolbar.style.backgroundColor = '#000';
  toolbar.style.color = '#fff';
  toolbar.style.border = '1px solid #ccc';
  toolbar.style.borderRadius = '4px';
  toolbar.style.fontSize = '12px';
  toolbar.style.zIndex = '1000';
  toolbar.style.whiteSpace = 'nowrap';
  toolbar.style.display = 'flex';
  toolbar.style.flexDirection = 'column';
  toolbar.style.gap = '2px';
  toolbar.style.padding = '5px';
  toolbar.style.cursor = 'pointer';

  // 禁用操作栏右键默认事件
  toolbar.addEventListener('contextmenu', (e) => {
    e.preventDefault();
  });

  // 创建下载按钮（仅当目标是图片时显示）
  const downloadBtn = document.createElement('div');
  if (target.type === 'image' || (target.src && typeof target.src === 'string')) {
    downloadBtn.textContent = '下载';
    downloadBtn.style.padding = '4px 8px';
    downloadBtn.style.borderRadius = '2px';
    downloadBtn.addEventListener('click', () => {
      // 创建一个临时的a标签用于下载
      const link = document.createElement('a');
      // 如果是Fabric图片对象，获取其原始源
      let imageUrl = '';
      if (target.type === 'image') {
        // 如果是Fabric图片对象，转换为数据URL
        imageUrl = target.toDataURL({
          format: 'png',
          quality: 1
        });
      } else if (target.src) {
        imageUrl = target.src;
      }

      if (imageUrl) {
        link.href = imageUrl;
        link.download = 'image.png';
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
      }
      removeActionToolbar();
    });
    downloadBtn.addEventListener('mouseenter', () => {
      downloadBtn.style.backgroundColor = '#1677ff';
    });
    downloadBtn.addEventListener('mouseleave', () => {
      downloadBtn.style.backgroundColor = '#000';
    });
  }

  // 创建删除按钮
  const deleteBtn = document.createElement('div');
  deleteBtn.textContent = '删除';
  deleteBtn.style.padding = '4px 8px';
  deleteBtn.style.borderRadius = '2px';
  deleteBtn.addEventListener('click', () => {
    if (target.type === 'activeSelection') {
      let targets = target.getObjects();
      editor.discardActiveObject();
      targets.map((item) => editor.remove(item));
    } else {
      editor.remove(target);
    }
    removeActionToolbar();
    editor.renderAll();
    saveState(); // 保存状态到历史记录
  });
  deleteBtn.addEventListener('mouseenter', () => {
    deleteBtn.style.backgroundColor = '#1677ff';
  });
  deleteBtn.addEventListener('mouseleave', () => {
    deleteBtn.style.backgroundColor = '#000';
  });

  // 创建复制按钮
  const copyBtn = document.createElement('div');
  copyBtn.textContent = '复制';
  copyBtn.style.padding = '4px 8px';
  copyBtn.style.borderRadius = '2px';
  copyBtn.addEventListener('click', () => {
    if (target.type === 'activeSelection') {
      copyActiveSelection(target);
    } else {
      target.clone((cloned) => {
        cloned.set({
          left: cloned.left + 10,
          top: cloned.top + 10,
          evented: true,
        });
        editor.add(cloned);
        editor.setActiveObject(cloned);
        removeActionToolbar();
        editor.renderAll();
        saveState(); // 保存状态到历史记录
      });
    }
  });
  copyBtn.addEventListener('mouseenter', () => {
    copyBtn.style.backgroundColor = '#1677ff';
  });
  copyBtn.addEventListener('mouseleave', () => {
    copyBtn.style.backgroundColor = '#000';
  });

  // 创建置顶按钮
  const bringToFrontBtn = document.createElement('div');
  bringToFrontBtn.textContent = '置顶';
  bringToFrontBtn.style.padding = '4px 8px';
  bringToFrontBtn.style.borderRadius = '2px';
  bringToFrontBtn.addEventListener('click', () => {
    target.bringToFront();
    removeActionToolbar();
    editor.discardActiveObject();
    editor.renderAll();
    saveState(); // 保存状态到历史记录
  });
  bringToFrontBtn.addEventListener('mouseenter', () => {
    bringToFrontBtn.style.backgroundColor = '#1677ff';
  });
  bringToFrontBtn.addEventListener('mouseleave', () => {
    bringToFrontBtn.style.backgroundColor = '#000';
  });

  // 创建置底按钮
  const sendToBackBtn = document.createElement('div');
  sendToBackBtn.textContent = '置底';
  sendToBackBtn.style.padding = '4px 8px';
  sendToBackBtn.style.borderRadius = '2px';
  sendToBackBtn.addEventListener('click', () => {
    target.sendToBack();
    removeActionToolbar();
    editor.discardActiveObject();
    editor.renderAll();
    saveState(); // 保存状态到历史记录
  });
  sendToBackBtn.addEventListener('mouseenter', () => {
    sendToBackBtn.style.backgroundColor = '#1677ff';
  });
  sendToBackBtn.addEventListener('mouseleave', () => {
    sendToBackBtn.style.backgroundColor = '#000';
  });

  // 创建下移一层按钮
  const sendBackwardsBtn = document.createElement('div');
  sendBackwardsBtn.textContent = '下移一层';
  sendBackwardsBtn.style.padding = '4px 8px';
  sendBackwardsBtn.style.borderRadius = '2px';
  sendBackwardsBtn.addEventListener('click', () => {
    editor.sendBackwards(target, true); // 第二个参数为true表示限制在同类型对象间移动
    removeActionToolbar();
    editor.discardActiveObject();
    editor.renderAll();
    saveState(); // 保存状态到历史记录
  });
  sendBackwardsBtn.addEventListener('mouseenter', () => {
    sendBackwardsBtn.style.backgroundColor = '#1677ff';
  });
  sendBackwardsBtn.addEventListener('mouseleave', () => {
    sendBackwardsBtn.style.backgroundColor = '#000';
  });

  // 创建上移一层按钮
  const bringForwardBtn = document.createElement('div');
  bringForwardBtn.textContent = '上移一层';
  bringForwardBtn.style.padding = '4px 8px';
  bringForwardBtn.style.borderRadius = '2px';
  bringForwardBtn.addEventListener('click', () => {
    editor.bringForward(target, true); // 第二个参数为true表示限制在同类型对象间移动
    removeActionToolbar();
    editor.discardActiveObject();
    editor.renderAll();
    saveState(); // 保存状态到历史记录
  });
  bringForwardBtn.addEventListener('mouseenter', () => {
    bringForwardBtn.style.backgroundColor = '#1677ff';
  });
  bringForwardBtn.addEventListener('mouseleave', () => {
    bringForwardBtn.style.backgroundColor = '#000';
  });


  if (target.type === 'activeSelection') {
    // 添加按钮到工具栏
    toolbar.appendChild(deleteBtn);
    toolbar.appendChild(copyBtn);
    // toolbar.appendChild(bringToFrontBtn);
    // toolbar.appendChild(sendToBackBtn);
    // toolbar.appendChild(bringForwardBtn);
    // toolbar.appendChild(sendBackwardsBtn);
  } else {
    // 添加按钮到工具栏
    toolbar.appendChild(downloadBtn);
    toolbar.appendChild(deleteBtn);
    toolbar.appendChild(copyBtn);
    toolbar.appendChild(bringToFrontBtn);
    toolbar.appendChild(sendToBackBtn);
    toolbar.appendChild(bringForwardBtn);
    toolbar.appendChild(sendBackwardsBtn);
  }

  // 添加到页面
  document.body.appendChild(toolbar);
}
// 移除操作栏
const removeActionToolbar = () => {
  const existingToolbar = document.getElementById('action-toolbar');
  if (existingToolbar) {
    document.body.removeChild(existingToolbar);
  }
}
//-----------------------------------左侧菜单栏：添加图标-----------------------------------
// 拖拽经过画布时的处理
const handleDragOver = (event) => {
  event.preventDefault();
  event.dataTransfer.dropEffect = 'copy';
};
// 拖拽图标释放到画布时的处理
const handleDrop = (event) => {
  event.preventDefault();

  try {
    const dragData = event.dataTransfer.getData('application/json');
    if (dragData) {
      const parsedData = JSON.parse(dragData);

      if (parsedData.type === 'icon') {
        const pointer = editor.getPointer(event);

        console.log('parsedData.url',parsedData.url);
        // 创建图标对象
        parseImgUrl(parsedData.url, pointer.x, pointer.y,150, 150,'true');
        editor.renderAll();
        saveState();
      }
    }
  } catch (error) {
    console.error('处理拖拽数据时出错:', error);
  }
};
// 点击添加图标
const addIcon = (icon) => {
  parseImgUrl(icon.url, editor.width / 2, editor.height / 2, 150, 150, 'true');
}
//-----------------------------------左侧菜单栏：添加元素-----------------------------------

//添加不同类型的元素
const addMoreType = (card) => {
  switch (card) {
    case "画笔":
      addPanit();
      break;
    case "本地图片":
      addImage();
      break;
    case "JSON":
      parseJson();
      break;
    case "H1":
      addH1();
      break;
    case "文本":
      addText();
      break;
    case "长方形":
      addDrawRect();
      break;
    case "圆形":
      addDrawCircle();
      break;
    case "直线":
      addLine();
      break;
    case "箭头":
      addArrow();
      break;
  }
}
//关闭画笔、直线箭头、长方形圆形模式
const closePanit = () => {
  editor.isDrawingMode = false;
  isPanit.value = false;
}
const closeLineArrow = () => {
  isDrawingLine.value = false;
  isDrawingArrow.value = false;
}
const closeRectCircle = () => {
  isDrawingRect.value = false;
  isDrawingCircle.value = false;
}
//画笔
const isPanit = ref(false);
function addPanit() {
  closeLineArrow();
  closeRectCircle();
  //开启可控制状态
  toggleObjectInteractivity(true);
  isPanit.value = !isPanit.value;
  editor.isDrawingMode = isPanit.value;
  if (editor.isDrawingMode) {
    editor.freeDrawingBrush = new fabric.PencilBrush(editor);
    editor.freeDrawingBrush.color = '#000'; // 设置画笔颜色
    editor.freeDrawingBrush.width = 4; // 设置画笔粗细
  }
}
//监听粘贴事件：图片、文字
const handlePaste = async(e) => {
  // 检查事件目标是否是输入框。a-textarea
  const target = e.target;
  if (target.tagName === 'INPUT' || 
      target.tagName === 'TEXTAREA' || 
      target.contentEditable === 'true') {
    return;
  }
  e.preventDefault();
  const clipboardData = e.clipboardData;
  if (!clipboardData) return;
  const items = clipboardData.items;

  for (let i = 0; i < items.length; i++) {
    const item = items[i];

    // 处理图片
    if (item.type.indexOf('image') !== -1) {
      const file = item.getAsFile();

      // 替换为url
      const formData = new FormData();
      formData.append('file', file);
      const res = await fabricApi.uploadImg(formData);
      await parseImgUrl(res, editor.width / 2, editor.height / 2);
    }

    // 处理文本
    if (item.type === 'text/plain') {
      item.getAsString(function (text) {
        const textObject = parseIText(text, editor.width / 2, editor.height / 2);
        editor.add(textObject);
        editor.renderAll();
        saveState();
      });
    }
  }
}
// 添加本地图片
const addImage = async() => {
  closePanit();
  closeLineArrow();
  closeRectCircle();
  //开启可控制状态
  toggleObjectInteractivity(true);

  const fileInput = document.createElement('input');
  fileInput.type = 'file';
  fileInput.accept = 'image/*';

  // 替换为url
  
  fileInput.onchange = async (e) => {
    const file = e.target.files[0];
    const formData = new FormData();
    formData.append('file', file);
    try {
      const res = await fabricApi.uploadImg(formData);
      await parseImgUrl(res, editor.width / 2, editor.height / 2);
    } catch (error) {
      console.error('上传失败:', error);
    }
  };
  fileInput.click();

  // 监听文件选择事件
  // fileInput.onchange = (e) => {
  //   const file = e.target.files[0];
  //   if (!file) return;
  //   const reader = new FileReader();
  //   // 读取文件完成后的回调
  //   reader.onload = (event) => {
  //     // 使用fabric.Image.fromURL创建图片对象
  //     fabric.Image.fromURL(event.target.result, (img) => {
  //       // 设置图片属性
  //       img.set({
  //         left: editor.width / 2,
  //         top: editor.height / 2
  //       });

  //       // 添加到画布
  //       editor.add(img);
  //       editor.renderAll();
  //     });
  //   };
  //   // 读取文件为DataURL
  //   reader.readAsDataURL(file);
  // };
  // // 触发文件选择对话框
  // fileInput.click();
}
// 解析json文件
const parseJson = () => {
  const fileInput = document.createElement('input');
  fileInput.type = 'file';
  fileInput.accept = '.json';
  fileInput.onchange = async (e) => {
    const file = e.target.files[0];
    try {
      const jsonString = await file.text();
      const jsonData = JSON.parse(jsonString);
      editor.clear();
      editor.loadFromJSON(jsonData, () => {
        editor.renderAll();
        saveState();
      });
    } catch (error) {
      console.error('解析JSON文件时出错:', error);
    }
  };
  fileInput.click();
}
//H1
const addH1 = () => {
  closePanit();
  closeLineArrow();
  closeRectCircle();
  //开启可控制状态
  toggleObjectInteractivity(true);
  // const textObject =parseIText('H1言辞先储物柜对此户次维护和成为率', editor.width / 2, editor.height / 2, 40, 50, "#cc1818", 1000);
  const textObject =parseIText('H1', editor.width / 2, editor.height / 2, 0, 50);
  editor.add(textObject);
  editor.renderAll();
  saveState();
}
//文本
const addText = () => {
  closePanit();
  closeLineArrow();
  closeRectCircle();
  //开启可控制状态
  toggleObjectInteractivity(true);
  const textObject = parseIText('文本(双击编辑)', editor.width / 2, editor.height / 2);
  editor.add(textObject);
  editor.renderAll();
  saveState();
}
// 绘制 长方形、圆形的相关变量--------------------------------------------------
const isDrawing = ref(false);
const isDrawingRect = ref(false);
const isDrawingCircle = ref(false);
const drawType = ref('');
let shape;
let startPoint = null;
// 鼠标自由绘制长方形
const addDrawRect = () => {
  closePanit();
  closeLineArrow();
  isDrawingCircle.value = false;
  isDrawingRect.value = !isDrawingRect.value;
  drawType.value = 'rect';
  // 开始绘制时禁用其他对象的交互
  toggleObjectInteractivity(!isDrawingRect.value);
}
// 鼠标自由绘制圆形
const addDrawCircle = () => {
  closePanit();
  closeLineArrow();
  isDrawingRect.value = false;
  isDrawingCircle.value = !isDrawingCircle.value;
  drawType.value = 'circle';
  // 开始绘制时禁用其他对象的交互
  toggleObjectInteractivity(!isDrawingCircle.value);
}
// 控制对象交互性的函数
const toggleObjectInteractivity = (enable) => {
  const objects = editor.getObjects();
  objects.forEach(obj => {
    obj.selectable = enable;
    obj.evented = enable;
  });
  editor.renderAll();
};
// 鼠标按下事件（统一处理矩形和圆形）
const onRectMouseDown = (options) => {
  if (!isDrawingRect.value && !isDrawingCircle.value) return;
  isDrawing.value = true;

  const pointer = editor.getPointer(options);
  startPoint = pointer;

  // 先初始化一个shape
  if (drawType.value === 'rect') {
    // 创建临时矩形
    shape = new fabric.Rect({
      left: startPoint.x,
      top: startPoint.y,
      rx: 5,
      ry: 5,
      fill: null,
      strokeWidth: 3,
      stroke: '#ff0000'
    });
  } else if (drawType.value === 'circle') {
    // 创建临时圆形（椭圆）
    shape = new fabric.Ellipse({
      left: startPoint.x,
      top: startPoint.y,
      rx: 0,
      ry: 0,
      fill: null,
      strokeWidth: 3,
      stroke: '#ff0000',
    });
  }
};
// 鼠标移动事件（统一处理矩形和圆形）
const onRectMouseMove = (options) => {
  if (!isDrawing.value) return;
  editor.remove(shape);//每次移动都要remove之前的

  const pointer = editor.getPointer(options);
  const minX = Math.min(pointer.x, startPoint.x);
  const minY = Math.min(pointer.y, startPoint.y);
  const width = Math.abs(pointer.x - startPoint.x);
  const height = Math.abs(pointer.y - startPoint.y);

  if (drawType.value === 'rect') {
    shape.set({
      left: minX,
      top: minY,
      width: width,
      height: height,
      fill: null,
      selectable: false
    });
  } else if (drawType.value === 'circle') {
    // 对于圆形，rx 和 ry 分别是椭圆的 x 和 y 半径
    shape.set({
      left: minX,
      top: minY,
      rx: width / 2,
      ry: height / 2,
      fill: null,
      selectable: false
    });
  }

  const distance = calculateDistance(startPoint.x,startPoint.y,pointer.x,pointer.y )
  if(distance>50){
    editor.add(shape);//只添加最后一个
    editor.renderAll();
  }
};
// 鼠标抬起事件（统一处理矩形和圆形）
const onRectMouseUp = (options) => {
  if (!isDrawing.value) return;
  isDrawing.value = false;
  const pointer = editor.getPointer(options);
  const distance = calculateDistance(startPoint.x,startPoint.y,pointer.x,pointer.y )
  if(distance>50){
    saveState(); // 保存历史
  }
  // 绘制结束后恢复其他对象的交互性
  toggleObjectInteractivity(isDrawing.value);
};
// 绘制 直线、箭头的相关变量-----------------------------------------------------
const isDrawingLine = ref(false);
const isDrawingArrow = ref(false);
const startX = ref(0), startY = ref(0);
const endX = ref(0), endY = ref(0);
let shape1;
// 绘制可拖拽的直线
const addLine = () => {
  closePanit();
  closeRectCircle();
  isDrawingArrow.value = false;
  isDrawingLine.value = !isDrawingLine.value;
  drawType.value = 'line';
  // 开始绘制时禁用其他对象的交互
  toggleObjectInteractivity(!isDrawingLine.value);
}
// 绘制可拖拽的箭头
function addArrow() {
  closePanit();
  closeRectCircle();
  isDrawingLine.value = false;
  isDrawingArrow.value = !isDrawingArrow.value;
  drawType.value = 'arrow';
  // 开始绘制时禁用其他对象的交互
  toggleObjectInteractivity(!isDrawingArrow.value);
}
// 鼠标按下事件（直线 & 箭头）
const onLineMouseDown = (options) => {
  if (!isDrawingLine.value && !isDrawingArrow.value) return;

  isDrawing.value = true;
  const pointer = editor.getPointer(options);
  startX.value = pointer.x;
  startY.value = pointer.y;

  // 先初始化一个shape1: 创建临时线（所有类型共用）
  shape1 = new fabric.Line([startX.value, startY.value], {
    stroke: '#ff0000',
    fill: null
  });
};
// 鼠标移动事件（直线 & 箭头）
const onLineMouseMove = (options) => {
  if (!isDrawing.value) return;

  const pointer = editor.getPointer(options);
  endX.value = pointer.x;
  endY.value = pointer.y;

  editor.remove(shape1);//移除之前绘制的临时线条，然后再重新绘制新的线条
  // 更新临时线终点
  if (drawType.value === 'line') {
    shape1 = parseLine([startX.value, startY.value, endX.value, endY.value])
    shape1.selectable = false;
  }
  // 如果是箭头，动态替换为带箭头的 Path
  if (drawType.value === 'arrow') {
    shape1 = parsePath({startX:startX.value,startY:startY.value,endX:endX.value,endY:endY.value})
    shape1.selectable = false;
  }

  const distance = calculateDistance(startX.value,startY.value,endX.value,endY.value )
  if(distance > 10){
    editor.add(shape1);
    editor.renderAll();
  }

};
// 鼠标抬起事件（直线 & 箭头）
const onLineMouseUp = (options) => {
  if (!isDrawing.value) return;
  isDrawing.value = false;

  const pointer = editor.getPointer(options);
  endX.value = pointer.x;
  endY.value = pointer.y;
  const distance = calculateDistance(startX.value,startY.value,endX.value,endY.value )
  if(distance>10){
    saveState(); // 保存历史
  }
  toggleObjectInteractivity(isDrawing.value);
};
// 计算移动距离
const calculateDistance = (startX, startY, endX, endY)=>{
  const dx = endX - startX;
  const dy = endY - startY;
  const distance = Math.sqrt(dx * dx + dy * dy);
  return distance;
}
</script>
<style lang="less" scope>
.box {
  display: flex;
  width: 100%;
  height: 100%;
}

.left {
  width: 15%;
  padding: 40px 10px 40px 20px;
  background-color: #fff;
  box-shadow: 2px 0 20px rgba(0, 0, 0, 0.1);
}

.right {
  width: 15%;
  padding: 40px 10px;
  background-color: #fff;
  box-shadow: 2px 0 20px rgba(0, 0, 0, 0.1);
}

.main {
  flex: 1;
  // height: 100%;
  margin-left: 10px;
  margin-right: 10px;
  display: flex;
  flex-direction: column;
  overflow: hidden;


  .top {
    width: 100%;
    padding: 5px 0px;
    background-color: #fff;
    box-shadow: 0px 3px 20px rgba(0, 0, 0, 0.1);
    align-items: center;
    justify-content: center;
  }

  .canvas-main {
    display: flex;
    justify-content: center;
    align-items: center;
    flex: 1;
    margin-top: 10px;
    background-color: #fff;
    background-image:
      repeating-linear-gradient(0deg, #f0f0f0dc 0, #f0f0f0dc 2px, transparent 1px, transparent 20px),
      repeating-linear-gradient(90deg, #f0f0f0dc 0, #f0f0f0dc 2px, transparent 1px, transparent 20px);
    position: relative;
    overflow: hidden;

    #canvas-container{
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%) scale(0.4);
      transition: transform 0.2s ease;
    }

    #canvas {
      background-color: #fff;
      box-shadow: 3px 3px 50px rgba(0, 0, 0, 0.1);
    }

    .canvas-size{
      position: absolute;
      right: 10px;
      bottom: 10px;
    }
  }
}
</style>
<template>
  <div class="right-container">
    <Divider plain orientation="left">快捷操作</Divider>
    <div class="bg-item">
      <a-tooltip title="锁定" placement="bottom" v-if="!isGroup">
        <a-button type="text" @click="lockObject" size="middle">
          <template #icon v-if="props.selectedInfo.lockMovementX"><LockOutlined /></template>
          <template #icon v-else><UnlockOutlined /></template>
        </a-button>
      </a-tooltip>
      <a-tooltip title="删除" placement="bottom">
        <a-button type="text" @click="deleteObject" size="middle">
          <template #icon><DeleteOutlined /></template>
        </a-button>
      </a-tooltip>
      <a-tooltip title="复制" placement="bottom">
        <a-button type="text" @click="copyObject" size="middle">
          <template #icon><CopyOutlined /></template>
        </a-button>
      </a-tooltip>
      <a-tooltip title="隐藏" placement="bottom">
        <a-button type="text" @click="toggleVisibility" size="middle">
          <template #icon v-if="props.selectedInfo.visible"><EyeOutlined /></template>
          <template #icon v-else><EyeInvisibleOutlined /></template>
        </a-button>
      </a-tooltip>
    </div>
    <Divider plain orientation="left">居中</Divider>
    <div class="bg-item">
      <a-tooltip title="水平居中" placement="bottom">
        <a-button type="text" @click="handleHorizontallyCenter" size="middle">
          <template #icon><BorderHorizontalOutlined /></template>
        </a-button>
      </a-tooltip>
      <a-tooltip title="水平垂直居中" placement="bottom">
        <a-button type="text" @click="handleCenter" size="middle">
          <template #icon><BorderInnerOutlined /></template>
        </a-button>
      </a-tooltip>
      <a-tooltip title="垂直居中" placement="bottom">
        <a-button type="text" @click="handleVerticalCenter" size="middle">
          <template #icon><BorderVerticleOutlined /></template>
        </a-button>
      </a-tooltip>
    </div>
    <Divider plain orientation="left" v-if="!isGroup && props.selectedInfo.fill">填充颜色</Divider>
    <div class="bg-item" v-if="!isGroup && props.selectedInfo.fill">
      <a-tooltip placement="top" color="#fff">
        <template #title>
          <color-picker
            v-model:value="baseAttr.fill"
            :modes="['纯色']"
            @change="colorChange"
            @nativePick="dropColor"
          />
        </template>
        <div class="color-bar" :style="{ background: baseAttr.fill }"></div>
      </a-tooltip>
    </div>
    <Divider plain orientation="left" v-if="!isGroup && props.selectedInfo.stroke">颜色</Divider>
    <div class="bg-item" v-if="!isGroup && props.selectedInfo.stroke">
      <a-tooltip placement="top" color="#fff">
        <template #title>
          <color-picker
            v-model:value="baseAttr.stroke"
            :modes="['纯色']"
            @change="strokeColorChange"
            @nativePick="strokeDropColor"
          />
        </template>
        <div class="color-bar" :style="{ background: baseAttr.stroke }"></div>
      </a-tooltip>
    </div>
    <Divider plain orientation="left">位置信息</Divider>
    <div class="bg">
      <a-input-number v-model:value="position.x" addon-before="X轴" @change="updatePosition" style="margin-right: 10px;"/>
      <a-input-number v-model:value="position.y" addon-before="Y轴" @change="updatePosition"/>
    </div>
    <Divider plain orientation="left" v-if="props.selectedInfo.type == 'textbox'">字体大小</Divider>
    <div class="bg" v-if="props.selectedInfo.type == 'textbox'">
      <a-input-number v-model:value="size.fontSize" addon-before="大小" addon-after="px" @change="updateFontSize"/>
    </div>
  </div>
</template>

<script setup>
import { onMounted, reactive, ref, watch, computed } from 'vue';
import { Divider } from 'ant-design-vue';
import { LockOutlined,UnlockOutlined, DeleteOutlined, CopyOutlined, EyeInvisibleOutlined,EyeOutlined, BorderInnerOutlined, BorderVerticleOutlined, BorderHorizontalOutlined} from '@ant-design/icons-vue';
// import colorPicker from '../color-picker/index.vue';
import colorPicker from './color-picker/index.vue';

const emit = defineEmits(['update-object','align-object','object-operation']);
const props = defineProps({
  selectedInfo: {
    type: Object,
    default: () => ({})
  }
});

// 判断是否为组合
const isGroup = computed(()=>{
  return  Array.isArray(props.selectedInfo._objects)
})

// ----------------------------------------快捷操作----------------------------------------
const lockObject = () => {
  emit('object-operation', { type: 'lock' });
};

const deleteObject = () => {
  emit('object-operation', { type: 'delete' });
};

const copyObject = () => {
  emit('object-operation', { type: 'copy' });
};

const toggleVisibility = () => {
  emit('object-operation', { type: 'toggle-visibility' });
};

// ----------------------------------------居中类操作----------------------------------------
// 水平居中
const handleHorizontallyCenter = () => {
  emit('align-object', 'horizontally-center');
};

// 垂直居中
const handleVerticalCenter = () => {
  emit('align-object', 'vertical-center');
};

// 水平垂直居中
const handleCenter = () => {
  emit('align-object', 'center');
};

// ----------------------------------------位置与颜色、尺寸----------------------------------------
// 位置信息
const position = reactive({
  x: 0,
  y: 0
});
// 位置更新
const updatePosition = () => {
  emit('update-object', { 
    left: position.x, 
    top: position.y 
  });
};
// 字体大小
const size = reactive({
  fontSize: 16
});
// 字体大小更新
const updateFontSize = () => {
  emit('update-object', { 
    fontSize: size.fontSize
  });
};
//颜色
const baseAttr = reactive({
  fill: '#ffffffff',
  stroke: '#000',
});
// 填充颜色改变
const colorChange = (value) => {
  let updatedValue = {};
  const color = String(value.color).replace('NaN', '');
  if (value.mode === '纯色') {
    updatedValue = { fill: color };
  }
  emit('update-object', updatedValue);
};
// 填充颜色改变
const dropColor = (value) => {
  colorChange(value);
};
// 笔触颜色改变
const strokeColorChange = (value) => {
  let updatedValue = {};
  const color = String(value.color).replace('NaN', '');
  if (value.mode === '纯色') {
    updatedValue = { stroke: color };
  }
  emit('update-object', updatedValue);
};
// 笔触颜色改变
const strokeDropColor = (value) => {
  strokeColorChange(value);
};

// 监听传入的被选中的对象
watch(() => props.selectedInfo, (newInfo) => {
  if (newInfo && Object.keys(newInfo).length > 0) {

    console.log("newInfo选中对象",newInfo);
    
    // 更新位置信息
    position.x = newInfo.left || 0;
    position.y = newInfo.top || 0;
    
    // 更新填充颜色（如果存在）
    if (newInfo.fill) {
      baseAttr.fill = newInfo.fill;
    }
    if (newInfo.stroke) {
      baseAttr.stroke = newInfo.stroke;
    }
    if (newInfo.fontSize) {
      size.fontSize = newInfo.fontSize;
    }
  } else {
    // 如果没有选中对象，重置所有值
    position.x = 0;
    position.y = 0;
    baseAttr.fill = '#ffffffff';
    baseAttr.stroke = '#000';
    size.fontSize = 16;
  }
}, { immediate: true, deep: true });

</script>
<style scoped lang='less'>
.right-container{
  width: 100%;
  height: 100%;

  .bg-item{
    padding: 10px;
    display: flex;
    justify-content: space-between;
    border-radius: 5px;
    background: #f6f7f9;
  
  }
  .bg{
    padding: 10px;
    display: flex;
    justify-content: space-between;
    border-radius: 5px;
  }

  .color-bar {
    height: 30px;
    width: 100%;
    cursor: pointer;
    border: 2px solid #f6f7f9;
  }
}
</style>
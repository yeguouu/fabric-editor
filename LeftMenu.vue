<template>
    <div class="left-container">
        <a-tabs v-model:activeKey="activeKey" class="test">
            <a-tab-pane key="1" tab="元素">
                <div class="block" v-for="(item, index) in menuTitleList" :key="index">
                    <div class="top">
                        <div class="menu-title">{{ item.title }}</div>
                        <div class="line"></div>
                    </div>
                    <div class="card-container">
                        <div class="card" :class="{ 'selected': selectedCard === card }" v-for="(card, cardIndex) in item.cardList" :key="cardIndex" @click="addMoreType(card)">{{ card }}</div>
                    </div>
                </div>
            </a-tab-pane>
            <a-tab-pane key="2" tab="图标" force-render >
                <a-collapse accordion ghost v-model:activeKey="activeIconKey" class="test">
                    <a-collapse-panel 
                        v-for="(item, index) in iconList" 
                        :key="index" 
                        :header="item.title"
                    >
                        <div class="card-container icon-container">
                            <span 
                                v-for="(icon, iconIndex) in item.icons" 
                                :key="iconIndex"
                                class="icon iconfont" 
                                :class="icon.class"
                                draggable="true"
                                @click="addIcon(icon)"
                                @dragstart="onIconDragStart($event, icon)"
                               
                            ></span>
                            <!-- 占位元素 -->
                            <div  v-for="i in 4" :key="i" style="height: 0;width:60px;"></div>
                        </div>
                    </a-collapse-panel>
                </a-collapse>
            </a-tab-pane>
            <a-tab-pane key="3" tab="零件信息">
              <div class="part-item" v-for="(item, index) in partInfo" :key="index">
                  <div class="part-field"><strong>零件编号:</strong> {{ item.partCode }}</div>
                  <div class="part-field"><strong>零件名称:</strong> {{ item.partName }}</div>
                  <div class="part-field"><strong>BOM行标识:</strong> {{ item.bomLineId }}</div>
                  <div class="part-field"><strong>工序零件数量:</strong> {{ item.processQuantity }}</div>
                  <div class="part-field"><strong>使用规则:</strong> {{ item.usageRule }}</div>
                  <div class="part-field"><strong>使用规则描述:</strong> {{ item.usageRuleDesc }}</div>
                  <Divider plain orientation="left" style="margin: 8px 0px;"/>
              </div>
            </a-tab-pane>
        </a-tabs>
    </div>
</template>
<script setup>
import { inject,getCurrentInstance, reactive, ref, onMounted, onUnmounted } from 'vue';
import { Divider } from 'ant-design-vue';
import {operationApi} from "/@/api/finalAssembly/operationApi.js";
const { appContext } = getCurrentInstance();
const { Bus } = appContext.config.globalProperties;

const activeKey = ref('1');// 当前激活的标签页的 key
const activeIconKey = ref('0');// 当前激活的icon折叠面板的 key
const emit = defineEmits(['addMoreType', 'addIcon']);

// -----------------------------------零件信息-----------------------------------
const partInfo = ref([]); 
const queryPartInfo=async(operationId)=>{
  const res = await operationApi.queryByOperationIdPartInfo(operationId);
  console.log("零件信息33",res.data);
  partInfo.value = Array.isArray(res.data) ? res.data : [];
}
onMounted(()=>{
  Bus.on('queryPartInfo', queryPartInfo)
})
onUnmounted(()=>{
  Bus.off('queryPartInfo', queryPartInfo)
})
// -----------------------------------元素菜单数据-----------------------------------
let menuTitleList = reactive();
menuTitleList = [
    { title: '画笔', cardList: ["画笔"] },
    { title: '图片', cardList: ["本地图片", "JSON"] },
    { title: '文字', cardList: ["H1", "文本"] },
    { title: '形状', cardList: ["长方形", "圆形"] },
    { title: '线段', cardList: [ "直线", "箭头"] },
]
 // 记录当前选中的卡片
const selectedCard = ref(null);
// 点击元素菜单项
const addMoreType = (card) => {
    selectedCard.value = selectedCard.value === card ? null : card;
    emit('addMoreType', card);
}

// -----------------------------------定义图标列表-----------------------------------
const iconList = ref([
  {
    title: '操作类图标',
    // 将图片的前缀从 http://pcp-service.x-peng.com:9000/ 替换为 /minio-api/
    // 在生产环境(https)中无法访问http://pcp-service.x-peng.com:9000/，但后端通过nginx代理/minio-api/路径可以访问这些图片
    icons: [
      { name: 'icon-caozuolei1', class: 'icon-caozuolei1', unicode: '\ue60f', url: '/minio-api/part-icon/操作类1.png' },
      { name: 'icon-caozuolei2', class: 'icon-caozuolei2', unicode: '\ue60a', url: '/minio-api/part-icon/操作类2.png' },
      { name: 'icon-caozuolei3', class: 'icon-caozuolei3', unicode: '\ue609', url: '/minio-api/part-icon/操作类3.png' },
      { name: 'icon-caozuolei4', class: 'icon-caozuolei4', unicode: '\ue60d', url: '/minio-api/part-icon/操作类4.png' },
      { name: 'icon-caozuolei5', class: 'icon-caozuolei5', unicode: '\ue613', url: '/minio-api/part-icon/操作类5.png' },
      { name: 'icon-caozuolei6', class: 'icon-caozuolei6', unicode: '\ue614', url: '/minio-api/part-icon/操作类6.png' },
      { name: 'icon-caozuolei7', class: 'icon-caozuolei7', unicode: '\ue61e', url: '/minio-api/part-icon/操作类7.png' },
      { name: 'icon-caozuolei8', class: 'icon-caozuolei8', unicode: '\ue61f', url: '/minio-api/part-icon/操作类8.png' },
      { name: 'icon-caozuolei9', class: 'icon-caozuolei9', unicode: '\ue62b', url: '/minio-api/part-icon/操作类9.png' },
      { name: 'icon-caozuolei10', class: 'icon-caozuolei10', unicode: '\ue60b', url: '/minio-api/part-icon/操作类10.png' },
      { name: 'icon-caozuolei11', class: 'icon-caozuolei11', unicode: '\ue608', url: '/minio-api/part-icon/操作类11.png' },
      { name: 'icon-caozuolei12', class: 'icon-caozuolei12', unicode: '\ue62e', url: '/minio-api/part-icon/操作类12.png' },
      { name: 'icon-caozuolei13', class: 'icon-caozuolei13', unicode: '\ue632', url: '/minio-api/part-icon/操作13.png' },
    ]
  },
  {
    title: '零件类图标',
    icons: [
      { name: 'icon-lingjianlei1', class: 'icon-lingjianlei1', unicode: '\ue617', url: '/minio-api/part-icon/零件类1.png' },
      { name: 'icon-lingjianlei2', class: 'icon-lingjianlei2', unicode: '\ue615', url: '/minio-api/part-icon/零件类2.png' },
      { name: 'icon-lingjianlei3', class: 'icon-lingjianlei3', unicode: '\ue625', url: '/minio-api/part-icon/零件类3.png' },
      { name: 'icon-lingjianlei4', class: 'icon-lingjianlei4', unicode: '\ue61a', url: '/minio-api/part-icon/零件类4.png' },
      { name: 'icon-lingjianlei5', class: 'icon-lingjianlei5', unicode: '\ue612', url: '/minio-api/part-icon/零件类5.png' },
      { name: 'icon-lingjianlei6', class: 'icon-lingjianlei6', unicode: '\ue629', url: '/minio-api/part-icon/零件类6.png' },
      { name: 'icon-lingjianlei7', class: 'icon-lingjianlei7', unicode: '\ue616', url: '/minio-api/part-icon/零件类7.png' },
      { name: 'icon-lingjianlei8', class: 'icon-lingjianlei8', unicode: '\ue60e', url: '/minio-api/part-icon/零件类8.png' },
      { name: 'icon-lingjianlei9', class: 'icon-lingjianlei9', unicode: '\ue610', url: '/minio-api/part-icon/零件类9.png' },
      { name: 'icon-lingjianlei10', class: 'icon-lingjianlei10', unicode: '\ue60c', url: '/minio-api/part-icon/零件类10.png' },
      { name: 'icon-lingjianlei11', class: 'icon-lingjianlei11', unicode: '\ue621', url: '/minio-api/part-icon/零件类11.png' },
      { name: 'icon-lingjianlei12', class: 'icon-lingjianlei12', unicode: '\ue631', url: '/minio-api/part-icon/零件类12.png' },
      { name: 'icon-lingjianlei13', class: 'icon-lingjianlei13', unicode: '\ue620', url: '/minio-api/part-icon/零件类13.png' },
      { name: 'icon-lingjianlei14', class: 'icon-lingjianlei14', unicode: '\ue626', url: '/minio-api/part-icon/零件类14.png' },
    ]
  },
  {
    title: '标注类图标',
    icons: [
      { name: 'icon-biaozhulei1', class: 'icon-biaozhulei1', unicode: '\ue62d', url: '/minio-api/part-icon/标注类1.png' },
      { name: 'icon-biaozhulei2', class: 'icon-biaozhulei2', unicode: '\ue62f', url: '/minio-api/part-icon/标注类2.png' },
      { name: 'icon-biaozhulei3', class: 'icon-biaozhulei3', unicode: '\ue619', url: '/minio-api/part-icon/标注类3.png' },
      { name: 'icon-biaozhulei4', class: 'icon-biaozhulei4', unicode: '\ue633', url: '/minio-api/part-icon/标注类4.png' },
      { name: 'icon-biaozhulei5', class: 'icon-biaozhulei5', unicode: '\ue635', url: '/minio-api/part-icon/标注类5.png' },
      { name: 'icon-biaozhulei6', class: 'icon-biaozhulei6', unicode: '\ue627', url: '/minio-api/part-icon/标注类6.png' },
    ]
  },
  {
    title: '操作指示类图标',
    icons: [
      { name: 'icon-caozuozhishilei1', class: 'icon-caozuozhishilei1', unicode: '\ue628', url: '/minio-api/part-icon/操作指示类1.png' },
      { name: 'icon-caozuozhishilei2', class: 'icon-caozuozhishilei2', unicode: '\ue63b', url: '/minio-api/part-icon/操作指示类2.png' },
      { name: 'icon-caozuozhishilei3', class: 'icon-caozuozhishilei3', unicode: '\ue634', url: '/minio-api/part-icon/操作指示类3.png' },
      { name: 'icon-caozuozhishilei4', class: 'icon-caozuozhishilei4', unicode: '\ue61c', url: '/minio-api/part-icon/操作指示类4.png' },
      { name: 'icon-caozuozhishilei5', class: 'icon-caozuozhishilei5', unicode: '\ue637', url: '/minio-api/part-icon/操作指示类5.png' },
      { name: 'icon-caozuozhishilei6', class: 'icon-caozuozhishilei6', unicode: '\ue62a', url: '/minio-api/part-icon/操作指示类6.png' },
      { name: 'icon-caozuozhishilei7', class: 'icon-caozuozhishilei7', unicode: '\ue611', url: '/minio-api/part-icon/操作指示类7.png' },
      { name: 'icon-caozuozhishilei8', class: 'icon-caozuozhishilei8', unicode: '\ue61d', url: '/minio-api/part-icon/操作指示类8.png' },
      { name: 'icon-caozuozhishilei9', class: 'icon-caozuozhishilei9', unicode: '\ue61b', url: '/minio-api/part-icon/操作指示类9.png' },
    ]
  },
  {
    title: '零件标号类图标',
    icons: [
      { name: 'icon-lingjianbiaohaolei1', class: 'icon-lingjianbiaohaolei1', unicode: '\ue62c', url: '/minio-api/part-icon/零件标号类1.png' },
      { name: 'icon-lingjianbiaohaolei2', class: 'icon-lingjianbiaohaolei2', unicode: '\ue63c', url: '/minio-api/part-icon/零件标号类2.png' },
      { name: 'icon-lingjianbiaohaolei3', class: 'icon-lingjianbiaohaolei3', unicode: '\ue607', url: '/minio-api/part-icon/零件标号类3.png' },
      { name: 'icon-lingjianbiaohaolei4', class: 'icon-lingjianbiaohaolei4', unicode: '\ue622', url: '/minio-api/part-icon/零件标号类4.png' },
      { name: 'icon-lingjianbiaohaolei5', class: 'icon-lingjianbiaohaolei5', unicode: '\ue618', url: '/minio-api/part-icon/零件标号类5.png' },
      { name: 'icon-lingjianbiaohaolei6', class: 'icon-lingjianbiaohaolei6', unicode: '\ue63a', url: '/minio-api/part-icon/零件标号类6.png' },
    ]
  },
  {
    title: '特殊符号图标',
    icons: [
      { name: 'icon-teshufuhao1', class: 'icon-teshufuhao1', unicode: '\ue639', url: '/minio-api/part-icon/特殊符号1.png' },
      { name: 'icon-teshufuhao2', class: 'icon-teshufuhao2', unicode: '\ue606', url: '/minio-api/part-icon/特殊符号2.png' },
      { name: 'icon-teshufuhao3', class: 'icon-teshufuhao3', unicode: '\ue636', url: '/minio-api/part-icon/特殊符号3.png' },
      { name: 'icon-teshufuhao4', class: 'icon-teshufuhao4', unicode: '\ue638', url: '/minio-api/part-icon/特殊符号4.png' },
    ]
  },
  {
    title: '修改标记类图标',
    icons: [
      { name: 'icon-xiugaibiaojilei1', class: 'icon-xiugaibiaojilei1', unicode: '\ue623', url: '/minio-api/part-icon/修改标记类1.png' },
      { name: 'icon-xiugaibiaojilei2', class: 'icon-xiugaibiaojilei2', unicode: '\ue624', url: '/minio-api/part-icon/修改标记类2.png' },
      { name: 'icon-xiugaibiaojilei3', class: 'icon-xiugaibiaojilei3', unicode: '\ue63d', url: '/minio-api/part-icon/修改标记类3.png' },
      { name: 'icon-xiugaibiaojilei4', class: 'icon-xiugaibiaojilei4', unicode: '\ue63e', url: '/minio-api/part-icon/修改标记类4.png' },
      { name: 'icon-xiugaibiaojilei5', class: 'icon-xiugaibiaojilei5', unicode: '\ue630', url: '/minio-api/part-icon/修改标记类5.png' },
    ]
  }
]);
// 点击添加图标
const addIcon = (icon) => {
  emit('addIcon', icon);
};
// 拖拽
const onIconDragStart = (event,icon) => {
  // 设置拖拽数据
  event.dataTransfer.setData('text/plain', icon.name);
  event.dataTransfer.setData('application/json', JSON.stringify({
    type: 'icon',
    name: icon.name,
    unicode: icon.unicode,
    url: icon.url
  }));
  event.dataTransfer.effectAllowed = 'copy';
};
</script>
<style lang="less" scope>
.left-container {
    display: flex;
    flex-direction: column;

    .test{
        .ant-collapse-item{
            .ant-collapse-header{
                .ant-collapse-header-text{
                    flex: none;
                }
            }
            .ant-collapse-content{
                .ant-collapse-content-box{
                    padding: 0 !important;
                    background-color: #f6f7f9;
                }
            }
        }
    }
    

    .top {
        display: flex;
        align-items: center;
        justify-content: center;
        height: 40px;

        .menu-title {
            // width: 60px;
            // margin-left: 10px;
            text-align: center;
            line-height: 40px;
            font-size: 14px;
        }

        .line {
            flex: 1;
            height: 1px;
            background-color: #f6f6f6;;
        }
    }

    .card-container {
        // height: 90px;
        // padding: 5px;
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 5px;

        .card {
            min-width: 60px;
            height: 60px;
            padding: 5px;
            // margin-right: 5px;
            cursor: pointer;
            background-color: #f6f6f6;
            border-radius: 5px;
            text-align: center;
            line-height: 50px;
        }
        .card:hover {
            background-color: #edf9ff;
        }
        .selected {
            background-color: #d8d8d8;
        }

        .icon{
            font-size: 36px;
            height: 60px;
            width: 60px;
            padding: 0px 10px;
            border-radius: 5px;
        }

        .icon:hover {
            background-color: #d8d8d8;
        }
    }

    .icon-container{
        justify-content: space-between;
    }
}
</style>
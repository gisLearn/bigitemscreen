<template>
  <main class="station-list-wrap">
    <ul class="station-list" v-if="typhoonNum">
      <li class="station-list-item" v-for="item in stationList[typhoonNum].station" :key="item.name">
        <div class="station-info-wrap">
          <div class="station-info">
            <span class="station-name">{{ item.name }}</span>
            <span class="station-value">{{ item.value }}</span>
          </div>
          <div class="station-location">经度：{{ Number(item.longitude).toFixed(3) }},纬度：{{ Number(item.latitude).toFixed(3) }}</div>
        </div>
      </li>
    </ul>
  </main>
</template>

<script setup>
import axios from 'axios'
const props = defineProps({
  typhoonNum: { type: String, default: '' }
})
const stationList = ref([])
onMounted(() => {
  getStationList()
})
let getStationList = () => {
  axios.get(`./data/station.json`).then(res => { 
    stationList.value = res.data.data
  })
}
</script>

<style lang="scss" scoped>
.station-list-wrap {
  height: calc(100vh - 720px);
  overflow-y: scroll;
  .station-list {
    .station-list-item {
      color: #ffffff;
      font-size: 14px;
      margin-bottom: 20px;
      display: flex;
      &:before {
        content: "";
        display: inline-block;
        width: 18px;
        height: 22px;
        background: url('~@/assets/image/screen/address.png');
        background-size: 18px 22px;
        margin-right: 10px;
      }
      .station-info-wrap {
        flex: 1;
        .station-info {
          display: flex;
          align-items: center;
          justify-content: space-between;
          line-height:20px;
          margin-bottom: 10px;
          .station-value {
            color: #18fefe;
            font-size: 16px;
          }
        }
        .station-location {
          display: flex;
          justify-content: flex-start;
        }
      }
    }
  }
}
</style>
<template>
  <div class="ground">
    <div class="index_content_line">
      <div class="index_content" style="margin-top: -30px;">
        <div class="part1">
          <div class="Main_Title">
            <div class="tool1_title">
              <a>프로세서 중심으로 살펴보세요.</a>
            </div>
            <div class="tool1_semi">
              <a>프로세서 목록을 통해, 프로세서의 상세 정보를 확인하세요.</a>
            </div>
          </div>

          <div class="index_button_line1">
            <div class="button_content1">
              <div class="Module_Layout_1">
                <div class="Module_Layout_1_1" style="width: 1314px;">
                  <div class="Module_Layout_1_1_1" style="width: 1309px;">
                    <div class="Module_Layout_1_1_1_title">
                      <div class="Module_Layout_1_1_1_title_0">
                        <a style="font-size: 18px;">P</a>
                      </div>
                      <div class="Module_Layout_1_1_1_title_1">
                        <a class="Module_Layout_1_1_1_title_00" href="/cpus-jquery">프로세서 탐색</a>
                      </div>
                      <div class="Module_Layout_1_1_1_title_2">
                        <a class="Module_Layout_1_1_1_title_00_ToBase" href="/base">자세히</a>
                      </div>
                    </div>
                  </div>

                  <div class="Module_Layout_1_1_2" style="width: 1309px; padding-left: 40px;">
                    <div class="Module1_start" style="width: 600px;">
                      <div class="Total_Count" @click="go('/mdi/page1/page1_list.php')">
                        <div class="Total_Count_Amount">
                          <a href="/cpus-fetch">{{ summary.totalCpuCount }}</a>
                        </div>
                        <div class="Total_Count_Processor">
                          <a>프로세서</a>
                        </div>
                      </div>
                      <div class="Hot_Items1">
                        <div class="Hot_Items2_1">
                          <div class="Hot_Items2_1_1">
                            <a>실시간 인기 프로세서</a>
                          </div>
                        </div>
                        <div class="Hot_Items2_2">
                          <div class="Hot_Items2_2_1">
                            <!-- hot-cpus 자리 -->
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="Module1_start_slider">
                      <!-- cpu-slider 자리 -->
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="part2">
          <div class="Main_Title" style="margin-top: -30px;">
            <div class="tool1_title">
              <a>디바이스를 탐색할 수 있습니다.</a>
            </div>
            <div class="tool1_semi">
              <a>디바이스 목록을 통해, 디바이스의 상세 정보를 확인하세요.</a>
            </div>
          </div>

          <div class="index_button_line1">
            <div class="button_content1">
              <div class="Module_Layout_1">
                <div class="Module_Layout_1_1" style="width: 1314px;">
                  <div class="Module_Layout_1_1_1" style="width: 1309px;">
                    <div class="Module_Layout_1_1_1_title">
                      <div class="Module_Layout_1_1_1_title_0">
                        <a style="font-size: 18px;">D</a>
                      </div>
                      <div class="Module_Layout_1_1_1_title_1">
                        <a class="Module_Layout_1_1_1_title_00" href="/devices">디바이스 탐색</a>
                      </div>
                      <div class="Module_Layout_1_1_1_title_2">
                        <a class="Module_Layout_1_1_1_title_00_ToBase" href="/base#Module_Layout_1_device">자세히</a>
                      </div>
                    </div>
                  </div>

                  <div class="Module_Layout_1_1_2" style="width: 1309px; padding-left: 40px;">
                    <div class="Module1_start" style="width: 600px;">
                      <div class="Total_Count" style="margin-right: 40px; margin-left: -20px;" @click="go('/mdi/page2/page2_list.php')">
                        <div class="Total_Count_Amount">
                          <a href="/devices">{{ summary.totalDeviceCount }}</a>
                        </div>
                        <div class="Total_Count_Device">
                          <a>디바이스</a>
                        </div>
                      </div>
                      <div class="Hot_Items2">
                        <div class="Hot_Items2_1">
                          <div class="Hot_Items2_1_1">
                            <a>실시간 인기 디바이스</a>
                          </div>
                        </div>
                        <div class="Hot_Items2_2">
                          <div class="Hot_Items2_2_1">
                            <!-- hot-devices 자리 -->
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="Module1_start_slider">
                      <!-- device-slider 자리 -->
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const go = (url) => {
  window.location.href = url
}

const summary = ref({
  totalCpuCount: 0,
  totalDeviceCount: 0,
  hotCpuList: [],
  hotDeviceList: []
})

onMounted(async () => {
  try {
    const res = await axios.get('http://localhost:8083/api/main/summary')
    
    summary.value = res.data
  } catch (error) {
    console.error('API 호출 실패:', error)
  }
})
</script>

<style>
@import '../assets/css/main_header.css';
@import '../assets/css/user.css';
@import '../assets/css/index/index_body_index.css';
@import '../assets/css/index/index-slick-cpu.css';
@import '../assets/css/index/index-slick-device.css';
</style>

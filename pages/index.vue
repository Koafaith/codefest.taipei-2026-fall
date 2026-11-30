<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue';
import { Disclosure, DisclosureButton, DisclosurePanel } from '@headlessui/vue';
import { Swiper, SwiperSlide } from 'swiper/vue';
import { Navigation, Pagination } from 'swiper/modules';
import 'swiper/css';
import 'swiper/css/pagination';
import type { News } from '~/interfaces/news.interface';
import type { JudgeList } from '~/interfaces/judge.interface';
import type { PastVideo, PastWinningTeam } from '~/interfaces/past.interface';
import type { Sponsor } from '~/interfaces/sponsor.interface';
import { useDialogStore } from '~/stores/dialogStore';
import { ROUTE_PATHS } from '~/constants/routes';
import { DIALOG_NAMES } from '~/constants/dialogs';

const dialogStore = useDialogStore();
const { activeDialog } = storeToRefs(dialogStore);

const { tm } = useI18n();
const runtimeConfig = useRuntimeConfig();

const headerHeight = ref(0);
const bannerHeight = ref('100vh');

/** 評審列表 */
const judgeList = computed<JudgeList[]>(() => {
  const data = tm('rules.judges').list;
  return Array.isArray(data) ? data : Object.values(data); // 轉換 Object 為 Array
});

/** 重要時程 */
const scheduleList = computed(() => {
  const data = tm('schedule.list');
  return Array.isArray(data) ? data : Object.values(data); // 轉換 Object 為 Array
});
/** 選中的重要時程 */
const activeSchedule = ref(scheduleList.value[0]);

/** 最新消息列表 */
const newsList = computed<News[]>(() => {
  const data = tm('news.list');
  return Array.isArray(data) ? data : Object.values(data); // 轉換 Object 為 Array
});
/** 目前顯示的最新消息 */
const availableNews = computed(() => {
  let filtered = newsList.value.filter((item: News) => item.available);

  // 關鍵字搜尋
  if (newsKeyword.value) {
    const keyword = newsKeyword.value.toLowerCase();
    filtered = filtered.filter(
      (item: News) =>
        item.title.toLowerCase().includes(keyword) || item.date.toLowerCase().includes(keyword)
    );
  }

  // 時間篩選
  if (newsTimeFilter.value !== 'all') {
    const now = new Date();
    const filterDate = new Date();
    switch (newsTimeFilter.value) {
      case 'week':
        filterDate.setDate(now.getDate() - 7);
        break;
      case 'month':
        filterDate.setMonth(now.getMonth() - 1);
        break;
      case 'year':
        filterDate.setFullYear(now.getFullYear() - 1);
        break;
    }
    filtered = filtered.filter(
      (item: News) => new Date(item.date).getTime() >= filterDate.getTime()
    );
  }

  // 排序
  filtered.sort((a: News, b: News) => {
    const dateA = new Date(a.date).getTime();
    const dateB = new Date(b.date).getTime();
    return newsSort.value === 'newest' ? dateB - dateA : dateA - dateB;
  });

  return filtered;
});
/** 選中的最新消息 */
const activeNews = ref<News | null>(null);

/** 參賽回顧 */
const winningTeamList = computed<PastWinningTeam[]>(() => {
  const data = tm('past.winning_teams.list');
  return Array.isArray(data) ? data : Object.values(data); // 轉換 Object 為 Array
});

/**
 * 參賽回顧 - 當前頁數
 */
const pastCurrentPage = ref(1);
/**
 * 參賽回顧 - 每次顯示影片數量
 */
const pastSlidesPerPage = 3;
/**
 * 參賽回顧 - 總頁數
 */

const pastTotalPages = computed(() => Math.ceil(winningTeamList.value.length / pastSlidesPerPage));

const currentScheduleIndex = computed(() =>
  scheduleList.value.findIndex(tab => tab.id === activeSchedule.value.id)
);

// 監聽 Swiper 變更時，更新 `pastCurrentPage`
// eslint-disable-next-line @typescript-eslint/no-explicit-any
const onPastSlideChange = (event: any) => {
  // console.log(event);
  if (event) {
    pastCurrentPage.value = Math.ceil(event.realIndex / pastSlidesPerPage) + 1;
  }
};

/** 感謝單位 */
const sponsorList = computed<Sponsor[]>(() => {
  const data = tm('sponsor.list');
  return Array.isArray(data) ? data : Object.values(data); // 轉換 Object 為 Array
});

/** 輪播一份內容至少要有幾張，才不會比容器窄、在 -50% 接回時露出空白 */
const MARQUEE_MIN_ITEMS_PER_HALF = 6;

/** 輪播的「一份」內容：單位太少時先自我重複補滿 */
const marqueeHalfList = computed(() => {
  const originalList = sponsorList.value;
  if (!originalList.length) return [];

  const repeat = Math.ceil(MARQUEE_MIN_ITEMS_PER_HALF / originalList.length);
  return Array.from({ length: repeat }, () => originalList).flat();
});

const duplicatedSponsorList = computed(() => {
  // 重複 2 次內容以確保無縫循環（動畫移動 -50% 剛好一份距離）
  const halfList = marqueeHalfList.value;
  return [...halfList, ...halfList];
});

// 每張圖固定 8 秒，圖片數量等比縮放，確保速度一致
const marqueeAnimationDuration = computed(() => `${8 * marqueeHalfList.value.length}s`);

// 存放距離
const tabToContentDistance = ref(0);
// 存放高度
const tabHeight = ref(0);

const now = ref(Date.now());
let nowTimer: ReturnType<typeof setInterval> | null = null;

const isRegistrationClosed = computed(() => {
  const deadlineString = tm('schedule.apply_count_down');
  const deadline = new Date(deadlineString);
  if (isNaN(deadline.getTime())) {
    console.warn(
      `Invalid deadline date string from i18n: "${deadlineString}". Assuming registration is not closed.`
    );
    return false;
  }
  return now.value > deadline.getTime();
});

const openApplyDialog = () => {
  if (isRegistrationClosed.value) return;
  dialogStore.openDialog(DIALOG_NAMES.APPLY);
};

/** 選中的獲獎團隊 */
const activeWinningTeam = ref<PastWinningTeam | null>(null);

onMounted(() => {
  calculateBannerHeight();
  calculateDistance();

  window.addEventListener('resize', () => {
    calculateBannerHeight();
    calculateDistance();
  });

  nowTimer = setInterval(() => {
    now.value = Date.now();
  }, 1000);
});

onUnmounted(() => {
  window.removeEventListener('resize', () => {
    calculateBannerHeight();
    calculateDistance();
  });
  if (nowTimer) clearInterval(nowTimer);
});

const calculateBannerHeight = () => {
  const header = document.querySelector('header');
  const controlbar = document.querySelector('.controlbar');
  if (header && controlbar) {
    const headerRect = header.getBoundingClientRect();
    const controlbarRect = controlbar.getBoundingClientRect();
    headerHeight.value = headerRect.height;
    const availableHeight = window.innerHeight - headerRect.height - controlbarRect.height + 20;
    bannerHeight.value = `${availableHeight}px`;
  }
};

const calculateDistance = () => {
  nextTick(() => {
    const activeTab = document.querySelector('.schedule-tab');
    const rightContent = document.querySelector('.right-content'); // 右側內容區

    if (activeTab && rightContent) {
      const tabRect = activeTab.getBoundingClientRect();
      const contentRect = rightContent.getBoundingClientRect();
      tabToContentDistance.value = parseFloat((contentRect.left - tabRect.right).toFixed(2));
      tabHeight.value = parseFloat(tabRect.height.toFixed(2));
    }
  });
};

const showPopup = (activeNews?: News) => {
  if (activeNews?.id === 2) {
    if (window.dataLayer) {
      // console.log('popup_view', window.dataLayer);
      window.dataLayer.push({
        event: 'popup_view',
        popup_name: 'newsletter_modal',
      });
    }
  }
};

/** 最新消息排序 */
const newsSort = ref('newest');
/** 最新消息時間篩選 */
const newsTimeFilter = ref('all');
/** 最新消息關鍵字 */
const newsKeyword = ref('');
</script>

<template>
  <div>
    <!-- 第1幀 - Hero Banner -->
    <section
      class="hero-banner flex flex-col h-full 2xl:px-0 p-5 relative"
      :style="{ '--banner-height': bannerHeight }"
    >
      <!-- 外框：最大寬度 1440；未達 1440 時由 section 的 padding 產生左右留白 -->
      <div class="hero-banner-frame w-full max-w-[1440px] mx-auto flex flex-1">
        <!-- 外框線：淺色底上用主色深藍把 banner 框出來 -->
        <div class="border border-primary-500 flex flex-1">
          <div class="text-white flex-1 flex items-center justify-center text-center bg-tp">
            <!-- 標題與競賽日期／地點已包含在底圖中，這裡只留報名按鈕 -->
            <div class="hero-banner-cta">
              <AtomButton
                v-kb-focus="{ id: 'index-button-1-2', x: 1, y: 2 }"
                class="min-w-60"
                :icon-type="isRegistrationClosed ? null : 'arrow'"
                :disabled="isRegistrationClosed"
                @click="openApplyDialog"
                @keydown.enter.prevent="openApplyDialog"
              >
                {{ isRegistrationClosed ? '報名截止' : '立即報名' }}
              </AtomButton>
            </div>
          </div>
        </div>
      </div>
    </section>
    <AtomSectionDecoration class="lg:block hidden" />
    <AtomSectionDecoration class="lg:hidden" />
    <!-- 第2幀 - 參賽回顧 -->
    <template v-if="tm('past').available">
      <div class="lg:flex justify-start hidden">
        <MoleculeSectionNav active-nav-name="past" :focus-y="30" />
      </div>
      <section id="past" class="content-section 2xl:p-0 p-5">
        <div class="border border-primary-500 relative">
          <div>
            <p class="section-title font-fusion-pixel">參賽回顧</p>
            <div class="lg:p-10 p-6 border-b border-b-white">
              <!-- 影片列表 -->
              <!-- pc swiper -->
              <div class="hidden lg:block">
                <Swiper
                  :modules="[Navigation, Pagination]"
                  :slides-per-view="3"
                  :slides-per-group="3"
                  :space-between="20"
                  :loop="false"
                  :direction="'horizontal'"
                  :navigation="{
                    nextEl: '.past-swiper-button-next', // 下一則
                    prevEl: '.past-swiper-button-prev', // 上一則
                  }"
                  @slide-change="onPastSlideChange"
                >
                  <SwiperSlide v-for="(group, index) in winningTeamList" :key="index">
                    <div :key="group.id">
                      <a
                        v-kb-focus="{
                          id: `index-video-${index + 1}-31`,
                          x: index + 1,
                          y: 31,
                        }"
                        href="#"
                        class="m-1 inline-block border border-primary-500 p-2"
                        @click.prevent="
                          activeWinningTeam = group;
                          dialogStore.openDialog(DIALOG_NAMES.WINNING_TEAM);
                        "
                      >
                        <div class="video-box relative">
                          <img
                            :src="group.thumbnail"
                            class="w-full h-full object-cover transition-all duration-300 group-hover:brightness-75"
                            alt=""
                          />
                          <!-- 播放按鈕 -->
                          <!-- <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">
                            <img src="@/assets/images/icons/play.png" width="40" alt="play_btn" />
                          </div> -->
                        </div>
                        <div class="flex justify-between items-center mt-2 text-lg text-white">
                          <span>{{ group.ranking }} | {{ group.team_name }}</span>
                          <span>
                            <img
                              src="@/assets/images/icons/primary-right-arrow.svg"
                              width="24"
                              alt=""
                            />
                          </span>
                        </div>
                      </a>
                    </div>
                  </SwiperSlide>
                </Swiper>
              </div>
              <!-- mobile -->
              <div class="lg:hidden block">
                <div
                  v-for="(group, index) in winningTeamList.slice(0, 3)"
                  :key="index"
                  class="mb-8"
                >
                  <a
                    href="#"
                    class="block border border-primary-500 p-2"
                    @click.prevent="
                      activeWinningTeam = group;
                      dialogStore.openDialog(DIALOG_NAMES.WINNING_TEAM);
                    "
                  >
                    <div class="video-box relative">
                      <img
                        :src="group.thumbnail"
                        class="w-full h-full object-cover transition-all duration-300 group-hover:brightness-75"
                        alt=""
                      />
                      <!-- 播放按鈕 -->
                      <!-- <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">
                        <div
                          class="w-16 h-16 bg-white rounded-full flex items-center justify-center shadow-[0_0_6px]"
                        >
                          <span class="text-black text-4xl font-bold">▶</span>
                        </div>
                      </div> -->
                    </div>
                    <div class="flex justify-between items-center mt-2 text-lg text-white">
                      <span>{{ group.ranking }} | {{ group.team_name }}</span>
                      <span>→</span>
                    </div>
                  </a>
                </div>
              </div>
            </div>
            <div
              v-if="pastTotalPages > 1"
              class="hidden lg:block py-4 px-10 border-b border-b-white"
            >
              <!-- 分頁控制 -->
              <div class="flex justify-end items-center space-x-2 text-white font-px437">
                <button
                  v-kb-focus="{
                    id: `index-video-1-32`,
                    x: 1,
                    y: 32,
                  }"
                  class="past-swiper-button-prev"
                >
                  <img
                    src="@/assets/images/icons/primary-down-arrow.svg"
                    alt="arrow"
                    width="14"
                    class="rotate-90"
                  />
                </button>
                <span>&nbsp;{{ pastCurrentPage }} / {{ pastTotalPages }}&nbsp;</span>
                <button
                  v-kb-focus="{
                    id: `index-video-2-32`,
                    x: 2,
                    y: 32,
                  }"
                  class="past-swiper-button-next"
                >
                  <img
                    src="@/assets/images/icons/primary-down-arrow.svg"
                    alt="arrow"
                    width="14"
                    class="-rotate-90"
                  />
                </button>
              </div>
            </div>
            <div class="flex justify-between items-center p-10 bg-[#edf7fe]">
              <!-- 文字區塊 (lg 以上才顯示) -->
              <div class="hidden lg:block flex-1">
                <p class="font-px437 text-white typing-container">READ MORE COMPETITIONS：VIEW⭢</p>
              </div>

              <!-- 按鈕區塊 -->
              <div
                class="w-full lg:w-auto flex flex-nowrap justify-center lg:justify-end space-x-8"
              >
                <AtomButton
                  v-kb-focus="{
                    id: `index-video-1-33`,
                    x: 1,
                    y: 33,
                  }"
                  :to="ROUTE_PATHS.PAST"
                  :icon-type="'arrow'"
                  class="min-w-60"
                >
                  查看更多
                </AtomButton>
              </div>
            </div>
          </div>
        </div>
      </section>
      <AtomSectionDecoration />
    </template>
    <!-- 第3幀 - 競賽規則 -->
    <template v-if="tm('rules').available">
      <div class="lg:flex justify-end hidden">
        <MoleculeSectionNav active-nav-name="rules" :focus-y="3" />
      </div>
      <section id="rules" class="content-section 2xl:p-0 p-5">
        <div class="border border-primary-500 relative">
          <div>
            <p class="section-title font-fusion-pixel">
              {{ tm('rules.section_title') }}
            </p>
            <div class="text-white p-10 text-center border-b border-b-white">
              <p class="whitespace-pre-wrap">{{ tm('rules.description') }}</p>
            </div>
            <div class="grid lg:grid-cols-5 grid-cols-1 border-b border-b-white">
              <div class="lg:col-span-3 lg:p-16 p-4 lg:border-r lg:border-r-white">
                <div class="relative">
                  <!-- desktop 背景圖 -->
                  <img
                    src="@/assets/images/img-rules-bg.svg"
                    class="lg:w-2/3 w-[95%] lg:block hidden"
                    alt="背景圖"
                  />
                  <!-- desktop image -->
                  <img
                    src="@/assets/images/img-rules.png"
                    class="absolute top-[12%] left-[12%] right-0 lg:block hidden"
                    :style="{ width: 'calc(100% - 12%)' }"
                    alt="程式儀表板大黑客松宣傳圖"
                  />
                  <!-- mobile 背景圖 -->
                  <img
                    src="@/assets/images/img-rules-bg-mobile.svg"
                    class="lg:w-2/3 w-[95%] lg:hidden block"
                    alt="背景圖"
                  />
                  <!-- mobile image -->
                  <img
                    src="@/assets/images/img-rules-mobile.png"
                    class="absolute top-[10%] left-[16%] lg:hidden block"
                    :style="{ width: 'calc(100% - 16%)' }"
                    alt="程式儀表板大黑客松宣傳圖"
                  />
                  <!-- desktop noise1 -->
                  <img
                    class="lg:block hidden rules-noise rules-noise--1"
                    src="@/assets/images/rules-noise1.svg"
                    alt="noise"
                  />
                  <!-- desktop noise2 -->
                  <img
                    class="lg:block hidden rules-noise rules-noise--2"
                    src="@/assets/images/rules-noise2.svg"
                    alt="noise"
                  />
                </div>
              </div>

              <div class="lg:col-span-2 lg:p-10 p-4">
                <div class="text-white leading-loose mb-6">
                  <p class="text-xl text-center my-4">
                    {{ tm('rules.content_title') }}
                  </p>
                  <p class="whitespace-pre-wrap">{{ tm('rules.content') }}</p>
                </div>
                <div class="flex lg:justify-start justify-between space-x-4">
                  <a
                    v-for="(btn, index) in tm('rules.buttons')"
                    :key="index"
                    v-kb-focus="{
                      id: `index-rules-${index + 1}-4`,
                      x: index + 1,
                      y: 4,
                    }"
                    :href="btn.link"
                    target="_blank"
                    class="connect-btn font-px437"
                  >
                    {{ btn.name }}
                  </a>
                </div>
              </div>
            </div>
            <div
              class="flex flex-col lg:flex-row justify-between items-center lg:p-10 p-4 bg-[#edf7fe]"
            >
              <!-- 文字區塊 (lg 以上才顯示) -->
              <div class="hidden lg:block flex-1">
                <p class="font-px437 text-white typing-container">
                  LEARN MORE OR JOIN NOW? ( Y / N )
                </p>
              </div>

              <!-- 按鈕區塊 -->
              <div
                class="w-full lg:w-auto flex flex-nowrap justify-center lg:justify-end space-x-8"
              >
                <AtomButton
                  v-kb-focus="{
                    id: `index-rules-button-1-5`,
                    x: 1,
                    y: 5,
                  }"
                  :to="ROUTE_PATHS.RULES"
                  :icon-type="'arrow'"
                  class="min-w-60"
                >
                  瞭解詳情
                </AtomButton>
                <!-- <AtomButton
                  v-kb-focus="{
                    id: `index-rules-button-2-5`,
                    x: 2,
                    y: 5,
                  }"
                  :icon-type="isRegistrationClosed ? null : 'arrow'"
                  :disabled="isRegistrationClosed"
                  class="w-1/2 lg:w-auto lg:min-w-60"
                  @click="dialogStore.openDialog(DIALOG_NAMES.APPLY)"
                  @keydown.enter.prevent="dialogStore.openDialog(DIALOG_NAMES.APPLY)"
                >
                  {{ isRegistrationClosed ? '報名截止' : '立即報名' }}
                </AtomButton> -->
              </div>
            </div>

            <!-- 評審介紹 -->
            <div v-if="tm('rules.judges').available" class="judge border-t border-t-white">
              <div class="judge">
                <div class="p-10">
                  <p class="font-fusion-pixel text-2xl text-white text-center">本屆評審介紹</p>
                </div>

                <template v-for="(item, index) in judgeList" :key="index">
                  <Disclosure v-slot="{ open }" :default-open="true">
                    <DisclosureButton
                      v-kb-focus="{
                        id: `index-rules-judge-1-${index + 6}`,
                        x: 1,
                        y: index + 6,
                      }"
                      class="w-full flex items-center justify-between p-2 border-t border-b border-t-white border-b-white"
                    >
                      <p class="text-white text-center font-fusion-pixel mx-auto">
                        {{ item.name }}
                      </p>
                      <img
                        src="@/assets/images/icons/primary-down-arrow.svg"
                        alt="arrow"
                        width="20"
                        class="absolute right-5 transition-transform duration-300"
                        :class="{ 'rotate-180': open }"
                      />
                    </DisclosureButton>
                    <DisclosurePanel>
                      <div class="relative w-full py-10 pb-4 lg:py-10">
                        <!-- desktop -->
                        <div class="lg:flex hidden">
                          <div
                            v-for="judge in item.list"
                            :key="judge.id"
                            class="w-1/5 p-4 flex-shrink-0"
                          >
                            <div class="judge-box relative">
                              <img
                                :src="judge.thumbnail"
                                class="w-full h-full object-cover object-top"
                                :alt="`評審照片-${judge.name}`"
                              />
                              <p
                                class="px-4 py-2 bg-white border border-primary-500 absolute -left-3 -bottom-3"
                              >
                                {{ judge.name }}
                              </p>
                            </div>
                            <div class="mt-4 text-white text-center">
                              <p>{{ judge.corporation }}</p>
                              <p>{{ judge.position }}</p>
                            </div>
                          </div>
                        </div>
                        <!-- mobile Swiper -->
                        <div class="lg:hidden">
                          <Swiper
                            :modules="[Navigation, Pagination]"
                            :slides-per-view="'auto'"
                            :space-between="20"
                            :centered-slides="true"
                            :loop="false"
                            :pagination="{ type: 'bullets', clickable: true }"
                          >
                            <SwiperSlide
                              v-for="judge in item.list"
                              :key="judge.id"
                              class="swiper-judge-slide"
                            >
                              <div class="judge-box relative">
                                <img
                                  :src="runtimeConfig.app.baseURL + judge.thumbnail"
                                  class="w-full h-full object-cover object-top"
                                  :alt="`評審照片-${judge.name}`"
                                />
                                <p
                                  class="px-4 py-2 bg-white border border-primary-500 absolute -left-3 -bottom-3"
                                >
                                  {{ judge.name }}
                                </p>
                              </div>
                              <div class="mt-8 text-white text-center">
                                <p>{{ judge.corporation }}</p>
                                <p>{{ judge.position }}</p>
                              </div>
                            </SwiperSlide>
                          </Swiper>
                        </div>
                      </div>
                    </DisclosurePanel>
                  </Disclosure>
                </template>
              </div>
            </div>
          </div>
        </div>
      </section>
      <AtomSectionDecoration direction="right" />
    </template>
    <!-- 第4幀 - 重要時程 -->
    <template v-if="tm('schedule').available">
      <div class="lg:flex justify-start hidden">
        <MoleculeSectionNav active-nav-name="schedule" :focus-y="8" />
      </div>
      <section id="schedule" class="content-section 2xl:p-0 p-5">
        <div class="border border-primary-500 relative">
          <div>
            <p class="section-title font-fusion-pixel">
              {{ tm('schedule.section_title') }}
            </p>
            <div
              v-if="!isRegistrationClosed"
              class="lg:flex block justify-center items-center font-fusion-pixel text-white lg:p-10 px-2 py-4 pt-6 text-center border-b border-b-white"
            >
              <p class="mb-4 lg:mb-0">報名截止倒數</p>
              <MoleculeCountDown :target-date="new Date(tm('schedule.apply_count_down'))" />
            </div>
            <!-- desktop -->
            <div class="hidden lg:p-10 px-2 py-4 lg:grid lg:grid-cols-7">
              <div class="col-span-2">
                <div class="flex">
                  <!-- 左側 Tabs -->
                  <div class="relative flex flex-col font-fusion-pixel">
                    <div
                      v-for="(tab, index) in scheduleList"
                      :key="tab.id"
                      v-kb-focus="{
                        id: `index-schedule-tab-1-${9 + index}`,
                        x: 1,
                        y: 9 + index,
                      }"
                      class="schedule-tab relative p-6 border border-white text-xl text-center cursor-pointer mb-4 bg-[#d9fe68] text-primary-500"
                      :class="activeSchedule.id === tab.id ? 'shadow-[4px_4px_0px_black]' : ''"
                      role="button"
                      @click="activeSchedule = tab"
                      @keydown.enter="activeSchedule = tab"
                      @keydown.space.prevent="activeSchedule = tab"
                    >
                      {{ tab.schedule_name }}

                      <!-- 第一個選項：純水平線 -->
                      <div
                        v-if="
                          index === 0 &&
                          scheduleList.findIndex(tab => tab.id === activeSchedule.id) === index
                        "
                        class="absolute top-1/2 right-[-100%] w-[100%] h-[2px] bg-primary-500"
                      ></div>

                      <!-- 其他選項：水平 → 垂直 → 水平的折線 -->
                      <div
                        v-if="
                          index > 0 &&
                          scheduleList.findIndex(tab => tab.id === activeSchedule.id) === index
                        "
                        class="absolute right-[-20px] top-1/2 h-[2px] bg-primary-500"
                        :style="{
                          width: tabToContentDistance / 2 + 'px',
                          right: -tabToContentDistance / 2 + 'px',
                        }"
                      ></div>
                      <div
                        v-if="
                          index > 0 &&
                          scheduleList.findIndex(tab => tab.id === activeSchedule.id) === index
                        "
                        class="absolute w-[2px] bg-primary-500"
                        :style="{
                          right: -tabToContentDistance / 2 + 'px',
                          height: (tabHeight + 16) * index + 2 + 'px',
                          bottom: tabHeight / 2 - 1 + 'px',
                        }"
                      ></div>
                      <div
                        v-if="
                          index > 0 &&
                          scheduleList.findIndex(tab => tab.id === activeSchedule.id) === index
                        "
                        class="absolute h-[2px] bg-primary-500"
                        :style="{
                          width: tabToContentDistance / 2 + 2 + 'px',
                          right: -tabToContentDistance + 'px',
                          bottom: tabHeight / 2 + (tabHeight + 16) * index + 'px',
                        }"
                      ></div>
                    </div>
                  </div>
                </div>
              </div>
              <div class="col-span-5 bg-[#edf7fe] border border-white z-0 right-content">
                <!-- 右側內容區 -->
                <div class="flex-1 text-white">
                  <div
                    class="flex justify-between items-center p-4 border-b border-b-white min-h-[83px]"
                  >
                    <p class="text-xl whitespace-pre-wrap">
                      {{ activeSchedule.schedule_sub_name }}
                    </p>

                    <!-- 按鈕（根據類型顯示）-->
                    <template v-if="activeSchedule.button?.text">
                      <AtomButton
                        v-kb-focus="{
                          id: `index-schedule-button-${activeSchedule.button.type}-${9 + currentScheduleIndex}`,
                          x: 2,
                          y: 9 + currentScheduleIndex,
                        }"
                        class="min-w-60"
                        :href="
                          activeSchedule.button.type === 'outside_link'
                            ? activeSchedule.button.link
                            : undefined
                        "
                        :to="
                          activeSchedule.button.type === 'route'
                            ? activeSchedule.button.link
                            : undefined
                        "
                        @click="
                          () => {
                            if (activeSchedule.button.type === 'dialog') {
                              dialogStore.openDialog(activeSchedule.button.link);
                            }
                          }
                        "
                      >
                        {{ activeSchedule.button.text }}
                      </AtomButton>
                    </template>
                  </div>
                  <div class="p-4 w-full overflow-auto">
                    <table
                      v-show="
                        activeSchedule.id === 'online' ||
                        activeSchedule.id === 'workshop' ||
                        activeSchedule.id === 'competition'
                      "
                      class="w-full min-w-max border-collapse text-white"
                    >
                      <thead>
                        <tr class="border-white custom-dashed text-left">
                          <th
                            v-for="(header, index) in activeSchedule.schedule_headers"
                            :key="index"
                            class="p-2"
                          >
                            {{ header.name }}
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr v-for="(item, index) in activeSchedule.schedule" :key="index">
                          <td class="p-2 whitespace-pre-wrap">{{ item.col1 }}</td>
                          <td class="p-2 whitespace-pre-wrap">{{ item.col2 }}</td>
                          <td class="p-2 whitespace-pre-wrap">{{ item.col3 }}</td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                </div>
              </div>
            </div>
            <!-- mobile -->
            <div class="mt-8 lg:hidden">
              <Disclosure
                v-for="(tab, index) in scheduleList"
                v-slot="{ open }"
                :key="index"
                :default-open="activeSchedule.id === tab.id"
              >
                <DisclosureButton
                  class="w-full flex items-center justify-between p-6 border-t border-b border-t-white border-b-white transition-colors duration-200"
                  :class="[open ? 'bg-[#d9fe68]' : '']"
                >
                  <p class="text-center mx-auto text-primary-500">
                    {{ tab.schedule_name }}
                  </p>
                  <img
                    src="@/assets/images/icons/primary-down-arrow.svg"
                    alt="arrow"
                    width="20"
                    class="absolute right-5 transition-transform duration-300"
                    :class="{ 'rotate-180': open }"
                  />
                </DisclosureButton>
                <DisclosurePanel class="bg-[#edf7fe]">
                  <!-- 右側內容區 -->
                  <div class="flex-1 text-white">
                    <div class="flex flex-col text-center p-4 border-b border-b-white">
                      <p class="text-xl mb-2 whitespace-pre-wrap">
                        {{ tab.schedule_sub_name }}
                      </p>
                      <!-- 按鈕（根據類型顯示）-->
                      <template v-if="tab.button?.text">
                        <AtomButton
                          class="min-w-60"
                          :href="tab.button.type === 'outside_link' ? tab.button.link : undefined"
                          :to="tab.button.type === 'route' ? tab.button.link : undefined"
                          @click="
                            () => {
                              if (tab.button.type === 'dialog') {
                                dialogStore.openDialog(tab.button.link);
                              }
                            }
                          "
                        >
                          {{ tab.button.text }}
                        </AtomButton>
                      </template>
                    </div>
                    <div class="p-4 w-full overflow-auto">
                      <table
                        v-show="
                          tab.id === 'online' || tab.id === 'workshop' || tab.id === 'competition'
                        "
                        class="w-full min-w-max border-collapse text-white"
                      >
                        <thead>
                          <tr class="border-white custom-dashed text-left">
                            <th
                              v-for="(header, headerIndex) in tab.schedule_headers"
                              :key="headerIndex"
                              class="p-2"
                            >
                              {{ header.name }}
                            </th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="(item, itemIndex) in tab.schedule" :key="itemIndex">
                            <td class="p-2 whitespace-pre-wrap">{{ item.col1 }}</td>
                            <td class="p-2 whitespace-pre-wrap">{{ item.col2 }}</td>
                            <td class="p-2 whitespace-pre-wrap">{{ item.col3 }}</td>
                          </tr>
                        </tbody>
                      </table>
                    </div>
                    <p class="custom-dashed dashed-top p-4 text-center scroll-arrow">
                      向右滑看更多資訊
                    </p>
                  </div>
                </DisclosurePanel>
              </Disclosure>
            </div>
          </div>
        </div>
      </section>
      <AtomSectionDecoration />
    </template>
    <!-- 第5幀 - 最新消息 -->
    <template v-if="tm('news').available">
      <div class="lg:flex justify-end hidden">
        <MoleculeSectionNav active-nav-name="news" :focus-y="20" />
      </div>
      <section id="news" class="content-section 2xl:p-0 p-5">
        <div class="grid grid-cols-5">
          <div class="lg:col-span-3 col-span-5">
            <div class="border border-primary-500 relative">
              <div>
                <p class="section-title font-fusion-pixel">最新消息</p>

                <div class="lg:px-10 lg:py-14 p-4 pt-10 border-b border-b-white">
                  <!-- 功能列 -->
                  <div class="flex flex-wrap gap-4 mb-6 text-white">
                    <!-- 排序 -->
                    <div class="flex items-center">
                      <label for="news-sort" class="mr-2">排序：</label>
                      <select
                        id="news-sort"
                        v-model="newsSort"
                        class="bg-white border border-primary-500 text-primary-500 px-2 py-1 pr-8 appearance-none"
                      >
                        <option value="newest">最新優先</option>
                        <option value="oldest">最舊優先</option>
                      </select>
                    </div>
                    <!-- 時間篩選 -->
                    <div class="flex items-center">
                      <label for="news-time-filter" class="mr-2">時間：</label>
                      <select
                        id="news-time-filter"
                        v-model="newsTimeFilter"
                        class="bg-white border border-primary-500 text-primary-500 px-2 py-1 pr-8 appearance-none"
                      >
                        <option value="all">全部</option>
                        <option value="week">一週內</option>
                        <option value="month">一個月內</option>
                        <option value="year">一年內</option>
                      </select>
                    </div>
                    <!-- 關鍵字搜尋 -->
                    <div class="flex items-center flex-1">
                      <label for="news-keyword" class="sr-only">搜尋關鍵字</label>
                      <input
                        id="news-keyword"
                        v-model="newsKeyword"
                        type="text"
                        placeholder="搜尋關鍵字..."
                        class="bg-white border border-primary-500 text-primary-500 placeholder:text-secondary-500 px-2 py-1 flex-1"
                      />
                    </div>
                  </div>

                  <div class="space-y-6 text-white max-h-[347px] -mx-1 overflow-auto">
                    <a
                      v-for="(news, index) in availableNews"
                      :key="index"
                      v-kb-focus="{
                        id: `index-news-1-${21 + index}`,
                        x: 1,
                        y: 21 + index,
                      }"
                      href="#"
                      class="block border border-white p-4 transition hover:bg-primary-50 hover:text-primary-500 m-1"
                      @click.prevent="
                        activeNews = news;
                        dialogStore.openDialog(DIALOG_NAMES.NEWS);
                        showPopup(news);
                      "
                      @keydown.enter.prevent="
                        activeNews = news;
                        dialogStore.openDialog(DIALOG_NAMES.NEWS);
                        showPopup(news);
                      "
                    >
                      <div class="text-lg mb-2 flex items-center">
                        <span class="mr-2">{{ news.date }}</span>
                        <div
                          class="text-sm px-2 py-1 shadow-md"
                          :class="
                            news.tag === 'news'
                              ? 'bg-[#d9fe68] text-primary-500 border border-primary-500'
                              : 'bg-primary-500 !text-white'
                          "
                        >
                          <span>{{ news.tag === 'news' ? '最新消息' : '媒體報導' }}</span>
                        </div>
                      </div>
                      <p class="text-xl text-ellipsis right-arrow">
                        {{ news.title }}
                      </p>
                    </a>
                  </div>
                </div>
                <div class="hidden lg:flex justify-between items-center p-10 bg-[#edf7fe]">
                  <!-- 文字區塊 (lg 以上才顯示) -->
                  <div class="flex-1">
                    <p class="font-px437 text-white typing-container">READ MORE：⭡⭣</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="relative lg:col-span-2 p-10 lg:flex hidden items-center justify-center">
            <img id="img-news" src="@/assets/images/img-news.png" alt="" />
            <div id="penguin-container" class="relative hidden">
              <img src="@/assets/images/img-news2.png" alt="" />
              <AtomPenguinAscii />
            </div>
            <!-- desktop noise1 -->
            <img
              class="lg:block hidden news-noise news-noise--1"
              src="@/assets/images/news-noise1.svg"
              alt="noise"
            />
            <!-- desktop noise2 -->
            <img
              class="lg:block hidden news-noise news-noise--2"
              src="@/assets/images/news-noise2.svg"
              alt="noise"
            />
          </div>
        </div>
      </section>
      <AtomSectionDecoration direction="right" />
    </template>
    <!-- 第6幀 - 感謝單位 -->
    <template v-if="tm('sponsor').available">
      <div class="lg:flex justify-end hidden">
        <MoleculeSectionNav active-nav-name="sponsor" :focus-y="40" />
      </div>
      <section id="sponsor" class="content-section 2xl:p-0 p-5">
        <div class="border border-primary-500 relative">
          <div>
            <p class="section-title font-fusion-pixel">{{ tm('sponsor').section_title }}</p>
            <div class="p-10">
              <!-- 輪播效果 -->
              <div class="relative w-full overflow-hidden">
                <!-- Desktop 輪播 -->
                <div class="hidden lg:block">
                  <div class="marquee-container">
                    <div
                      class="marquee-content marquee-left flex"
                      :style="{ animationDuration: marqueeAnimationDuration }"
                    >
                      <!-- 重複多次內容以實現無縫循環 -->
                      <div
                        v-for="(sponsor, index) in duplicatedSponsorList"
                        :key="`desktop-${sponsor.id}-${index}`"
                        class="sponsor-item flex-shrink-0 mr-10 flex items-center justify-center"
                      >
                        <div class="group block">
                          <img
                            :src="runtimeConfig.app.baseURL + sponsor.image_url"
                            alt="sponsor"
                            class="w-auto h-[80px] object-contain"
                          />
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Mobile 輪播 -->
                <div class="lg:hidden block">
                  <!-- 第一排：往右移動 -->
                  <div class="marquee-container mb-4">
                    <div
                      class="marquee-content marquee-right flex"
                      :style="{ animationDuration: marqueeAnimationDuration }"
                    >
                      <!-- 重複多次內容以實現無縫循環 -->
                      <div
                        v-for="(sponsor, index) in duplicatedSponsorList"
                        :key="`mobile-right-${sponsor.id}-${index}`"
                        class="sponsor-item flex-shrink-0 mr-10 flex items-center justify-center"
                      >
                        <div class="group block">
                          <img
                            :src="runtimeConfig.app.baseURL + sponsor.image_url"
                            alt="sponsor"
                            class="w-auto h-[60px] object-contain"
                          />
                        </div>
                      </div>
                    </div>
                  </div>

                  <!-- 第二排：往左移動 -->
                  <div class="marquee-container">
                    <div
                      class="marquee-content marquee-left flex"
                      :style="{ animationDuration: marqueeAnimationDuration }"
                    >
                      <!-- 重複多次內容以實現無縫循環 -->
                      <div
                        v-for="(sponsor, index) in duplicatedSponsorList"
                        :key="`mobile-left-${sponsor.id}-${index}`"
                        class="sponsor-item flex-shrink-0 mr-10 flex items-center justify-center"
                      >
                        <div class="group block">
                          <img
                            :src="runtimeConfig.app.baseURL + sponsor.image_url"
                            alt="sponsor"
                            class="w-auto h-[60px] object-contain"
                          />
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </template>
    <OrganismNewsDialog
      :is-open="activeDialog === DIALOG_NAMES.NEWS"
      :active-news="activeNews"
      @close="
        activeNews = null;
        dialogStore.closeDialog();
      "
    />
    <OrganismWinningTeamDialog
      :is-open="activeDialog === DIALOG_NAMES.WINNING_TEAM"
      :active-winning-team="activeWinningTeam"
      @close="
        activeWinningTeam = null;
        dialogStore.closeDialog();
      "
    />
  </div>
</template>

<style lang="postcss">
.text-are-you-ready {
  @apply relative;

  &::before {
    content: url('@/assets/images/are-you-ready.svg');
    position: absolute;
    top: -50px;
    left: 40px;

    @media (max-width: 1024px) {
      left: 0;
    }
  }
}

/** 第1幀滿版底圖：桌機高度依底圖比例（1440:513）呈現完整一張，不裁切 */
.hero-banner {
  /** 手機維持原本的滿版高度（視窗高扣掉 header 與 controlbar） */
  @media (max-width: 1024px) {
    min-height: var(--banner-height, 100vh);
  }
}

/**
 * 外框：寬度隨螢幕等比縮放（桌機最大 1440），
 * 高度依底圖比例換算，讓底圖完整呈現、不被裁切
 */
.hero-banner-frame {
  /** 高度改由底圖比例決定，不再被 flex 撐滿 */
  flex: none;
}

.bg-tp {
  @apply relative;
  background-position: center;
  background-repeat: no-repeat;
  /** 搭配下方的 aspect-ratio，contain 剛好鋪滿且不裁切 */
  background-size: contain;

  /** 手機：直版底圖 340:734 */
  background-image: url('@/assets/images/hero-banner-bg-mobile.svg');
  aspect-ratio: 340 / 734;

  /** 桌機：橫版底圖 1297:495 */
  @media (min-width: 1025px) {
    background-image: url('@/assets/images/hero-banner-bg-desktop.svg');
    aspect-ratio: 1297 / 495;
  }
}

/**
 * 報名按鈕：因為 .bg-tp 有固定 aspect-ratio，
 * 這裡用「百分比」定位就會跟著底圖等比縮放，
 * 不論螢幕多寬都固定在底圖上的同一個相對位置。
 */
.hero-banner-cta {
  @apply absolute;

  /** 手機：水平置中、落在標題下方（底圖上標題結束於 32.6%） */
  left: 50%;
  top: 36%;
  transform: translateX(-50%);

  /** 桌機：水平對齊標題中線（25.4% 是底圖上標題的中線）、落在標題下方 */
  @media (min-width: 1025px) {
    left: 25.4%;
    top: 63%;
    transform: translateX(-50%);
  }
}

.rules-noise {
  @apply absolute;

  &--1 {
    @apply top-1/2 -translate-y-1/2 right-8;
  }

  &--2 {
    @apply -bottom-12 right-0;
  }

  animation: move-noise 1s infinite steps(1);
}

.news-noise {
  @apply absolute;

  &--1 {
    @apply top-[24%] right-2;
  }

  &--2 {
    @apply bottom-16 left-[24%];
  }

  animation: move-noise 1s infinite steps(1);
}

@keyframes move-noise {
  0% {
    transform: translateX(0);
  }

  50% {
    transform: translateX(5px);
  }

  100% {
    transform: translateX(0);
  }
}

/** .content-section / .section-title / .connect-btn 已移到 assets/main.scss 供所有頁面共用 */

.typing-container {
  display: inline-block;
  /* 保持游標跟隨文字 */
  white-space: pre-wrap;
  /* 支援換行 */
  word-wrap: break-word;
  /* 響應式適應容器寬度 */
  font-size: 20px;
  /* 文字大小 */

  &::after {
    content: '';
    display: inline-block;
    width: 4px;
    height: 1em;
    /** 三條橫幅都改成淺底了，游標跟著文字用主色深藍 */
    background-color: theme('colors.primary.500');
    animation: blink 1s steps(1) infinite;
  }
}

/* 定義閃爍動畫 */
@keyframes blink {
  50% {
    opacity: 0;
  }
}

/** 輪播 */
.marquee-container {
  height: 120px;
  /* Desktop 高度 */
  overflow: hidden;
  position: relative;

  @media (max-width: 1024px) {
    height: auto;
    /* Mobile 高度自適應圖片 */
  }

  .marquee-content {
    display: flex;
    animation-play-state: running;
    width: max-content;
    /* 讓內容自然展開 */

    img {
      max-width: none;
      /* 移除寬度限制 */
      width: auto;
      object-fit: contain;
      /* 保持比例 */

      /* 高度交給 markup 上的 h-[80px]／h-[60px] 決定。
         這裡不能寫 height，否則會蓋掉 Tailwind class：
         height: 100% 在自動高度的父層會解析成 auto，
         點陣圖 logo（png/webp）就會以原始尺寸溢出 120px 容器被裁掉。 */
    }
  }

  .marquee-content.marquee-left {
    animation: marquee-left 40s linear infinite;
  }

  .marquee-content.marquee-right {
    animation: marquee-right 40s linear infinite;
  }

  &:hover .marquee-content {
    animation-play-state: paused;
  }
}

/* 向左滑動 - 無限輪播 */
@keyframes marquee-left {
  0% {
    transform: translateX(0);
  }

  100% {
    transform: translateX(-50%);
    /* 只移動一半，因為內容已經重複了 */
  }
}

/* 向右滑動 - 無限輪播 */
@keyframes marquee-right {
  0% {
    transform: translateX(-50%);
    /* 從一半開始 */
  }

  100% {
    transform: translateX(0);
  }
}

/* 贊助項目樣式 */
.sponsor-item {
  padding: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  /* 不設 min-width：一設成 100vw 每張 logo 就會各佔滿一個螢幕寬，
     中間留下大片空白。2025 春季線上版也沒有這條。 */
}

.swiper-judge-slide {
  width: 80%;
}

.scroll-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  /* 讓文字置中 */
  gap: 10px;
  /* 圖示與文字間距 */

  &::before {
    content: url('@/assets/images/icons/scroll-left.svg');
    width: 30px;
    height: 30px;
  }

  &::after {
    content: url('@/assets/images/icons/scroll-right.svg');
    width: 30px;
    height: 30px;
  }
}

.text-ellipsis {
  white-space: nowrap;
  /* 禁止換行 */
  overflow: hidden;
  /* 隱藏超出部分 */
  text-overflow: ellipsis;
  /* 超出顯示省略號 */
}

.right-arrow {
  @apply relative block w-full pr-8;

  &::after {
    content: url('@/assets/images/icons/primary-right-arrow.svg');
    position: absolute;
    right: 0;
  }
}

.penguin {
  display: block;
}

/* 下拉選單箭頭樣式 */
select {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%230000a3' d='M6 8.825L1.175 4 2.238 2.938 6 6.7l3.763-3.762L10.825 4z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 8px center;
  padding-right: 24px;
}
</style>

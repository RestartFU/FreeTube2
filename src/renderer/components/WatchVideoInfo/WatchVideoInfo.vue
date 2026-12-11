<template>
  <div class="watchVideoInfo">
    <h1
      class="videoTitle"
      dir="auto"
    >
      {{ title }}
    </h1>
    <div
      v-if="isUnlisted || showAiBadge"
      class="videoBadges"
    >
      <div
        v-if="isUnlisted"
        class="unlistedBadge"
      >
        {{ t('Video.Unlisted') }}
      </div>
      <div
        v-if="showAiBadge"
        class="aiBadge"
        :title="t('Video.AI: Content was made with AI')"
        :aria-label="t('Video.AI: Content was made with AI')"
      >
        <FontAwesomeIcon :icon="['fas', 'circle-info']" />
        <span>{{ t('Video.AI') }}</span>
      </div>
    </div>
    <div class="videoButtons">
      <div
        class="profileRow"
      >
        <component
          :is="enableChannelLinks ? 'RouterLink' : 'div'"
          v-if="!hideUploader"
          :to="`/channel/${channelId}`"
          class="channelThumbnailLink"
          tabindex="-1"
        >
          <img
            :src="channelThumbnail"
            :class="enableChannelLinks ? '' : 'initialCursor'"
            class="channelThumbnail"
            alt=""
          >
        </component>
        <div
          v-if="!hideUploader || parsedSubscriptionCount"
          class="channelInfo"
        >
          <component
            :is="enableChannelLinks ? 'RouterLink' : 'span'"
            v-if="!hideUploader"
            :to="`/channel/${channelId}`"
            :class="enableChannelLinks ? '' : 'initialCursor'"
            class="channelName"
            dir="auto"
          >
            {{ channelName }}
          </component>
          <span
            v-if="parsedSubscriptionCount"
            class="subscriptionCount"
          >
            {{ parsedSubscriptionCount }}
          </span>
        </div>
        <FtSubscribeButton
          v-if="!hideUnsubscribeButton"
          class="subscribeButtonWrapper"
          :channel-id="channelId"
          :channel-name="channelName"
          :channel-thumbnail="channelThumbnail"
          subscription-count-text=""
        />
      </div>
      <div class="videoOptions">
        <span
          v-if="parsedLikeCount !== null"
          class="likeCount"
        >
          <svg
            class="likeIcon"
            viewBox="0 0 24 24"
            aria-hidden="true"
            focusable="false"
          >
            <path d="M7 10.5V20H4.5a1 1 0 0 1-1-1v-7.5a1 1 0 0 1 1-1z" />
            <path d="m7 10.5 3.6-6.6a1.9 1.9 0 0 1 3.5 1.3L13.4 9h5.3a2 2 0 0 1 2 2.4l-1.3 6.9a2 2 0 0 1-2 1.7H7" />
          </svg>
          {{ parsedLikeCount }}
        </span>
        <FtIconButton
          v-if="showPlaylists && !isUpcoming"
          :title="t('User Playlists.Add to Playlist')"
          :icon="['fas', 'plus']"
          theme="base"
          :size="ACTION_ICON_SIZE"
          :padding="ACTION_ICON_PADDING"
          @click="togglePlaylistPrompt"
        />
        <FtIconButton
          v-if="isQuickBookmarkEnabled"
          :title="quickBookmarkIconText"
          :icon="isInQuickBookmarkPlaylist ? ['fas', 'check'] : ['fas', 'bookmark']"
          class="quickBookmarkVideoIcon"
          :class="{
            bookmarked: isInQuickBookmarkPlaylist,
          }"
          :theme="quickBookmarkIconTheme"
          :size="ACTION_ICON_SIZE"
          :padding="ACTION_ICON_PADDING"
          @click="toggleQuickBookmarked"
        />
        <FtIconButton
          v-if="canSaveWatchedProgress && watchedProgressSavingInSemiAutoMode"
          :title="t('Video.Save Watched Progress')"
          :icon="['fas', 'bars-progress']"
          theme="base"
          :size="ACTION_ICON_SIZE"
          :padding="ACTION_ICON_PADDING"
          @click="saveWatchedProgressManually"
        />
        <FtIconButton
          v-if="USING_ELECTRON && externalPlayer !== ''"
          :title="t('Video.External Player.OpenInTemplate', { externalPlayer })"
          :icon="['fas', 'external-link-alt']"
          theme="base"
          :size="ACTION_ICON_SIZE"
          :padding="ACTION_ICON_PADDING"
          @click="handleExternalPlayer"
        />
        <FtIconButton
          v-if="!isUpcoming"
          :title="t('Change Format.Change Media Formats')"
          theme="base"
          :icon="['fas', 'file-video']"
          :size="ACTION_ICON_SIZE"
          :padding="ACTION_ICON_PADDING"
          dropdown-position-x="left"
          :dropdown-options="formatTypeOptions"
          @click="changeFormat"
        />
        <FtIconButton
          :title="t('Video.Reload Page')"
          :icon="['fas', 'rotate-right']"
          theme="base"
          :size="ACTION_ICON_SIZE"
          :padding="ACTION_ICON_PADDING"
          @click="reloadPlayer"
        />
        <FtShareButton
          v-if="!hideSharingActions"
          :id="id"
          :get-timestamp="getTimestamp"
          :playlist-id="playlistId"
          :size="ACTION_ICON_SIZE"
        />
      </div>
    </div>
    <div class="descriptionBox">
      <div class="datePublishedAndViewCount">
        <span
          v-if="parsedViewCount"
          class="videoViews"
        >{{ parsedViewCount }}</span>
        <span class="videoDate">{{ publishedString }} {{ dateString }}</span>
      </div>
      <slot />
    </div>
  </div>
</template>

<script setup>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { computed, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'

import FtIconButton from '../FtIconButton/FtIconButton.vue'
import FtShareButton from '../FtShareButton/FtShareButton.vue'
import FtSubscribeButton from '../FtSubscribeButton/FtSubscribeButton.vue'

import store from '../../store'

import { formatNumber, showToast, getLocalesWithFallback } from '../../helpers/utils'

const props = defineProps({
  id: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  channelId: {
    type: String,
    required: true
  },
  channelName: {
    type: String,
    required: true
  },
  channelThumbnail: {
    type: String,
    required: true
  },
  published: {
    type: Number,
    required: true
  },
  premiereDate: {
    type: Date,
    default: undefined
  },
  viewCount: {
    type: Number,
    default: null
  },
  subscriptionCountText: {
    type: String,
    required: true
  },
  subscriptionCount: {
    type: Number,
    default: null
  },
  likeCount: {
    type: Number,
    default: 0
  },
  dislikeCount: {
    type: Number,
    default: 0
  },
  getTimestamp: {
    type: Function,
    required: true
  },
  isLive: {
    type: Boolean,
    required: false
  },
  isLiveContent: {
    type: Boolean,
    required: true
  },
  isUpcoming: {
    type: Boolean,
    required: true
  },
  playlistId: {
    type: String,
    default: null
  },
  /** @type {import('vue').PropType<() => { index: number, reverse: boolean, shuffle: boolean, loop: boolean }>} */
  getPlaylistState: {
    type: Function,
    required: true
  },
  lengthSeconds: {
    type: Number,
    required: true
  },
  videoThumbnail: {
    type: String,
    required: true
  },
  inUserPlaylist: {
    type: Boolean,
    required: true
  },
  isUnlisted: {
    type: Boolean,
    required: false
  },
  contentDisclosures: {
    type: Array,
    default: null
  },
  canSaveWatchedProgress: {
    type: Boolean,
    required: true
  },
})

const emit = defineEmits([
  'change-format',
  'pause-player',
  'save-watched-progress',
  'reload-player',
])

const USING_ELECTRON = process.env.IS_ELECTRON

const ACTION_ICON_SIZE = 18
const ACTION_ICON_PADDING = 9

const { locale, t } = useI18n()

const showAiBadge = computed(() => {
  const LABEL_REGEX = /\b(ai|artificial intelligence|altered|synthetic)\b/i

  return props.contentDisclosures?.some(item => LABEL_REGEX.test(item.label)) || false
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideSharingActions = computed(() => store.getters.getHideSharingActions)

/** @type {import('vue').ComputedRef<boolean>} */
const hideUnsubscribeButton = computed(() => store.getters.getHideUnsubscribeButton)

/** @type {import('vue').ComputedRef<boolean>} */
const hideUploader = computed(() => store.getters.getHideUploader)

/** @type {import('vue').ComputedRef<boolean>} */
const hideChannelSubscriptions = computed(() => store.getters.getHideChannelSubscriptions)

const parsedSubscriptionCount = computed(() => {
  if (hideChannelSubscriptions.value || props.subscriptionCountText === '') {
    return null
  }

  return t('Global.Counts.Subscriber Count', { count: props.subscriptionCountText }, props.subscriptionCount ?? 2)
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideVideoLikesAndDislikes = computed(() => store.getters.getHideVideoLikesAndDislikes)

const parsedLikeCount = computed(() => {
  if (hideVideoLikesAndDislikes.value || props.likeCount === null) {
    return null
  }

  return formatNumber(props.likeCount)
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideVideoViews = computed(() => store.getters.getHideVideoViews)

const parsedViewCount = computed(() => {
  if (hideVideoViews.value || props.viewCount == null) {
    return null
  }

  return t('Global.Counts.View Count', { count: formatNumber(props.viewCount) }, props.viewCount)
})

const dateString = computed(() => {
  const locales = getLocalesWithFallback(locale.value)
  const formatter = new Intl.DateTimeFormat(locales, { dateStyle: 'medium' })
  const localeDateString = formatter.format(props.published)
  // replace spaces with no break spaces to make the date act as a single entity while wrapping
  return localeDateString.replaceAll(' ', '\u00A0')
})

const publishedString = computed(() => {
  if (props.isLive) {
    return t('Video.Started streaming on')
  } else if (props.isLiveContent && !props.isLive) {
    return t('Video.Streamed on')
  } else {
    return t('Video.Published on')
  }
})

const formatTypeOptions = computed(() => [
  {
    label: t('Change Format.Use Dash Formats'),
    value: 'dash'
  },
  {
    label: t('Change Format.Use Legacy Formats'),
    value: 'legacy'
  },
  {
    label: t('Change Format.Use Audio Formats'),
    value: 'audio'
  }
])

/**
 * @param {'dash' | 'legacy' | 'audio'} value
 */
function changeFormat(value) {
  emit('change-format', value)
}

function reloadPlayer() {
  emit('reload-player')
}

const watchedProgressSavingInSemiAutoMode = computed(() => {
  return store.getters.getWatchedProgressSavingMode === 'semi-auto'
})

function saveWatchedProgressManually() {
  emit('save-watched-progress')
}

/** @type {import('vue').ComputedRef<boolean>} */
const rememberHistory = computed(() => store.getters.getRememberHistory)

const historyEntryExists = computed(() => store.getters.getHistoryCacheById[props.id] !== undefined)

/** @type {import('vue').ComputedRef<string>} */
const externalPlayer = computed(() => store.getters.getExternalPlayer)

/** @type {import('vue').ComputedRef<number>} */
const defaultPlayback = computed(() => store.getters.getDefaultPlayback)

function handleExternalPlayer() {
  emit('pause-player')

  let payload

  // Only play video in non playlist mode when user playlist detected
  if (props.inUserPlaylist) {
    payload = {
      videoId: props.id,
      startTime: props.getTimestamp(),
      playbackRate: defaultPlayback.value,
    }
  } else {
    const playlistState = props.getPlaylistState()

    payload = {
      videoId: props.id,
      playlistId: props.playlistId,
      startTime: props.getTimestamp(),
      playbackRate: defaultPlayback.value,
      playlistIndex: playlistState.index,
      playlistReverse: playlistState.reverse,
      playlistShuffle: playlistState.shuffle,
      playlistLoop: playlistState.loop
    }
  }

  if (process.env.IS_ELECTRON) {
    window.ftElectron.openInExternalPlayer(payload)
  }

  if (rememberHistory.value) {
    // Marking as watched
    const videoData = {
      videoId: props.id,
      title: props.title,
      author: props.channelName,
      authorId: props.channelId,
      published: props.published,
      description: props.description,
      viewCount: props.viewCount,
      lengthSeconds: props.lengthSeconds,
      watchProgress: 0,
      timeWatched: Date.now(),
      isLive: false,
      type: 'video'
    }

    store.dispatch('updateHistory', videoData)

    if (!historyEntryExists.value) {
      showToast(t('Video.Video has been marked as watched'))
    }
  }
}

onMounted(() => {
  if (process.env.IS_ELECTRON || 'mediaSession' in navigator) {
    navigator.mediaSession.metadata = new MediaMetadata({
      title: props.title,
      artist: props.channelName,
      artwork: [{
        src: props.videoThumbnail,
        sizes: '128x128',
        type: 'img/png'
      }]
    })
  }
})

const showPlaylists = computed(() => !store.getters.getHidePlaylists)

function togglePlaylistPrompt() {
  const videoData = {
    videoId: props.id,
    title: props.title,
    author: props.channelName,
    authorId: props.channelId,
    description: props.description,
    viewCount: props.viewCount,
    lengthSeconds: props.lengthSeconds,
    published: props.published,
    premiereDate: props.premiereDate
  }

  store.dispatch('showAddToPlaylistPromptForManyVideos', { videos: [videoData] })
}

const quickBookmarkPlaylist = computed(() => store.getters.getQuickBookmarkPlaylist)

const isQuickBookmarkEnabled = computed(() => quickBookmarkPlaylist.value != null)

const isInQuickBookmarkPlaylist = computed(() => {
  if (!isQuickBookmarkEnabled.value) { return false }

  // Accessing a reactive property has a negligible amount of overhead,
  // however as we know that some users have playlists that have more than 10k items in them
  // it adds up quickly. So create a temporary variable outside of the array, so we only have to do it once.
  // Also the search is retriggered every time any playlist is modified.
  const id = props.id

  return quickBookmarkPlaylist.value.videos.some((video) => {
    return video.videoId === id
  })
})

const quickBookmarkIconText = computed(() => {
  if (!isQuickBookmarkEnabled.value) { return '' }

  const translationProperties = {
    playlistName: quickBookmarkPlaylist.value.playlistName,
  }
  return isInQuickBookmarkPlaylist.value
    ? t('User Playlists.Remove from Favorites', translationProperties)
    : t('User Playlists.Add to Favorites', translationProperties)
})

const quickBookmarkIconTheme = computed(() => isInQuickBookmarkPlaylist.value ? 'base favorite' : 'base')

function toggleQuickBookmarked() {
  if (!isQuickBookmarkEnabled.value) {
    // This should be prevented by UI
    return
  }

  if (isInQuickBookmarkPlaylist.value) {
    removeFromQuickBookmarkPlaylist()
  } else {
    addToQuickBookmarkPlaylist()
  }
}

function addToQuickBookmarkPlaylist() {
  const videoData = {
    videoId: props.id,
    title: props.title,
    author: props.channelName,
    authorId: props.channelId,
    lengthSeconds: props.lengthSeconds,
    published: props.published,
    premiereDate: props.premiereDate
  }

  store.dispatch('addVideo', {
    _id: quickBookmarkPlaylist.value._id,
    videoData,
  })

  // TODO: Maybe show playlist name
  showToast(t('Video.Video has been saved'))
}

function removeFromQuickBookmarkPlaylist() {
  store.dispatch('removeVideo', {
    _id: quickBookmarkPlaylist.value._id,
    // Remove all playlist items with same videoId
    videoId: props.id,
  })

  // TODO: Maybe show playlist name
  showToast(t('Video.Video has been removed from your saved list'))
}

const enableChannelLinks = computed(() => !store.getters.getDisableChannelLinks)
</script>

<style scoped src="./WatchVideoInfo.css" />

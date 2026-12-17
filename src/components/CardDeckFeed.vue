<script setup lang="ts">
import { BCardGroup } from 'bootstrap-vue-next'
import {
  h,
  nextTick,
  onBeforeUnmount,
  onBeforeUpdate,
  onMounted,
  ref,
} from 'vue'

// Implementation of the feed pattern
// https://www.w3.org/WAI/ARIA/apg/patterns/feed/

const props = withDefaults(defineProps<{ stacks?: number }>(), { stacks: 50 })
const slots = defineSlots<{
  default: any
}>()

const busy = ref(false)
const range = ref(props.stacks)
const childrenCount = ref(slots.default()[0].children.length)
const feedElem = ref<InstanceType<typeof BCardGroup> | null>(null)

function getTopParent(prev: HTMLElement): HTMLElement {
  return prev.parentElement === feedElem.value?.$el
    ? prev
    : getTopParent(prev.parentElement!)
}

const sentinel = ref<HTMLElement | null>(null)
let observer: IntersectionObserver | null = null

function loadMore() {
  if (range.value >= childrenCount.value) {
    return
  }

  busy.value = true
  range.value = Math.min(range.value + props.stacks, childrenCount.value)

  nextTick().then(() => {
    busy.value = false

    // Re-trigger the observer if the sentinel is still in view
    const el = sentinel.value
    if (observer && el) {
      observer.unobserve(el)
      observer.observe(el)
    }
  })
}

function onKeydown(e: KeyboardEvent) {
  if (['PageUp', 'PageDown'].includes(e.code)) {
    e.preventDefault()
    const key = e.code === 'PageUp' ? 'previous' : 'next'
    const sibling = getTopParent(e.target as HTMLElement)[
      `${key}ElementSibling`
    ] as HTMLElement | null
    sibling?.focus()
    sibling?.scrollIntoView({ block: 'center' })
  }
  // FIXME Add `Home` and `End` shorcuts
}

onMounted(() => {
  feedElem.value?.$el.addEventListener('keydown', onKeydown)
  observer = new IntersectionObserver(
    ([event]) => {
      if (event.isIntersecting) {
        loadMore()
      }
    },
    { rootMargin: '200px' },
  )
  observer.observe(sentinel.value!)
})

onBeforeUpdate(() => {
  const children = slots.default()[0].children
  if (childrenCount.value !== children.length) {
    range.value = props.stacks
    childrenCount.value = children.length
  }
})

onBeforeUnmount(() => {
  observer?.disconnect()
  feedElem.value?.$el.removeEventListener('keydown', onKeydown)
})

const root = () =>
  h(
    BCardGroup,
    {
      deck: true,
      role: 'feed',
      'aria-busy': busy.value,
      ref: feedElem,
    },
    {
      default: () => slots.default()[0].children.slice(0, range.value),
    },
  )
</script>

<template>
  <root />
  <div ref="sentinel" />
</template>

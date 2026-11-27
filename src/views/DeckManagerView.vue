<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { type Card, type CardCollection } from '@/types'
import CardCarousel from './../components/CardCarousel.vue'
import CardModal from '../components/CardModal.vue'
import SmallCard from '../components/SmallCard.vue'
import { defaultLeaderCards } from './../data/cards'

const props = defineProps<{
  cardCollection: CardCollection
  desktop: boolean
  leaderCards: typeof defaultLeaderCards
  preMatch: boolean
  preselectedFaction?: string
}>()

const emit = defineEmits<{
  (e: 'cancel'): void
  (e: 'faction-selected', val: FactionAndCollection): void
  (e: 'play-sound', val: string): void
  (e: 'save', val: CardCollection): void
}>()

interface ManageCardCollection {
  [key: string]: Card[]
}

interface FactionAndCollection {
  faction: string
  collection: CardCollection
}

type FactionCardCollection = NonNullable<CardCollection[keyof CardCollection]>

const localCardCollection = ref<CardCollection | null>(null)
const localLeaderCards = ref<typeof defaultLeaderCards | null>(null)
const factionKeys = ref<Array<keyof CardCollection>>(
  Object.keys(props.cardCollection) as Array<keyof CardCollection>
)
const factionIndex = ref(0)
const activeCardRow = ref<Card[]>([])
const activeDeckRowKey = ref<string | null>(null)
const activeCollectionRowKey = ref<string | null>(null)
const deckContainer = ref<HTMLElement | null>(null)
const collectionContainer = ref<HTMLElement | null>(null)
const drawerActive = ref(false)
const drawerSwipeThreshold = 50
let drawerSwipeStartY = 0
let suppressDrawerClick = false
let drawerContentSwipeStartY = 0
let drawerContentSwipeStartScrollTop = 0
let drawerScreenSwipeStartY = 0
const disabled = ref(false)
const slideIndex = ref(0)
const cardModal = ref<InstanceType<typeof CardModal> | null>(null)
const cardModalModel = ref(false)
const cardModalTitle = ref<string | undefined>()
const cardModalCancelText = ref<string | undefined>()
const cardModalConfirmText = ref<string | undefined>()
const cardModalDisabled = ref(true)

function getFactionCollection(
  collection: CardCollection,
  faction: keyof CardCollection | undefined
): FactionCardCollection {
  if (faction === undefined) {
    throw new Error('No faction is currently selected')
  }

  const factionCollection = collection[faction]

  if (factionCollection === undefined || factionCollection === null) {
    throw new Error(`No card collection exists for faction "${String(faction)}"`)
  }

  return factionCollection
}

const currentFactionCollection = computed<FactionCardCollection | null>(() => {
  const collection = localCardCollection.value
  if (!collection) return null

  return getFactionCollection(collection, factionKeys.value[factionIndex.value])
})

function getCurrentFactionCollection(): FactionCardCollection {
  const factionCollection = currentFactionCollection.value

  if (!factionCollection) {
    throw new Error('The card collection has not been initialised')
  }

  return factionCollection
}

const deckCards = computed((): ManageCardCollection => {
  const cards: ManageCardCollection = {
    close: [],
    ranged: [],
    siege: [],
    special: []
  }

  const factionCollection = currentFactionCollection.value
  if (factionCollection) {
    factionCollection.deck.forEach((card) => {
      cards[card.type]?.push(card)
    })
  }

  return cards
})

const noDeckCards = computed((): boolean => {
  return Object.values(deckCards.value).every((cards) => cards.length === 0)
})

const collectionCards = computed((): ManageCardCollection => {
  const cards: ManageCardCollection = {
    close: [],
    ranged: [],
    siege: [],
    special: []
  }

  const factionCollection = currentFactionCollection.value
  if (factionCollection) {
    factionCollection.collection.forEach((card) => {
      cards[card.type]?.push(card)
    })
  }

  return cards
})

const noCollectionCards = computed((): boolean => {
  return Object.values(collectionCards.value).every((cards) => cards.length === 0)
})

const totalDeckCards = computed((): number => {
  return currentFactionCollection.value?.deck.length ?? 0
})

const totalUnitCards = computed((): number => {
  let total = 0
  const deck = currentFactionCollection.value?.deck ?? []

  for (const card of deck) {
    if (card.value || card.value === 0) {
      total++
    }
  }

  return total
})

const totalSpecialCards = computed((): number => {
  const deck = currentFactionCollection.value?.deck ?? []
  return deck.filter((card) => card.type === 'special').length
})

const totalUnitStrength = computed((): number => {
  let total = 0
  const deck = currentFactionCollection.value?.deck ?? []

  for (const card of deck) {
    if (card.value) {
      total += card.value
    }
  }

  return total
})

const invalidUnitTotal = computed((): boolean => {
  return totalUnitCards.value < 22
})

const collectionContainsNew = computed((): boolean => {
  return currentFactionCollection.value?.collection.some((card) => card.new) ?? false
})

watch(slideIndex, () => {
  // Remove the 'new' flag from any viewed card
  const activeCard = activeCardRow.value[slideIndex.value]
  if (activeCard) {
    activeCard.new = false
  }
})

onMounted(() => {
  const cardCollection = JSON.parse(JSON.stringify(props.cardCollection)) as CardCollection
  const leaderCards = JSON.parse(JSON.stringify(props.leaderCards)) as typeof defaultLeaderCards

  localCardCollection.value = cardCollection
  localLeaderCards.value = leaderCards

  // Sort all cards by 'id'
  for (const faction of factionKeys.value) {
    const factionCollection = getFactionCollection(cardCollection, faction)
    factionCollection.collection.sort(sortCardsById)
    factionCollection.deck.sort(sortCardsById)
  }

  deckContainer.value = document.querySelector<HTMLElement>('.deck-cards')
  collectionContainer.value = document.querySelector<HTMLElement>('.collection-drawer-cards')

  // Set initial 'factionIndex' based on 'props.preselectedFaction' string
  if (props.preselectedFaction) {
    const preselectedFactionIndex = factionKeys.value.findIndex(
      (faction) => faction === props.preselectedFaction
    )

    if (preselectedFactionIndex >= 0) {
      factionIndex.value = preselectedFactionIndex
    }
  }
})

function changeFaction(index: number) {
  if (index < 0) {
    factionIndex.value = factionKeys.value.length - 1
  } else if (index > factionKeys.value.length - 1) {
    factionIndex.value = 0
  } else {
    factionIndex.value = index
  }

  // Scroll both deck and collection containers to top
  if (deckContainer.value && collectionContainer.value) {
    deckContainer.value.scrollTop = 0
    collectionContainer.value.scrollTop = 0
  }
}

function openDrawer() {
  if (props.desktop || disabled.value) return

  drawerActive.value = true
}

function closeDrawer() {
  if (props.desktop || disabled.value) return

  drawerActive.value = false
}

function toggleDrawer() {
  if (drawerActive.value) {
    closeDrawer()
  } else {
    openDrawer()
  }
}

function startDrawerSwipe(event: PointerEvent) {
  if (props.desktop || disabled.value) return

  drawerSwipeStartY = event.clientY
  suppressDrawerClick = false

  const toolbar = event.currentTarget as HTMLElement
  toolbar.setPointerCapture(event.pointerId)
}

function endDrawerSwipe(event: PointerEvent) {
  const toolbar = event.currentTarget as HTMLElement

  if (toolbar.hasPointerCapture(event.pointerId)) {
    toolbar.releasePointerCapture(event.pointerId)
  }

  const deltaY = event.clientY - drawerSwipeStartY

  if (Math.abs(deltaY) >= drawerSwipeThreshold) {
    suppressDrawerClick = true

    if (deltaY < 0) {
      openDrawer()
    } else {
      closeDrawer()
    }

    setTimeout(() => {
      suppressDrawerClick = false
    }, 0)
  }
}

function cancelDrawerSwipe(event: PointerEvent) {
  const toolbar = event.currentTarget as HTMLElement

  if (toolbar.hasPointerCapture(event.pointerId)) {
    toolbar.releasePointerCapture(event.pointerId)
  }

  suppressDrawerClick = false
}

function startDrawerScreenSwipe(event: TouchEvent) {
  if (props.desktop || disabled.value || !drawerActive.value) return
  if (event.touches.length !== 1) return

  drawerScreenSwipeStartY = event.touches[0].clientY
}

function endDrawerScreenSwipe(event: TouchEvent) {
  if (props.desktop || disabled.value || !drawerActive.value) return
  if (event.changedTouches.length !== 1) return

  const deltaY = event.changedTouches[0].clientY - drawerScreenSwipeStartY

  if (deltaY >= drawerSwipeThreshold) {
    closeDrawer()
  }
}

function handleDrawerClick() {
  if (suppressDrawerClick) return

  toggleDrawer()
}

function startDrawerContentSwipe(event: TouchEvent) {
  if (props.desktop || disabled.value || !drawerActive.value) return
  if (event.touches.length !== 1) return

  const target = event.target as HTMLElement
  const cards = target.closest('.collection-drawer-cards') as HTMLElement | null

  drawerContentSwipeStartY = event.touches[0].clientY
  drawerContentSwipeStartScrollTop = cards?.scrollTop ?? 0
}

function endDrawerContentSwipe(event: TouchEvent) {
  if (props.desktop || disabled.value || !drawerActive.value) return
  if (event.changedTouches.length !== 1) return

  const target = event.target as HTMLElement
  const cards = target.closest('.collection-drawer-cards') as HTMLElement | null

  const deltaY = event.changedTouches[0].clientY - drawerContentSwipeStartY

  if (
    deltaY >= drawerSwipeThreshold &&
    drawerContentSwipeStartScrollTop <= 0 &&
    (!cards || cards.scrollTop <= 0)
  ) {
    closeDrawer()
  }
}

function deckCardClick(card: Card, key: string, index: number) {
  slideIndex.value = index
  activeCardRow.value = deckCards.value[key] ?? []
  activeDeckRowKey.value = key
  emit('play-sound', 'selectcard')

  showCardModal(
    'Remove',
    'Close',
    `${capitaliseString(key)} ${key === 'special' ? 'Cards' : 'Combat'}`
  ).then((ok) => {
    cardModalDisabled.value = true
    if (ok) {
      moveCardToCollection(card, () => {
        closeCardModal()
      })
      emit('play-sound', 'drawcard')
    } else {
      closeCardModal()
    }
  })
}

function collectionCardClick(card: Card, key: string, index: number) {
  slideIndex.value = index
  activeCardRow.value = collectionCards.value[key] ?? []
  activeCollectionRowKey.value = key
  emit('play-sound', 'selectcard')

  // Remove the 'new' flag from viewed card
  const activeCard = activeCardRow.value[slideIndex.value]
  if (activeCard) {
    activeCard.new = false
  }

  showCardModal(
    'Add',
    'Close',
    `${capitaliseString(key)} ${key === 'special' ? 'Cards' : 'Combat'}`
  ).then((ok) => {
    if (ok) {
      moveCardToDeck(card, () => {
        closeCardModal()
      })
      emit('play-sound', 'drawcard')
    } else {
      closeCardModal()
    }
  })
}

function showCardModal(
  confirmText?: string,
  cancelText?: string,
  titleText?: string
): Promise<boolean> {
  disabled.value = true
  cardModalConfirmText.value = confirmText
  cardModalCancelText.value = cancelText
  cardModalTitle.value = titleText
  cardModalDisabled.value = false

  const modal = cardModal.value
  if (!modal) {
    return Promise.reject(new Error('Card modal is not available'))
  }

  return modal.show().then((result) => Boolean(result))
}

function closeCardModal() {
  cardModalDisabled.value = true
  cardModalModel.value = false
  activeDeckRowKey.value = null
  activeCollectionRowKey.value = null
  disabled.value = false
}

function moveCardToDeck(card: Card, callback: () => void) {
  const factionCollection = getCurrentFactionCollection()
  const sourceCards = factionCollection.collection
  const selectedCardIndex = sourceCards.findIndex((element) => element.id === card.id)
  const selectedCard = sourceCards[selectedCardIndex]

  if (selectedCardIndex < 0 || !selectedCard) return

  // Push selected card to the deck, then remove it from the collection.
  factionCollection.deck.push(selectedCard)
  sourceCards.splice(selectedCardIndex, 1)

  // Re-sort card collection
  factionCollection.collection.sort(sortCardsById)
  factionCollection.deck.sort(sortCardsById)

  callback()
}

function moveCardToCollection(card: Card, callback: () => void) {
  const factionCollection = getCurrentFactionCollection()
  const sourceCards = factionCollection.deck
  const selectedCardIndex = sourceCards.findIndex((element) => element.id === card.id)
  const selectedCard = sourceCards[selectedCardIndex]

  if (selectedCardIndex < 0 || !selectedCard) return

  // Push selected card to the collection, then remove it from the deck.
  factionCollection.collection.push(selectedCard)
  sourceCards.splice(selectedCardIndex, 1)

  // Re-sort card collection
  factionCollection.collection.sort(sortCardsById)
  factionCollection.deck.sort(sortCardsById)

  callback()
}

function save() {
  const collection = localCardCollection.value
  if (!collection) return

  emit('save', collection)
}

function factionSelected() {
  const collection = localCardCollection.value
  const faction = factionKeys.value[factionIndex.value]
  if (!collection || faction === undefined) return

  emit('faction-selected', {
    faction,
    collection
  })
}

function sortCardsById(a: Card, b: Card): number {
  return (Number(a.id) || 0) - (Number(b.id) || 0)
}

function capitaliseString(string: string): string {
  return string.charAt(0).toUpperCase() + string.slice(1)
}
</script>
<template>
  <div class="deck-manager" :class="{ desktop: props.desktop }">
    <div class="deck-manager-container">
      <CardModal
        v-model="cardModalModel"
        :cancel-text="cardModalCancelText"
        class="quick-fade"
        :confirm-text="cardModalConfirmText"
        :desktop="props.desktop"
        :disabled="cardModalDisabled"
        ref="cardModal"
      >
        <template v-slot:header>
          <div class="combat-type-badge">
            <v-icon class="icon" :name="activeCardRow[0]?.typeIcon || 'la-star-of-life-solid'" />
          </div>
          <h2 v-if="cardModalTitle" class="card-modal-header-title">{{ cardModalTitle }}</h2>
        </template>

        <CardCarousel
          v-model="slideIndex"
          :cards="activeCardRow"
          :desktop="props.desktop"
          :disabled="cardModalDisabled"
          @btn-click="emit('play-sound', 'selectcard')"
        ></CardCarousel>
      </CardModal>

      <div class="deck-manager-header">
        <div class="header-container">
          <button
            aria-label="Previous"
            class="prev-btn"
            :class="{ disabled: invalidUnitTotal }"
            :disabled="disabled || invalidUnitTotal"
            type="button"
            @click="changeFaction(factionIndex - 1), emit('play-sound', 'selectcard')"
          >
            <v-icon class="icon" name="fa-chevron-circle-left" role="button" />
          </button>

          <div class="heading">
            <div
              v-if="localCardCollection"
              class="flag-icon"
              :class="[factionKeys[factionIndex]]"
            ></div>
            <h1 class="faction-title">{{ factionKeys[factionIndex] }}</h1>
          </div>

          <button
            aria-label="Next"
            class="next-btn"
            :class="{ disabled: invalidUnitTotal }"
            :disabled="disabled || invalidUnitTotal"
            type="button"
            @click="changeFaction(factionIndex + 1), emit('play-sound', 'selectcard')"
          >
            <v-icon class="icon" name="fa-chevron-circle-right" role="button" />
          </button>
        </div>
      </div>

      <div class="deck-manager-main" ref="deckManagerMain">
        <div class="deck-manager-deck">
          <div class="deck-manager-stats">
            <div class="deck-heading">
              <h2 class="deck-title">Deck</h2>
              <div class="deck-manager-stat-badge">{{ totalDeckCards }}</div>
            </div>

            <div class="deck-stat" :class="{ error: invalidUnitTotal }">
              <h3 class="deck-stat-title">Unit Cards</h3>
              <div v-if="invalidUnitTotal" class="invalid-total">
                <div class="total">{{ totalUnitCards }}</div>
                /22
              </div>
              <div v-else class="deck-manager-stat-badge">{{ totalUnitCards }}</div>
            </div>
            <!--          <div v-if="localLeaderCards" class="deck-manager-leader">-->
            <!--            <div-->
            <!--              class="avatar"-->
            <!--              :style="{-->
            <!--                backgroundImage: `url(${-->
            <!--                  localLeaderCards[factionKeys[factionIndex]].selected.imageUrl-->
            <!--                })`-->
            <!--              }"-->
            <!--            ></div>-->
            <!--          </div>-->
            <div class="deck-stat">
              <h3 class="deck-stat-title">Special Cards</h3>
              <div class="deck-manager-stat-badge">{{ totalSpecialCards }}</div>
            </div>
            <div class="deck-stat">
              <h3 class="deck-stat-title">Total Strength</h3>
              <div class="deck-manager-stat-badge">{{ totalUnitStrength }}</div>
            </div>
          </div>

          <div class="deck-cards">
            <div v-if="noDeckCards" class="no-cards">
              <p>Cards added to your deck will appear here.</p>
            </div>
            <template v-else>
              <template v-for="(cardArr, key) in deckCards" :key="key">
                <div v-if="cardArr.length > 0" class="combat-container">
                  <div class="deck-manager-type-heading">
                    <div class="combat-type-badge">
                      <v-icon class="icon" :name="cardArr[0].typeIcon || 'la-star-of-life-solid'" />
                    </div>
                    <h3 class="combat-type-title">
                      {{ String(key) }}
                      {{ key === 'special' ? 'Cards' : 'Combat' }}
                    </h3>
                  </div>

                  <div class="deck-manager-card-row">
                    <SmallCard
                      v-for="(card, i) in cardArr"
                      :ability-icon="card.abilityIcon"
                      :active="card.active"
                      :animation-name="card.animationName"
                      :class="{ active: key === activeDeckRowKey && i === slideIndex }"
                      :default-value="card.defaultValue"
                      :desktop="props.desktop"
                      :disabled="disabled"
                      :hero="card.hero"
                      :image-url="card.imageUrl"
                      :key="i"
                      :name="card.name"
                      role="button"
                      :tabindex="disabled ? '-1' : '0'"
                      :type-icon="card.typeIcon"
                      :value="card.value"
                      @card-click="deckCardClick(card, key, i)"
                      @card-enter="deckCardClick(card, key, i)"
                      @card-space="deckCardClick(card, key, i)"
                    />
                  </div>
                </div>
              </template>
            </template>
          </div>
        </div>

        <div class="deck-manager-collection">
          <div
            v-show="drawerActive && !props.desktop"
            class="collection-drawer-screen"
            :class="{ active: drawerActive && !props.desktop }"
            @click="toggleDrawer"
            @touchend="endDrawerScreenSwipe"
            @touchstart="startDrawerScreenSwipe"
          ></div>

          <div
            class="collection-drawer"
            :class="{ active: drawerActive && !props.desktop }"
            @touchend="endDrawerContentSwipe"
            @touchstart="startDrawerContentSwipe"
          >
            <div
              :aria-label="props.desktop ? undefined : 'Toggle Drawer'"
              class="collection-drawer-toolbar"
              :role="props.desktop ? undefined : 'button'"
              :tabindex="disabled ? '-1' : '0'"
              @click="handleDrawerClick"
              @keydown.enter="toggleDrawer"
              @keydown.space="toggleDrawer"
              @pointercancel="cancelDrawerSwipe"
              @pointerdown="startDrawerSwipe"
              @pointerup="endDrawerSwipe"
              @touchend.stop
              @touchstart.stop
            >
              <div class="collection-heading">
                <h2 class="collection-title">Collection</h2>
                <div v-if="currentFactionCollection" class="deck-manager-stat-badge">
                  {{ currentFactionCollection.collection.length }}
                </div>
                <div v-if="collectionContainsNew" class="new-pill">
                  <div class="new-pill-content">NEW</div>
                </div>
              </div>

              <v-icon
                v-if="!props.desktop"
                class="arrow-icon"
                :name="drawerActive ? 'fa-chevron-down' : 'fa-chevron-up'"
                role="button"
              />
            </div>

            <div
              class="collection-drawer-cards"
              @touchend="endDrawerContentSwipe"
              @touchstart="startDrawerContentSwipe"
            >
              <div v-if="noCollectionCards" class="no-cards">
                <p>Unlocked cards will appear here.</p>
              </div>
              <template v-for="(cardArr, key) in collectionCards" :key="key">
                <template v-if="cardArr.length > 0">
                  <div class="combat-container">
                    <div class="deck-manager-type-heading">
                      <div class="combat-type-badge">
                        <v-icon
                          class="icon"
                          :name="cardArr[0].typeIcon || 'la-star-of-life-solid'"
                        />
                      </div>
                      <h3 class="combat-type-title">
                        {{ String(key) }}
                        {{ key === 'special' ? 'Cards' : 'Combat' }}
                      </h3>
                    </div>

                    <div class="deck-manager-card-row">
                      <SmallCard
                        v-for="(card, i) in cardArr"
                        :ability-icon="card.abilityIcon"
                        :active="card.active"
                        :animation-name="card.animationName"
                        :class="{ active: key === activeCollectionRowKey && i === slideIndex }"
                        :default-value="card.defaultValue"
                        :desktop="props.desktop"
                        :disabled="disabled"
                        :hero="card.hero"
                        :image-url="card.imageUrl"
                        :key="i"
                        :name="card.name"
                        :new="card.new"
                        role="button"
                        tabindex="0"
                        :type-icon="card.typeIcon"
                        :value="card.value"
                        @card-click="collectionCardClick(card, key, i)"
                        @card-enter="collectionCardClick(card, key, i)"
                        @card-space="collectionCardClick(card, key, i)"
                      />
                    </div>
                  </div>
                </template>
              </template>
            </div>
          </div>
        </div>
      </div>

      <div class="deck-manager-footer">
        <template v-if="preMatch">
          <button
            class="btn primary"
            :class="{ disabled: invalidUnitTotal, large: props.desktop }"
            :disabled="disabled || invalidUnitTotal"
            type="button"
            @click="factionSelected"
          >
            Select
          </button>
          <button
            class="btn"
            :class="{ large: props.desktop }"
            :disabled="disabled"
            type="button"
            @click="emit('cancel')"
          >
            Back
          </button>
        </template>

        <template v-else>
          <button
            class="btn primary"
            :class="{ disabled: invalidUnitTotal, large: props.desktop }"
            :disabled="disabled || invalidUnitTotal"
            type="button"
            @click="save"
          >
            Save
          </button>
          <button
            class="btn"
            :class="{ large: props.desktop }"
            :disabled="disabled"
            type="button"
            @click="emit('cancel')"
          >
            Cancel
          </button>
        </template>
      </div>
    </div>
  </div>
</template>

<style>
.deck-manager {
  width: 100%;
  height: 100vh;
  height: 100dvh;
  min-width: 320px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow-x: hidden;
  overflow-y: auto;
  color: #ffffff;
  -webkit-user-select: none;
  user-select: none;
}

.deck-manager .deck-manager-container {
  position: relative;
  width: 100%;
  min-width: 320px;
  max-width: 1600px;
  height: 100%;
  max-height: 1200px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.deck-manager .deck-manager-header {
  padding: 10px 10px 0;
  display: flex;
  justify-content: center;
  align-items: center;
}

.deck-manager .deck-manager-header .header-container {
  display: flex;
  flex: 1;
  justify-content: space-between;
  align-items: center;
  max-width: 420px;
}

.deck-manager .deck-manager-header .heading {
  display: flex;
  align-items: center;
  gap: 10px;
}

.deck-manager .deck-manager-header .faction-title {
  font-size: 24px;
  text-transform: capitalize;
}

.deck-manager .deck-manager-header .prev-btn,
.deck-manager .deck-manager-header .next-btn {
  width: 40px;
  height: 40px;
  padding: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  border: none;
  border-radius: 999px;
  color: #ffffff;
  background: none;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.deck-manager .deck-manager-header .prev-btn .icon,
.deck-manager .deck-manager-header .next-btn .icon {
  width: 40px;
  height: 40px;
}

.deck-manager .deck-manager-header .prev-btn.disabled,
.deck-manager .deck-manager-header .next-btn.disabled {
  color: #444444;
  cursor: not-allowed;
}

.deck-manager .deck-manager-header .prev-btn .icon,
.deck-manager .deck-manager-header .next-btn .icon {
  transition: color 100ms ease-out;
}

.deck-manager .deck-manager-header .prev-btn:hover:not(.disabled) .icon,
.deck-manager .deck-manager-header .next-btn:hover:not(.disabled) .icon {
  color: #e7e7e7;
}

.deck-manager .deck-manager-header .flag-icon {
  width: 26px;
  height: 26px;
  border: 2px solid #ffffff;
  border-radius: 999px;
  background-position: center;
  background-size: cover;
}

.deck-manager .deck-manager-header .flag-icon.british {
  background-image: url('./../assets/images/british-flag.png');
}

.deck-manager .deck-manager-header .flag-icon.french {
  background-image: url('./../assets/images/french-flag.png');
}

.deck-manager .deck-manager-header .flag-icon.spanish {
  background-image: url('./../assets/images/spanish-flag.png');
}

.deck-manager .deck-manager-header .flag-icon.undead {
  background-image: url('./../assets/images/undead-flag.png');
}

.deck-manager .deck-manager-main {
  position: relative;
  display: flex;
  flex-direction: column;
  flex: 1 1;
  overflow: hidden;
  border-radius: 0 0 10px 10px;
}

.deck-manager .deck-manager-stat-badge {
  width: 25px;
  height: 25px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  font-size: 12px;
  line-height: 1;
  font-weight: 800;
  color: #000000;
  background-color: #ffffff;
}

.deck-manager .deck-manager-deck {
  min-height: 0;
  padding: 0 10px;
  display: flex;
  flex-direction: column;
  flex: 1 1;
  gap: 10px;
}

.deck-manager .deck-manager-stats {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
}

.deck-manager .deck-heading {
  display: flex;
  flex: 1;
  align-items: center;
  gap: 5px;
}

.deck-manager .deck-title {
  font-size: 15px;
}

.deck-manager .deck-stat-title {
  max-width: 46px;
  text-align: right;
  font-size: 10px;
  font-weight: bold;
}

.deck-manager .deck-stat {
  display: flex;
  align-items: center;
  gap: 5px;
}

.deck-manager .deck-stat.error {
  color: #ff2525;
}

.deck-manager .invalid-total {
  display: flex;
  align-items: center;
  font-size: 14px;
  font-weight: 600;
}

.deck-manager .invalid-total .total {
  font-size: 22px;
  line-height: 22px;
  font-weight: 900;
}

.deck-manager .deck-cards {
  padding-bottom: 10px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  overflow-y: auto;
}

.deck-manager .combat-container {
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.13);
}

.deck-manager .deck-manager-collection {
  flex: 0 0 45px;
  box-shadow: 0 -10px 10px 0 rgba(0, 0, 0, 0.25);
}

.deck-manager .collection-drawer-screen {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  background: #000000;
  opacity: 0;
  transition: opacity 0.2s linear;
}

.deck-manager .collection-drawer-screen.active {
  opacity: 0.5;
}

.deck-manager .collection-drawer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 45px;
  display: flex;
  flex-direction: column;
  border-radius: 10px 10px 0 0;
  background-color: #007661;
  box-shadow: 0 -10px 10px 0 rgba(0, 0, 0, 0.25);
  transition: height 0.2s cubic-bezier(0.82, 0.085, 0.395, 0.895);
  -webkit-tap-highlight-color: transparent;
}

.deck-manager .collection-drawer.active {
  height: 80%;
}

.deck-manager .collection-drawer-toolbar {
  padding: 0 10px;
  display: flex;
  flex: 0 0 45px;
  align-items: center;
  justify-content: space-between;
  border-radius: 10px;
  cursor: pointer;
  transition: background-color 100ms ease-out;
  touch-action: none;
}

.deck-manager .collection-drawer-toolbar .collection-heading {
  display: flex;
  align-items: center;
  gap: 5px;
}

.deck-manager .collection-drawer-toolbar .collection-title {
  font-size: 15px;
}

.deck-manager .collection-drawer-toolbar .new-pill {
  padding: 2px;
  font-size: 10px;
  font-weight: 600;
  color: #ffffff;
  border-radius: 999px;
  background-image: linear-gradient(to right, #f44bd5 0%, #c8d1ff 100%);
}

.deck-manager .collection-drawer-toolbar .new-pill .new-pill-content {
  padding: 3px 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  border-radius: 999px;
  background-color: #000000;
}

.deck-manager .collection-drawer-toolbar .arrow-icon {
  width: 30px;
  height: 30px;
}

.deck-manager .collection-drawer-cards {
  padding: 0 10px 10px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  overflow-y: auto;
}

.deck-manager .no-cards {
  text-align: center;
  font-weight: 500;
  color: #ffffff;
}

.deck-manager .no-cards p {
  padding: 30px;
}

.deck-manager .deck-manager-type-heading {
  display: flex;
  align-items: center;
  gap: 6px;
}

.deck-manager .deck-manager-type-heading .combat-type-badge {
  width: 20px;
  height: 20px;
  margin-top: auto;
  display: flex;
  align-self: end;
  align-items: center;
  justify-content: center;
  border: 1px solid #92631e;
  border-radius: 999px;
  box-sizing: border-box;
  color: #000000;
  background: radial-gradient(50% 50% at 50% 50%, #f3c135 0%, #dd8511 100%);
}

.deck-manager .deck-manager-type-heading .combat-type-badge .icon {
  width: 14px;
  height: 14px;
}

.deck-manager .deck-manager-type-heading .combat-type-title {
  font-size: 12px;
  text-transform: capitalize;
}

.deck-manager .deck-manager-card-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

/*.deck-manager .deck-manager-leader {
  position: relative;
  height: 100%;
  width: 60px;
}

.deck-manager .deck-manager-leader .avatar {
  z-index: 1000;
  position: absolute;
  top: -5px;
  left: 0;
  width: 60px;
  height: 60px;
  border: 5px solid #000000;
  box-sizing: border-box;
  border-radius: 999px;
  background-repeat: no-repeat;
  background-position: center center;
  background-size: cover;
}*/

.deck-manager .deck-cards::-webkit-scrollbar,
.deck-manager .collection-drawer-cards::-webkit-scrollbar {
  -webkit-appearance: none;
  width: 5px;
}

.deck-manager .deck-cards::-webkit-scrollbar-thumb,
.deck-manager .collection-drawer-cards::-webkit-scrollbar-thumb {
  border-radius: 4px;
  background-color: rgba(255, 255, 255, 0.5);
  -webkit-box-shadow: 0 0 1px rgba(255, 255, 255, 0.5);
}

.deck-manager .deck-manager-footer {
  padding-bottom: 10px;
  display: flex;
  flex-direction: row-reverse;
  justify-content: center;
  align-items: center;
  gap: 10px;
}

/* Card Modal */

.deck-manager .card-modal .card-modal-header .combat-type-badge {
  width: 32px;
  height: 32px;
  margin-top: auto;
  display: flex;
  align-self: end;
  align-items: center;
  justify-content: center;
  border: 1px solid #92631e;
  border-radius: 999px;
  box-sizing: border-box;
  color: #000000;
  background: radial-gradient(50% 50% at 50% 50%, #f3c135 0%, #dd8511 100%);
}

.deck-manager .card-modal .card-modal-header .combat-type-badge .icon {
  width: 22px;
  height: 22px;
}

.deck-manager .card-modal .card-modal-header .card-modal-header-title {
  font-size: 15px;
}

/* Narrow Mobile Screen Styles */

@media (max-width: 359px) and (orientation: portrait) {
  .deck-manager .deck-manager-deck {
    padding: 0;
  }

  .deck-manager .deck-manager-stats {
    gap: 8px;
  }
}

/* Desktop Styles */

.deck-manager.desktop .deck-manager-container {
  gap: 20px;
}

.deck-manager.desktop .deck-manager-header {
  padding-top: 40px;
}

.deck-manager.desktop .deck-manager-header .header-container {
  max-width: 500px;
}

.deck-manager.desktop .deck-manager-header .heading {
  gap: 15px;
}

.deck-manager.desktop .deck-manager-header .faction-title {
  font-size: 40px;
}

.deck-manager.desktop .deck-manager-header .flag-icon {
  width: 36px;
  height: 36px;
}

.deck-manager.desktop .deck-manager-header .prev-btn,
.deck-manager.desktop .deck-manager-header .next-btn {
  width: 50px;
  height: 50px;
}

.deck-manager.desktop .deck-manager-header .prev-btn .icon,
.deck-manager.desktop .deck-manager-header .next-btn .icon {
  width: 50px;
  height: 50px;
}

.deck-manager.desktop .deck-manager-main {
  padding: 0 20px;
  flex-direction: row;
  gap: 20px;
}

.deck-manager.desktop .deck-manager-stat-badge {
  width: 30px;
  height: 30px;
  font-size: 14px;
}

.deck-manager.desktop .deck-manager-stats {
  gap: 20px;
}

.deck-manager.desktop .deck-heading {
  gap: 8px;
}

.deck-manager.desktop .deck-title {
  font-size: 22px;
}

.deck-manager.desktop .deck-stat {
  flex-direction: column-reverse;
  gap: 7px;
}

.deck-manager.desktop .deck-stat-title {
  max-width: none;
  text-align: center;
  font-size: 13px;
}

.deck-manager.desktop .invalid-total {
  height: 30px;
  font-size: 18px;
}

.deck-manager.desktop .invalid-total .total {
  font-size: 30px;
}

.deck-manager.desktop .deck-manager-deck,
.deck-manager.desktop .deck-manager-collection {
  padding: 0;
  flex: 1;
}

.deck-manager.desktop .deck-manager-deck {
  gap: 20px;
}

.deck-manager.desktop .deck-cards {
  padding-bottom: 0;
  border-radius: 10px;
}

.deck-manager.desktop .collection-drawer {
  position: relative;
  bottom: auto;
  left: auto;
  right: auto;
  height: 100%;
  border-radius: 10px;
}

.deck-manager.desktop .collection-drawer-toolbar {
  padding: 15px 20px;
  flex-basis: auto;
  cursor: default;
}

.deck-manager.desktop .collection-drawer-toolbar .collection-heading {
  gap: 8px;
}

.deck-manager.desktop .collection-drawer-toolbar .collection-title {
  font-size: 22px;
}

.deck-manager.desktop .collection-drawer-toolbar .new-pill {
  padding: 3px;
  font-size: 12px;
}

.deck-manager.desktop .collection-drawer-toolbar .new-pill .new-pill-content {
  padding: 4px 7px;
  font-size: 12px;
}

.deck-manager.desktop .collection-drawer-cards {
  padding: 0 20px 20px;
}

.deck-manager.desktop .deck-manager-type-heading {
  gap: 12px;
}

.deck-manager.desktop .deck-manager-type-heading .combat-type-title {
  font-size: 18px;
}

.deck-manager.desktop .deck-manager-type-heading .combat-type-badge {
  width: 28px;
  height: 28px;
}

.deck-manager.desktop .deck-manager-type-heading .combat-type-badge .icon {
  width: 20px;
  height: 20px;
}

/*.deck-manager.desktop .deck-manager-leader {
    width: 100px;
  }

  .deck-manager.desktop .deck-manager-leader .avatar {
    top: -10px;
    width: 100px;
    height: 100px;
    border: 8px solid #000000;
  }*/

/* Card Modal (Desktop) */

.deck-manager.desktop .card-modal .card-modal-header .combat-type-badge {
  width: 50px;
  height: 50px;
  border-width: 2px;
}

.deck-manager.desktop .card-modal .card-modal-header .combat-type-badge .icon {
  width: 34px;
  height: 34px;
}

.deck-manager.desktop .card-modal .card-modal-header .card-modal-header-title {
  font-size: 22px;
}

.deck-manager.desktop .deck-manager-footer {
  padding-bottom: 40px;
  gap: 20px;
}
</style>

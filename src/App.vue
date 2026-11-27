<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
// import { RouterLink, RouterView } from 'vue-router'
import confetti from 'canvas-confetti'
import { Howl } from 'howler'
import { type Card, type CardCollection } from '@/types'
import DeckManagerView from './views/DeckManagerView.vue'
import GameBoardView from './views/GameBoardView.vue'
import MainMenuView from './views/MainMenuView.vue'
import AwardBadge from './components/AwardBadge.vue'
import CardUnlockModal from './components/CardUnlockModal.vue'
import SettingSlider from './components/SettingSlider.vue'
import StandardModal from './components/StandardModal.vue'
import {
  defaultCards,
  defaultSpanishCards,
  defaultUndeadCards,
  defaultLeaderCards,
  unlockableCards
} from './data/cards'
import { defaultAwards } from './data/awards'

// GLOBAL DATA

const cpuDifficulty = 0.2

const gameIsActive = ref(false)
const gameBoardDisabled = ref(false)
const mainMenuIsActive = ref(false)
const mainMenuDisabled = ref(false)
const deckManagerIsActive = ref(false)
const deckManagerIsPreMatch = ref(false)
const deckManagerFaction = ref<string | undefined>(undefined)
const isDesktop = ref(false)
const loading = ref(true)
const showContinueBtn = ref(false)
const titleSequenceHasPlayed = ref(false)

// These collection bindings are reassigned when localStorage is loaded
// and/or when the player saves changes in DeckManagerView
let playerCardCollection: CardCollection = JSON.parse(JSON.stringify(defaultCards))
let playerLeaderCards: typeof defaultLeaderCards = JSON.parse(JSON.stringify(defaultLeaderCards))
let opponentCardCollection: CardCollection = JSON.parse(JSON.stringify(defaultCards))
let opponentLeaderCards: typeof defaultLeaderCards = JSON.parse(JSON.stringify(defaultLeaderCards))

// These selections are assigned when a faction/deck is chosen
let selectedPlayerDeck: Card[] = []
let selectedPlayerLeader: Card
let selectedOpponentDeck: Card[] = []
let selectedOpponentLeader: Card

const playerAwards = ref<typeof defaultAwards>(JSON.parse(JSON.stringify(defaultAwards)))
const awardsModal = ref<InstanceType<typeof StandardModal> | null>(null)
const howToPlayModal = ref<InstanceType<typeof StandardModal> | null>(null)
const settingsModal = ref<InstanceType<typeof StandardModal> | null>(null)

let playerWins = 0

const unlockedCard = ref<Card | undefined>(undefined)
const unlockedDeckCards = ref<Card[] | undefined>(undefined)
const unlockedDeckFaction = ref<string | undefined>(undefined)
const cardUnlockModal = ref<InstanceType<typeof CardUnlockModal> | null>(null)
const allCardsUnlocked = ref(false)

// These Howl instances are initialised later by the preload/setup functions
let themeSongSound: Howl
let deckManagerSong: Howl

let themeSongFadeTimeout: number | undefined
const themeSongFadeDuration = 12000
let themeSongStopTimer: ReturnType<typeof setTimeout> | undefined

const musicTracks: Howl[] = []
const numberOfMusicTracks = 6
let currentMusicTrackIndex: number | null = null
let prevMusicTrackIndex: number | null = null
let musicPlayerActive = false
let musicPlayerStopTimer: number | null = null

const musicVolumeLevel = ref(1)
const soundEffectVolumeLevel = ref(1)
const maxMusicVolume = 0.3
const maxSoundEffectVolume = 5

interface SoundEffect {
  sound: Howl
  baseVolume: number
}

const soundEffects: Record<string, SoundEffect> = {}

interface FactionAndCollection {
  faction: string
  collection: CardCollection
}

// Resolve a runtime string to a key that TypeScript knows belongs to the object
function getObjectKey<T extends object>(object: T, key: string): keyof T {
  if (!Object.prototype.hasOwnProperty.call(object, key)) {
    throw new Error(`Unknown key \"${key}\"`)
  }

  return key as keyof T
}

function getObjectValues<T extends object>(object: T): Array<NonNullable<T[keyof T]>> {
  return Object.values(object).filter(
    (value): value is NonNullable<T[keyof T]> => value !== undefined && value !== null
  )
}

// CardCollection uses specific faction keys rather than a general string index signature.
// This type represents the non-null value stored under any valid faction key.
type FactionCardCollection = NonNullable<CardCollection[keyof CardCollection]>

function getFactionCollections(collection: CardCollection): FactionCardCollection[] {
  return Object.values(collection).filter(
    (factionCollection): factionCollection is FactionCardCollection =>
      factionCollection !== undefined && factionCollection !== null
  )
}

function getFactionCollection(collection: CardCollection, faction: string): FactionCardCollection {
  const factionKey = getObjectKey(collection, faction)
  const factionCollection = collection[factionKey]

  if (factionCollection === undefined || factionCollection === null) {
    throw new Error(`No card collection exists for faction \"${faction}\"`)
  }

  return factionCollection
}

// Resolve a runtime key and ensure its value is present before using it.
function getObjectValue<T extends object>(object: T, key: string): NonNullable<T[keyof T]> {
  const typedKey = getObjectKey(object, key)
  const value = object[typedKey]

  if (value === undefined || value === null) {
    throw new Error(`No value exists for key \"${key}\"`)
  }

  return value as NonNullable<T[keyof T]>
}

// COMPUTED DATA

const awardsCount = computed((): number => {
  return getObjectValues(playerAwards.value).filter((award) => award.active).length
})

// GLOBAL HOOKS

onMounted(() => {
  loading.value = true
  onResize()
  window.addEventListener('resize', onResize)
  preload()
})

// GLOBAL METHODS

function onResize() {
  const width = window.innerWidth
  const height = window.innerHeight

  isDesktop.value = height >= 900 && width >= 630
}

async function preload() {
  await loadLocalStorage()
  await preloadSounds()

  initializeMusicPlayer()
  initializeDeckManagerSong()

  // Preload card collections
  for (const factionCollection of getFactionCollections(playerCardCollection)) {
    factionCollection.collection = await preloadCards(factionCollection.collection)
    factionCollection.deck = await preloadCards(factionCollection.deck)
  }
  for (const factionCollection of getFactionCollections(opponentCardCollection)) {
    factionCollection.collection = await preloadCards(factionCollection.collection)
    factionCollection.deck = await preloadCards(factionCollection.deck)
  }

  // Preload leader cards
  for (const leaderFaction of getObjectValues(playerLeaderCards)) {
    leaderFaction.collection = await preloadCards(leaderFaction.collection)
    leaderFaction.selected = (await preloadCards([leaderFaction.selected]))[0]
  }
  for (const leaderFaction of getObjectValues(opponentLeaderCards)) {
    leaderFaction.collection = await preloadCards(leaderFaction.collection)
    leaderFaction.selected = (await preloadCards([leaderFaction.selected]))[0]
  }

  // Preload faction flag images
  await loadImage(new URL(`./assets/images/british-flag.png`, import.meta.url).href)
  await loadImage(new URL(`./assets/images/french-flag.png`, import.meta.url).href)
  await loadImage(new URL(`./assets/images/spanish-flag.png`, import.meta.url).href)
  await loadImage(new URL(`./assets/images/undead-flag.png`, import.meta.url).href)

  // Preload title screen background image
  await loadImage(new URL(`./assets/images/main-menu-bg.jpg`, import.meta.url).href)
  showContinueBtn.value = true
}

async function preloadSounds() {
  try {
    const [
      ambush,
      bite,
      coin,
      double,
      drawCard,
      fatBastard,
      hero,
      matchDraw,
      matchLose,
      matchWin,
      muster,
      placeCard,
      plague,
      playCard,
      roundDraw,
      roundLose,
      roundStart,
      roundWin,
      scorch,
      selectCard,
      statIncrease,
      swapCard,
      themeSong,
      toasty,
      turn,
      zelda
    ] = await Promise.all([
      createHowl('ambush.wav', 1),
      createHowl('bite.wav', 1),
      createHowl('coin.wav', 5),
      createHowl('double.wav', 1),
      createHowl('draw-card.wav', 1),
      createHowl('fat-bastard.mp3', 1),
      createHowl('hero.wav', 1),
      createHowl('match-draw.wav', 1),
      createHowl('match-lose.wav', 1),
      createHowl('match-win.mp3', 1),
      createHowl('muster.wav', 2),
      createHowl('place-card.wav', 1),
      createHowl('plague.wav', 1.5),
      createHowl('play-card.wav', 1),
      createHowl('round-draw.wav', 1),
      createHowl('round-lose.wav', 1),
      createHowl('round-start.wav', 0.7),
      createHowl('round-win.wav', 1),
      createHowl('scorch.wav', 1),
      createHowl('select-card.mp3', 0.2),
      createHowl('stat-increase.wav', 0.5),
      createHowl('swap-card.wav', 2),
      createHowl('sharpe-theme.mp3', 1),
      createHowl('toasty.mp3', 1.5),
      createHowl('turn.wav', 1.5),
      createHowl('zelda-secret.mp3', 3)
    ])

    soundEffects.ambush = { sound: ambush, baseVolume: 1 }
    soundEffects.bite = { sound: bite, baseVolume: 1 }
    soundEffects.coin = { sound: coin, baseVolume: 5 }
    soundEffects.double = { sound: double, baseVolume: 1 }
    soundEffects.drawcard = { sound: drawCard, baseVolume: 1 }
    soundEffects.fatbastard = { sound: fatBastard, baseVolume: 1 }
    soundEffects.hero = { sound: hero, baseVolume: 1 }
    soundEffects.matchdraw = { sound: matchDraw, baseVolume: 1 }
    soundEffects.matchlose = { sound: matchLose, baseVolume: 1 }
    soundEffects.matchwin = { sound: matchWin, baseVolume: 1 }
    soundEffects.muster = { sound: muster, baseVolume: 2 }
    soundEffects.placecard = { sound: placeCard, baseVolume: 1 }
    soundEffects.plague = { sound: plague, baseVolume: 1.5 }
    soundEffects.playcard = { sound: playCard, baseVolume: 1 }
    soundEffects.rounddraw = { sound: roundDraw, baseVolume: 1 }
    soundEffects.roundlose = { sound: roundLose, baseVolume: 1 }
    soundEffects.roundstart = { sound: roundStart, baseVolume: 0.7 }
    soundEffects.roundwin = { sound: roundWin, baseVolume: 1 }
    soundEffects.scorch = { sound: scorch, baseVolume: 1 }
    soundEffects.selectcard = { sound: selectCard, baseVolume: 0.2 }
    soundEffects.statincrease = { sound: statIncrease, baseVolume: 0.5 }
    soundEffects.swapcard = { sound: swapCard, baseVolume: 2 }
    soundEffects.toasty = { sound: toasty, baseVolume: 1.5 }
    soundEffects.turn = { sound: turn, baseVolume: 1.5 }
    soundEffects.zelda = { sound: zelda, baseVolume: 3 }

    themeSongSound = themeSong
  } catch {
    console.error('Error preloading sounds')
  }
}

function createHowl(fileName: string, volume: number) {
  return new Promise<Howl>((resolve, reject) => {
    const newSound = new Howl({
      src: [new URL(`./assets/audio/${fileName}`, import.meta.url).href],
      volume: getSoundEffectVolume(volume),
      preload: true,
      onload: () => {
        resolve(newSound)
      },
      onloaderror: () => {
        console.error('Failed to load sound: ', fileName)
        reject()
      }
    })
  })
}

function scheduleThemeSongFade() {
  clearTimeout(themeSongFadeTimeout)

  if (!themeSongSound?.playing()) return
  if (gameIsActive.value) return

  const duration = themeSongSound.duration()
  const seek = Number(themeSongSound.seek())

  if (!duration) return

  const remainingTime = (duration - seek) * 1000
  const fadeDelay = Math.max(0, remainingTime - themeSongFadeDuration)

  themeSongFadeTimeout = window.setTimeout(() => {
    if (!themeSongSound.playing()) return
    if (gameIsActive.value) return

    const currentVolume = themeSongSound.volume()
    const remainingTime = Math.max(
      0,
      (themeSongSound.duration() - Number(themeSongSound.seek())) * 1000
    )

    const fadeDuration = Math.min(themeSongFadeDuration, remainingTime)

    if (currentVolume > 0 && fadeDuration > 0) {
      themeSongSound.fade(currentVolume, 0, fadeDuration)

      setTimeout(() => {
        themeSongSound.stop()
      }, fadeDuration)
    }
  }, fadeDelay)
}

function stopThemeSong(fadeDuration: number = 0) {
  clearTimeout(themeSongFadeTimeout)
  clearTimeout(themeSongStopTimer)

  if (!themeSongSound) return

  if (fadeDuration > 0 && themeSongSound.volume() > 0) {
    const currentVolume = themeSongSound.volume()

    themeSongSound.fade(currentVolume, 0, fadeDuration)

    themeSongStopTimer = setTimeout(() => {
      themeSongSound.stop()
      themeSongStopTimer = undefined
    }, fadeDuration)
  } else {
    themeSongSound.stop()
  }
}

function initializeMusicPlayer() {
  for (let i = 0; i < numberOfMusicTracks; i++) {
    musicTracks.push(
      new Howl({
        src: [new URL(`./assets/audio/music-track-${i + 1}.mp3`, import.meta.url).href],
        autoplay: false,
        loop: false,
        volume: getMusicVolume(musicVolumeLevel.value),
        onend: () => {
          if (!musicPlayerActive) return
          playRandomMusicTrack()
        },
        onloaderror: () => {
          console.error('Failed to load game music')
        }
      })
    )
  }
}

function playRandomMusicTrack() {
  let randomIndex = getRandomTrackIndex()

  if (prevMusicTrackIndex === null && currentMusicTrackIndex === null) {
    prevMusicTrackIndex = currentMusicTrackIndex = randomIndex
  } else {
    prevMusicTrackIndex = currentMusicTrackIndex
    currentMusicTrackIndex = randomIndex
  }

  musicTracks[randomIndex].volume(getMusicVolume(musicVolumeLevel.value))
  musicTracks[randomIndex].play()
  musicPlayerActive = true
}

function getRandomTrackIndex() {
  let randomIndex
  do {
    randomIndex = Math.floor(Math.random() * numberOfMusicTracks)
  } while (randomIndex === currentMusicTrackIndex || randomIndex === prevMusicTrackIndex)
  return randomIndex
}

function stopMusicPlayer(fadeDuration: number = 0) {
  musicPlayerActive = false

  if (musicPlayerStopTimer !== null) {
    clearTimeout(musicPlayerStopTimer)
    musicPlayerStopTimer = null
  }

  if (currentMusicTrackIndex === null) return

  const track = musicTracks[currentMusicTrackIndex]
  const currentVolume = track.volume()

  if (fadeDuration > 0 && currentVolume > 0) {
    track.fade(currentVolume, 0, fadeDuration)

    musicPlayerStopTimer = window.setTimeout(() => {
      track.stop()
      musicPlayerStopTimer = null
    }, fadeDuration)
  } else {
    track.stop()
  }
}

function setMusicVolume(volume: number) {
  musicVolumeLevel.value = volume

  for (const track of musicTracks) {
    track.volume(getMusicVolume(volume))
  }

  deckManagerSong?.volume(getMusicVolume(volume))
  themeSongSound?.volume(getMusicVolume(volume))

  scheduleThemeSongFade()

  localStorage.setItem('musicVolume', volume.toString())
}

function getMusicVolume(volume: number) {
  return volume * maxMusicVolume
}

function initializeDeckManagerSong() {
  deckManagerSong = new Howl({
    src: [new URL(`./assets/audio/over-the-hills-and-far-away.mp3`, import.meta.url).href],
    loop: true,
    volume: getMusicVolume(musicVolumeLevel.value),
    onfade: () => {
      deckManagerSong.stop()
    },
    onloaderror: () => {
      console.error('Failed to load deck manager song')
    }
  })
}

function playSound(name: string) {
  const soundEffect = soundEffects[name]

  if (!soundEffect) {
    console.error('Unknown sound: ', name)
    return
  }

  soundEffect.sound.play()
}

function setSoundEffectVolume(volume: number) {
  soundEffectVolumeLevel.value = volume

  for (const soundEffect of Object.values(soundEffects)) {
    soundEffect.sound.volume(getSoundEffectVolume(soundEffect.baseVolume))
  }

  localStorage.setItem('soundEffectVolume', volume.toString())
}

function getSoundEffectVolume(baseVolume: number) {
  return (baseVolume / maxSoundEffectVolume) * soundEffectVolumeLevel.value
}

function loadLocalStorage() {
  return new Promise<void>((resolve) => {
    // Read card collections from localStorage
    let retrievedPlayerCards: string | null = localStorage.getItem('playerCards')
    if (retrievedPlayerCards) {
      playerCardCollection = JSON.parse(retrievedPlayerCards)
    }
    let retrievedPlayerLeaderCards: string | null = localStorage.getItem('playerLeaderCards')
    if (retrievedPlayerLeaderCards) {
      playerLeaderCards = JSON.parse(retrievedPlayerLeaderCards)
    }
    let retrievedOpponentCards: string | null = localStorage.getItem('opponentCards')
    if (retrievedOpponentCards) {
      opponentCardCollection = JSON.parse(retrievedOpponentCards)
    }
    let retrievedOpponentLeaderCards: string | null = localStorage.getItem('opponentLeaderCards')
    if (retrievedOpponentLeaderCards) {
      opponentLeaderCards = JSON.parse(retrievedOpponentLeaderCards)
    }

    // Read awards from localStorage
    let retrievedAwards: string | null = localStorage.getItem('awards')
    if (retrievedAwards) {
      playerAwards.value = JSON.parse(retrievedAwards)
    }

    // Read total player wins from localStorage
    let retrievedWins: string | null = localStorage.getItem('playerWins')
    if (retrievedWins) {
      playerWins = JSON.parse(retrievedWins)
    }

    // Read all cards unlocked flag from localStorage
    let retrievedAllCardsBool: string | null = localStorage.getItem('allCardsUnlocked')
    if (retrievedAllCardsBool) {
      allCardsUnlocked.value = JSON.parse(retrievedAllCardsBool)
    }

    // Read music / sound volume levels from localStorage
    let retrievedMusicVolume: string | null = localStorage.getItem('musicVolume')
    if (retrievedMusicVolume) {
      musicVolumeLevel.value = Number(retrievedMusicVolume)
    }
    let retrievedSoundEffectVolume: string | null = localStorage.getItem('soundEffectVolume')
    if (retrievedSoundEffectVolume) {
      soundEffectVolumeLevel.value = Number(retrievedSoundEffectVolume)
    }

    resolve()
  })
}

async function preloadCards(cards: Card[]): Promise<Card[]> {
  for (const card of cards) {
    const imageUrl = new URL(`./assets/images/${card.image}`, import.meta.url).href
    card.imageUrl = imageUrl
    await loadImage(imageUrl)
  }

  // Always return the array, including when it is empty.
  return cards
}

function loadImage(imageUrl: string) {
  return new Promise<void>((resolve) => {
    let img = new Image()
    img.onload = () => {
      resolve()
    }
    img.onerror = (err) => {
      console.error('Failed to load image: ', imageUrl, err)
      resolve()
    }
    img.src = imageUrl
  })
}

function showMainMenu() {
  loading.value = false
  showContinueBtn.value = false

  clearTimeout(themeSongStopTimer)
  clearTimeout(themeSongFadeTimeout)

  stopMusicPlayer(2000)

  themeSongSound.stop()
  themeSongSound.volume(getMusicVolume(musicVolumeLevel.value))
  themeSongSound.play()

  gameIsActive.value = false

  scheduleThemeSongFade()

  setTimeout(
    () => {
      mainMenuIsActive.value = true
    },
    titleSequenceHasPlayed.value ? 0 : 1500
  )
}

function showDeckManager(preMatch: boolean, faction?: string) {
  deckManagerIsPreMatch.value = preMatch
  deckManagerFaction.value = faction

  stopMusicPlayer(4000)
  stopThemeSong(4000)

  gameIsActive.value = false
  mainMenuIsActive.value = false

  setTimeout(() => {
    deckManagerIsActive.value = true
    deckManagerSong.volume(getMusicVolume(musicVolumeLevel.value))
    deckManagerSong.play()
  }, 1000)
}

function cancelDeckManager() {
  deckManagerIsActive.value = false
  deckManagerSong.fade(deckManagerSong.volume(), 0, 1200)

  // Timeout to allow song to fade out
  setTimeout(() => {
    showMainMenu()
  }, 1200)
}

function deckManagerSave(collection: CardCollection) {
  playerCardCollection = collection
  deckManagerIsActive.value = false
  deckManagerSong.fade(deckManagerSong.volume(), 0, 1200)

  saveCardsToStorage(() => {
    // Timeout to allow song to fade out
    setTimeout(() => {
      showMainMenu()
    }, 1200)
  })
}

async function showAwards(): Promise<void> {
  const modal = awardsModal.value
  if (!modal) return

  mainMenuDisabled.value = true
  try {
    await modal.show()
  } finally {
    mainMenuDisabled.value = false
  }
}

async function showHowToPlay(): Promise<void> {
  const modal = howToPlayModal.value
  if (!modal) return

  mainMenuDisabled.value = true
  try {
    await modal.show()
  } finally {
    mainMenuDisabled.value = false
  }
}

async function showSettings(): Promise<void> {
  const modal = settingsModal.value
  if (!modal) return

  mainMenuDisabled.value = true
  try {
    await modal.show()
  } finally {
    mainMenuDisabled.value = false
  }
}

function playGame() {
  mainMenuIsActive.value = false
  soundEffects.double.sound.play()
  clearTimeout(themeSongFadeTimeout)

  // Timeout to allow Main Menu to fade out
  setTimeout(() => {
    showDeckManager(true)
  }, 1000)
}

function setupGameAndStart(deckSelection: FactionAndCollection) {
  // Select a random opponent faction (excluding player's chosen faction)'
  const factionsArray = Object.keys(playerCardCollection).filter(
    (faction) => faction !== deckSelection.faction
  )
  // Select a random faction from the array and set as the opponent's faction
  const opponentFaction = factionsArray[Math.floor(Math.random() * factionsArray.length)]
  if (!opponentFaction) {
    throw new Error('No opponent faction is available.')
  }

  loading.value = true
  deckManagerIsActive.value = false
  playerCardCollection = deckSelection.collection

  deckManagerSong.fade(deckManagerSong.volume(), 0, 1200)
  playRandomMusicTrack()

  saveCardsToStorage(() => {
    // Resolve each faction entry and verify it exists before using it.
    const playerFactionCollection = getFactionCollection(
      playerCardCollection,
      deckSelection.faction
    )
    const playerLeaderFaction = getObjectValue(playerLeaderCards, deckSelection.faction)
    const opponentFactionCollection = getFactionCollection(opponentCardCollection, opponentFaction)
    const opponentLeaderFaction = getObjectValue(opponentLeaderCards, opponentFaction)

    // Set decks and leaders based on player's faction choice
    selectedPlayerDeck = playerFactionCollection.deck
    selectedPlayerLeader = playerLeaderFaction.selected

    selectedOpponentDeck = opponentFactionCollection.deck
    selectedOpponentLeader = opponentLeaderFaction.selected

    // Timeout to allow loader to fade in
    setTimeout(() => {
      gameIsActive.value = true
    }, 200)
  })
}

function skip() {
  clearTimeout(themeSongFadeTimeout)

  themeSongSound.stop()
  themeSongSound.seek(17.9)
  themeSongSound.volume(getMusicVolume(musicVolumeLevel.value))
  themeSongSound.play()

  scheduleThemeSongFade()
}

function saveCardsToStorage(callback?: Function) {
  localStorage.setItem('playerCards', JSON.stringify(playerCardCollection))
  localStorage.setItem('playerLeaderCards', JSON.stringify(playerLeaderCards))
  localStorage.setItem('opponentCards', JSON.stringify(opponentCardCollection))
  localStorage.setItem('opponentLeaderCards', JSON.stringify(opponentLeaderCards))

  if (callback) {
    callback()
  }
}

function saveAwardsToStorage(awardKeys: string[]) {
  for (const awardKey of awardKeys) {
    const typedAwardKey = getObjectKey(playerAwards.value, awardKey)
    playerAwards.value[typedAwardKey].active = true
  }
  localStorage.setItem('awards', JSON.stringify(playerAwards.value))
}

function loadingChange(val: boolean) {
  loading.value = val
}

function showCardUnlockModal(faction: string): void {
  window.setTimeout(async () => {
    const modal = cardUnlockModal.value

    if (!modal) {
      gameBoardDisabled.value = false
      return
    }

    try {
      const result = await modal.show()
      if (result === true) {
        showDeckManager(true, faction)
      }
    } finally {
      gameBoardDisabled.value = false
    }
  }, 1000)
}

async function determineCardUnlock() {
  playerWins++
  localStorage.setItem('playerWins', JSON.stringify(playerWins))

  confetti({
    particleCount: 100,
    spread: 70,
    origin: { y: 0.6 },
    zIndex: 9500
  })

  if (!allCardsUnlocked.value) {
    // If there's an unlockable card match...
    if (unlockableCards[playerWins]) {
      // Disable GameBoardView
      gameBoardDisabled.value = true

      let card = unlockableCards[playerWins]

      // Preload unlocked card. preloadCards always resolves to a Card[] array.
      card = (await preloadCards([card]))[0]
      card.new = true

      // Resolve each faction entry and verify it exists before using it.
      const playerFactionCollection = getFactionCollection(playerCardCollection, card.faction)
      const opponentFactionCollection = getFactionCollection(opponentCardCollection, card.faction)

      // Copy card to player's collection
      playerFactionCollection.collection.push(card)

      // Determine if a card should be removed from the opponent's deck and placed in their collection
      // If the card replaces an existing deck card, ie. it's a unit card
      if (card.type !== 'special') {
        // Find the card with the lowest 'removePriority' value and move it to the relevant faction's collection
        const minIndex = opponentFactionCollection.deck.reduce(
          (minIdx: number, item: Card, idx: number, arr: Card[]) => {
            const curr = item.removePriority ?? Infinity
            const min = arr[minIdx]?.removePriority ?? Infinity
            return curr < min ? idx : minIdx
          },
          0
        )

        if (opponentFactionCollection.deck[minIndex]?.removePriority !== undefined) {
          opponentFactionCollection.collection.push(
            opponentFactionCollection.deck.splice(minIndex, 1)[0]
          )
        }
      }

      // Add the unlocked card to opponent's deck
      opponentFactionCollection.deck.push(card)

      // Set global unlocked card
      unlockedCard.value = card

      // Reset global unlocked deck
      unlockedDeckCards.value = []

      showCardUnlockModal(card.faction)

      // Determine if all cards are now unlocked
      const objKeysArr = Object.getOwnPropertyNames(unlockableCards)
      const finalKey = objKeysArr[objKeysArr.length - 1]

      if (playerWins === Number(finalKey)) {
        allCardsUnlocked.value = true
        localStorage.setItem('allCardsUnlocked', JSON.stringify(allCardsUnlocked.value))
        // Unlock 'Card Master' award
        saveAwardsToStorage(['cardmaster'])
      }

      // Save player / opponent card collections to localStorage
      saveCardsToStorage()
    }
    // Unlock Spanish deck
    else if (playerWins === 8) {
      // Get the Undead starter deck and save it to each player's card collection
      playerCardCollection.spanish = {
        collection: [],
        deck: []
      }
      opponentCardCollection.spanish = {
        collection: [],
        deck: []
      }
      playerCardCollection.spanish.deck = await preloadCards(
        JSON.parse(JSON.stringify(defaultSpanishCards))
      )
      opponentCardCollection.spanish.deck = await preloadCards(
        JSON.parse(JSON.stringify(defaultSpanishCards))
      )
      saveCardsToStorage()

      // Reset global unlocked card
      unlockedCard.value = undefined

      // Set global unlocked deck
      unlockedDeckFaction.value = 'spanish'
      unlockedDeckCards.value = []
      // Bandolero card
      unlockedDeckCards.value.push(JSON.parse(JSON.stringify(playerCardCollection.spanish.deck[9])))
      // Cuadrillero card
      unlockedDeckCards.value.push(
        JSON.parse(JSON.stringify(playerCardCollection.spanish.deck[15]))
      )
      // Sharpshooter card
      unlockedDeckCards.value.push(JSON.parse(JSON.stringify(playerCardCollection.spanish.deck[1])))

      showCardUnlockModal('spanish')
    }
    // Unlock Undead deck
    else if (playerWins === 53) {
      // Get the Undead starter deck and save it to each player's card collection
      playerCardCollection.undead = {
        collection: [],
        deck: []
      }
      opponentCardCollection.undead = {
        collection: [],
        deck: []
      }
      playerCardCollection.undead.deck = await preloadCards(
        JSON.parse(JSON.stringify(defaultUndeadCards))
      )
      opponentCardCollection.undead.deck = await preloadCards(
        JSON.parse(JSON.stringify(defaultUndeadCards))
      )
      saveCardsToStorage()

      // Reset global unlocked card
      unlockedCard.value = undefined

      // Set global unlocked deck
      unlockedDeckFaction.value = 'undead'
      unlockedDeckCards.value = []
      // Ghoul: Hagman card
      unlockedDeckCards.value.push(JSON.parse(JSON.stringify(playerCardCollection.undead.deck[15])))
      // Werewolf card
      unlockedDeckCards.value.push(JSON.parse(JSON.stringify(playerCardCollection.undead.deck[6])))
      // Vampire card
      unlockedDeckCards.value.push(JSON.parse(JSON.stringify(playerCardCollection.undead.deck[8])))

      showCardUnlockModal('undead')
    }
  }
}

async function unlockAllCards() {
  // If the Spanish deck hasn't been unlocked, get the Spanish starter deck and save it to each player's card collection
  if (!playerCardCollection.spanish) {
    playerCardCollection.spanish = {
      collection: [],
      deck: []
    }
    opponentCardCollection.spanish = {
      collection: [],
      deck: []
    }
    playerCardCollection.spanish.deck = await preloadCards(
      JSON.parse(JSON.stringify(defaultSpanishCards))
    )
    opponentCardCollection.spanish.deck = await preloadCards(
      JSON.parse(JSON.stringify(defaultSpanishCards))
    )
  }
  // If the Undead deck hasn't been unlocked, get the Undead starter deck and save it to each player's card collection
  if (!playerCardCollection.undead) {
    playerCardCollection.undead = {
      collection: [],
      deck: []
    }
    opponentCardCollection.undead = {
      collection: [],
      deck: []
    }
    playerCardCollection.undead.deck = await preloadCards(
      JSON.parse(JSON.stringify(defaultUndeadCards))
    )
    opponentCardCollection.undead.deck = await preloadCards(
      JSON.parse(JSON.stringify(defaultUndeadCards))
    )
  }

  // Move all cards that are normally moved from player / opponent 'deck' to 'collection' (cards that have a 'removePriority')
  for (const factionCollection of getFactionCollections(playerCardCollection)) {
    for (let i = 0; i < factionCollection.deck.length; i++) {
      const deckCard = factionCollection.deck[i]

      if (deckCard.removePriority) {
        factionCollection.collection.push(deckCard)
        factionCollection.deck.splice(i, 1)
        i--
      }
    }
  }

  for (const factionCollection of getFactionCollections(opponentCardCollection)) {
    for (let i = 0; i < factionCollection.deck.length; i++) {
      const deckCard = factionCollection.deck[i]

      if (deckCard.removePriority) {
        factionCollection.collection.push(deckCard)
        factionCollection.deck.splice(i, 1)
        i--
      }
    }
  }

  // Copy unlockable cards to each player's collection or deck
  for (const key of Object.keys(unlockableCards) as Array<keyof typeof unlockableCards>) {
    // Only copy cards that haven't yet been unlocked
    if (Number(key) > playerWins) {
      let unlockedCard = unlockableCards[key]

      // Preload unlocked card. preloadCards always resolves to a Card[] array.
      unlockedCard = (await preloadCards([unlockedCard]))[0]

      // Resolve each faction entry and verify it exists before using it.
      const playerFactionCollection = getFactionCollection(
        playerCardCollection,
        unlockedCard.faction
      )
      const opponentFactionCollection = getFactionCollection(
        opponentCardCollection,
        unlockedCard.faction
      )

      // If the unlocked card is usually replaced by an incoming card in the deck, move it straight to the card collection
      if (unlockedCard.removePriority) {
        playerFactionCollection.collection.push(unlockedCard)
        opponentFactionCollection.collection.push(unlockedCard)
      } else {
        playerFactionCollection.deck.push(unlockedCard)
        opponentFactionCollection.deck.push(unlockedCard)
      }
    }
  }

  saveCardsToStorage()

  // Unlock 'Card Master' award
  saveAwardsToStorage(['cardmaster'])

  // Flag all cards as unlocked
  allCardsUnlocked.value = true
  localStorage.setItem('allCardsUnlocked', JSON.stringify(allCardsUnlocked.value))

  confetti({
    particleCount: 100,
    spread: 70,
    origin: { y: 0.6 }
  })

  // Zelda unlock sound effect
  soundEffects.zelda.sound.play()
}
</script>

<template>
  <transition name="fast-fade">
    <div v-if="loading" class="loader" :class="{ desktop: isDesktop }" role="alert">
      <template v-if="showContinueBtn">
        <div class="save-warning">
          <v-icon animation="pulse" class="icon" name="fa-regular-save" speed="fast" />Note: Your
          progress is saved to this device
        </div>

        <button class="btn" :class="{ large: isDesktop }" type="button" @click="showMainMenu">
          Continue
        </button>
      </template>
      <template v-else
        ><v-icon animation="spin" class="icon" name="la-spinner-solid" />Loading</template
      >
    </div>
  </transition>

  <CardUnlockModal
    :card="unlockedCard"
    :deck="unlockedDeckCards"
    :desktop="isDesktop"
    :faction="unlockedDeckFaction"
    ref="cardUnlockModal"
  ></CardUnlockModal>

  <StandardModal
    :buttons="['Close']"
    :desktop="isDesktop"
    no-primary
    ref="awardsModal"
    :title="`Awards (${awardsCount}/${Object.keys(playerAwards).length})`"
  >
    <div class="awards-gallery" :class="{ desktop: isDesktop }">
      <div class="awards-grid">
        <div v-for="(award, key) in playerAwards" class="award-container" :key="key">
          <AwardBadge
            :active="award.active"
            :desktop="isDesktop"
            :icon="award.icon"
            :name="award.name"
            :type="String(key)"
          ></AwardBadge>
          <p v-html="award.description" class="description"></p>
        </div>
      </div>
    </div>
  </StandardModal>

  <StandardModal
    :buttons="['Close']"
    :desktop="isDesktop"
    no-primary
    ref="howToPlayModal"
    title="How to Play"
  >
    <div class="how-to-play" :class="{ desktop: isDesktop }">
      <ol class="how-to-play-list">
        <li class="list-item">
          <v-icon class="list-icon" name="oi-stack" />
          <div class="list-text">
            Each player is dealt <strong>10 random cards</strong> from their deck
          </div>
        </li>
        <li class="list-item">
          <v-icon class="list-icon" name="gi-card-play" />
          <div class="list-text">
            Players take it in turns to place <strong>cards of different values</strong> on the
            board
          </div>
        </li>
        <li class="list-item">
          <v-icon class="list-icon" fill="#d89803" name="oi-star-fill" />
          <div class="list-text">
            When both players have <strong>"passed"</strong>, the
            <strong>highest total card value</strong> wins the round
          </div>
        </li>
      </ol>

      <div class="catch-text">
        <strong>The catch:</strong> The match is the <strong>best of 3 rounds</strong>, so commit
        your cards wisely
      </div>

      <div class="divider"></div>

      <div class="tip-container">
        <div class="tip-item">
          <v-icon class="tip-icon" name="oi-light-bulb" />
          <div class="tip-text">
            <strong>Tip:</strong> Consider <strong>passing</strong> and saving your cards for
            subsequent rounds
          </div>
        </div>

        <div class="tip-item">
          <v-icon class="tip-icon" name="oi-light-bulb" />
          <div class="tip-text">
            <strong>Tip:</strong> Some cards have <strong>special abilities</strong>... Playing them
            at the right time is key to winning
          </div>
        </div>
      </div>
    </div>
  </StandardModal>

  <StandardModal
    :buttons="['Close']"
    :desktop="isDesktop"
    no-primary
    ref="settingsModal"
    title="Settings"
  >
    <div class="modal-panel" :class="{ desktop: isDesktop }">
      <h2 class="modal-panel-title">Volume</h2>
      <SettingSlider
        v-model="musicVolumeLevel"
        :desktop="isDesktop"
        icon-false="md-musicoff"
        icon-true="md-musicnote"
        label="Music"
        @update:model-value="setMusicVolume"
      />
      <SettingSlider
        v-model="soundEffectVolumeLevel"
        :desktop="isDesktop"
        icon-false="md-volumeoff-round"
        icon-true="md-volumeup-round"
        label="Sound"
        @update:model-value="setSoundEffectVolume"
      />
    </div>
  </StandardModal>

  <transition name="slow-fade">
    <MainMenuView
      v-if="mainMenuIsActive"
      :awards-count="awardsCount"
      :desktop="isDesktop"
      :disabled="mainMenuDisabled"
      :disable-logo-click="allCardsUnlocked"
      :show-menu="titleSequenceHasPlayed"
      @loading-change="loadingChange"
      @manage-deck="showDeckManager"
      @play="playGame"
      @play-sound="playSound"
      @show-awards="showAwards"
      @show-how-to-play="showHowToPlay"
      @show-settings="showSettings"
      @skip="skip"
      @title-sequence-end="titleSequenceHasPlayed = true"
      @unlock-all-cards="unlockAllCards"
    ></MainMenuView>
  </transition>

  <transition name="fast-fade">
    <DeckManagerView
      v-if="deckManagerIsActive"
      :card-collection="playerCardCollection"
      :desktop="isDesktop"
      :leader-cards="playerLeaderCards"
      :pre-match="deckManagerIsPreMatch"
      :preselected-faction="deckManagerFaction"
      @cancel="cancelDeckManager"
      @faction-selected="setupGameAndStart"
      @play-sound="playSound"
      @save="deckManagerSave"
    ></DeckManagerView>
  </transition>

  <transition name="fast-fade">
    <GameBoardView
      v-if="gameIsActive"
      :cpu-difficulty="cpuDifficulty"
      :desktop="isDesktop"
      :disabled="gameBoardDisabled"
      :music-volume="musicVolumeLevel"
      :opponent-cards="selectedOpponentDeck"
      :opponent-leader-card="selectedOpponentLeader"
      :player-cards="selectedPlayerDeck"
      :player-leader-card="selectedPlayerLeader"
      :sound-volume="soundEffectVolumeLevel"
      @loading-change="loadingChange"
      @player-win="determineCardUnlock"
      @play-sound="playSound"
      @save-awards="saveAwardsToStorage"
      @show-menu="showMainMenu"
      @update:music-volume="setMusicVolume"
      @update:sound-volume="setSoundEffectVolume"
    ></GameBoardView>
  </transition>
</template>

<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue'
import { CalendarPlus, ChevronLeft, ChevronRight, MapPin, Phone, Play, X } from 'lucide-vue-next'
import Angkor from './Angkor.vue'
import Bouquet from './Bouquet.vue'
import Corners from './Corners.vue'
import HeartSparkle from './HeartSparkle.vue'
import Lotus from './Lotus.vue'
import Medallion from './Medallion.vue'
import Roof from './Roof.vue'
import RouteMap from './RouteMap.vue'
import Sunrise from './Sunrise.vue'
import { parents, program, wedding } from './wedding.js'
import whitePortrait from './assets/white-portrait.jpg'
import whiteHeart from './assets/white-heart.jpg'
import whiteBouquet from './assets/white-bouquet.jpg'
import whiteSeated from './assets/white-seated.jpg'
import khmerClose from './assets/khmer-close.jpg'
import khmerEmbrace from './assets/khmer-embrace.jpg'
import khmerGarden from './assets/khmer-garden.jpg'
import khmerGaze from './assets/khmer-gaze.jpg'
import khmerLean from './assets/khmer-lean.jpg'
import mapQr from './assets/map-qr.png'

// បន្ថែមឈ្មោះភ្ញៀវក្នុង link៖ ?to=ឈ្មោះភ្ញៀវ
const guest = new URLSearchParams(location.search).get('to')?.trim().slice(0, 80) || 'ភ្ញៀវកិត្តិយស'

// cover → doors → opening → open
const stage = ref('cover')
const main = ref(null)
const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches
const timers = []
const later = (fn, ms) => timers.push(setTimeout(fn, ms))
function openCover() {
  if (stage.value !== 'cover') return
  if (reduced) return finish()
  stage.value = 'doors'
  later(openDoors, 1900)
}
function openDoors() {
  if (stage.value !== 'doors') return
  stage.value = 'opening'
  later(finish, 2300)
}
async function finish() {
  stage.value = 'open'
  document.documentElement.classList.remove('locked')
  await nextTick()
  main.value?.focus({ preventScroll: true })
}
onMounted(() => {
  history.scrollRestoration = 'manual'
  window.scrollTo(0, 0)
  document.documentElement.classList.add('locked')
})
onUnmounted(() => {
  timers.forEach(clearTimeout)
  document.documentElement.classList.remove('locked')
})

// Animate parts in every time their screen comes up: v-reveal, v-reveal:left, :right, :zoom, :fade, optional delay in ms
const seen = new IntersectionObserver((entries) => entries.forEach(({ target, isIntersecting, intersectionRatio }) => {
  if (!isIntersecting) target.classList.remove('shown')
  else if (intersectionRatio >= 0.12) target.classList.add('shown')
}), { threshold: [0, 0.12] })
const sides = ['left', 'right']
const vReveal = {
  mounted(el, { value, arg }) {
    el.classList.add('reveal')
    if (arg) el.classList.add(`from-${arg}`)
    if (value) el.style.transitionDelay = `${value}ms`
    seen.observe(el)
  },
  unmounted: (el) => seen.unobserve(el),
}

// Next button: finish a screen that is taller than the phone first, then move to the next one. On the last screen it returns to the start.
const atEnd = ref(false)
const progress = ref(0)
function nextScreen() {
  if (atEnd.value) return window.scrollTo({ top: 0, behavior: reduced ? 'auto' : 'smooth' })
  const y = window.scrollY
  const h = window.innerHeight
  const screens = [...document.querySelectorAll('.screen')]
  const now = screens.findLast((el) => el.offsetTop <= y + 10) ?? screens[0]
  const rest = now.offsetTop + now.offsetHeight - (y + h)
  window.scrollTo({ top: rest > 40 ? y + Math.min(rest, h * 0.8) : now.offsetTop + now.offsetHeight, behavior: reduced ? 'auto' : 'smooth' })
}
const checkEnd = () => {
  const end = document.documentElement.scrollHeight - window.innerHeight
  progress.value = Math.min(1, Math.max(0, window.scrollY / end))
  atEnd.value = window.scrollY >= end - 60
}
onMounted(() => window.addEventListener('scroll', checkEnd, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', checkEnd))

const now = ref(Date.now())
let timer
onMounted(() => { timer = setInterval(() => { now.value = Date.now() }, 1000) })
onUnmounted(() => clearInterval(timer))

const khmer = (n) => String(n).padStart(2, '0').replace(/\d/g, (d) => '០១២៣៤៥៦៧៨៩'[d])
const left = computed(() => Math.max(0, new Date(wedding.start).getTime() - now.value))
const countdown = computed(() => {
  const s = Math.floor(left.value / 1000)
  return [
    ['ថ្ងៃ', Math.floor(s / 86400)],
    ['ម៉ោង', Math.floor(s / 3600) % 24],
    ['នាទី', Math.floor(s / 60) % 60],
    ['វិនាទី', s % 60],
  ]
})

const stamp = new Date(wedding.start).toISOString().replace(/[-:]|\.\d+/g, '')
const calendarUrl = 'https://calendar.google.com/calendar/render?' + new URLSearchParams({
  action: 'TEMPLATE',
  text: `${wedding.title} ${wedding.groom.short} និង ${wedding.bride.short}`,
  dates: `${stamp}/${stamp}`,
  location: `${wedding.venue} ${wedding.address}`,
  details: wedding.mapUrl,
})

// Each album fills one screen: wide photo, two tall photos, wide photo
const albums = [
  [khmerGaze, khmerEmbrace, khmerGarden, khmerLean],
  [whiteBouquet, whiteHeart, whitePortrait, whiteSeated],
]
const photos = albums.flat()
const dialog = ref(null)
const current = ref(0)
function show(photo) {
  current.value = photos.indexOf(photo)
  dialog.value.showModal()
}
const step = (n) => { current.value = (current.value + n + photos.length) % photos.length }
</script>

<template>
  <div v-if="stage !== 'open'" class="opening" :class="`is-${stage}`">
    <div class="doors" @click="openDoors">
      <div v-for="side in ['left', 'right']" :key="side" class="door" :class="side">
        <div class="panel"><Corners /></div>
        <div class="door-temple"><Angkor /></div>
        <div class="seal"><Medallion /></div>
      </div>
    </div>

    <section class="cover" :inert="stage !== 'cover'">
      <div class="cover-temple"><Angkor /></div>
      <div class="cover-card">
        <img class="cover-photo" :src="khmerEmbrace" alt="រូបថតកូនកំលោះ និងកូនក្រមុំ" />
        <Roof />
        <Bouquet class="on-left" />
        <Bouquet class="on-right" />
        <p class="moul cover-title">{{ wedding.title }}</p>
        <div class="cover-inner">
        <p class="moul cover-invite">សូមគោរពអញ្ជើញ</p>
        <div class="plaque">
          <svg v-for="n in 2" :key="n" viewBox="0 0 40 56" preserveAspectRatio="none" aria-hidden="true">
            <path d="M40 2H32C22 5 22 18 2 28 22 38 22 51 32 54H40" fill="#3a1210" stroke="#d3aa5b" stroke-width="3" />
            <path d="M12 28C20 25 23 20 26 12 30 18 30 24 27 28 30 32 30 38 26 44 23 36 20 31 12 28ZM31 9C36 13 38 20 36 27H40V9ZM31 47C36 43 38 36 36 29H40V47Z" fill="#d3aa5b" />
          </svg>
          <p>{{ guest }}</p>
        </div>
        <button class="play" @click="openCover"><span><Play :size="22" fill="currentColor" /></span>បើកសំបុត្រ</button>
        </div>
      </div>
    </section>
  </div>

  <div class="site" :class="{ live: stage === 'opening' || stage === 'open' }" :inert="stage !== 'open'">
    <main ref="main" tabindex="-1">
      <section id="home" class="screen hero">
        <img class="hero-photo" :src="khmerClose" alt="" />
        <div v-if="stage === 'opening' || stage === 'open'" class="petals" aria-hidden="true"><i v-for="n in 14" :key="n"></i></div>
        <HeartSparkle v-if="!reduced && (stage === 'opening' || stage === 'open')" />
        <Lotus />
        <div class="hero-text">
          <h1 class="moul">{{ wedding.groom.short }} <span>និង</span> {{ wedding.bride.short }}</h1>
          <p class="save">សូមរក្សាទុកកាលបរិច្ឆេទ</p>
          <p class="moul hero-date"><span>{{ wedding.parts.weekday }}</span><span>{{ wedding.parts.day }} {{ wedding.parts.month }}</span><span>{{ wedding.parts.year }}</span></p>
        </div>
      </section>

      <section class="screen sand flip"><div class="stage">
        <article class="sheet">
          <Corners />
          <h2 v-reveal class="moul">{{ wedding.title }}</h2>
          <div class="parents">
            <p v-for="(p, i) in parents" :key="p.km[0]" v-reveal:[sides[i]]>{{ p.km[0] }}<br />{{ p.km[1] }}</p>
          </div>
          <h3 v-reveal class="moul">មានកិត្តិយសសូមគោរពអញ្ជើញ</h3>
          <p v-reveal="120">ឯកឧត្តម លោកឧកញ៉ា លោកជំទាវ លោក លោកស្រី អ្នកនាង កញ្ញា និង ប្រិយមិត្តអញ្ជើញចូលរួមជាអធិបតី និងជាភ្ញៀវកិត្តិយស ដើម្បីប្រសិទ្ធពរជ័យសិរីសួស្តី ជ័យមង្គលក្នុង ពិធីរៀបអាពាហ៍ពិពាហ៍ កូនប្រុស-ស្រី របស់យើងខ្ញុំ ។</p>
          <div class="couple">
            <p v-reveal:left="250">កូនប្រុសនាម<strong class="moul">{{ wedding.groom.full }}</strong></p>
            <Medallion v-reveal:zoom />
            <p v-reveal:right="250">កូនស្រីនាម<strong class="moul">{{ wedding.bride.full }}</strong></p>
          </div>
        </article>
      </div></section>

      <section class="screen dark zoom"><div class="stage">
        <article class="sheet">
          <Corners />
          <div v-reveal:zoom class="datebox moul">
            <span class="month">ខែ{{ wedding.parts.month }}</span>
            <span class="line">{{ wedding.parts.weekday }}</span><b>{{ wedding.parts.day }}</b><span class="line">{{ wedding.parts.time }}</span>
            <span class="year">{{ wedding.parts.year }}</span>
          </div>
          <p v-reveal="150">ពិសាភោជនាហារប្រព្រឹត្តនៅ {{ wedding.lunarDate }} ត្រូវនឹងថ្ងៃ ទី១៣ ខែកុម្ភៈ ឆ្នាំ២០២៧ {{ wedding.time }} ស្ថិតនៅ{{ wedding.venue }} {{ wedding.address }} ដោយមេត្រីភាព។</p>
          <div v-reveal class="actions">
            <a class="btn" :href="wedding.mapUrl" target="_blank" rel="noreferrer"><MapPin :size="18" />មើលទីតាំង</a>
            <a class="btn ghost" :href="calendarUrl" target="_blank" rel="noreferrer"><CalendarPlus :size="18" />រក្សាទុកក្នុងប្រតិទិន</a>
          </div>
        </article>
      </div></section>

      <section class="screen sand slide"><div class="stage">
        <article class="sheet english" lang="en">
          <Corners />
          <p v-reveal class="script">The Wedding Invitation</p>
          <div class="parents">
            <p v-for="(p, i) in parents" :key="p.en[0]" v-reveal:[sides[i]]>{{ p.en[0] }}<br />{{ p.en[1] }}</p>
          </div>
          <p v-reveal>Cordially request the honor of your presence on the auspicious occasion of the wedding ceremony of our children</p>
          <p v-reveal:zoom class="script en-names">{{ wedding.groom.en }}<br />{{ wedding.bride.en }}</p>
          <p v-reveal>On Saturday, 13<sup>th</sup> February 2027, at 4:00 PM, at the groom’s house, Kamboa Village, Boeng Tranh Commune, Samrong District, Takeo Province. (Please see map) Thank you!</p>
        </article>
      </div></section>

      <section class="screen count" aria-label="រាប់ថយក្រោយ">
        <template v-if="left > 0">
          <h2 v-reveal class="moul">នៅសល់ពេល</h2>
          <dl>
            <div v-for="([label, value], i) in countdown" :key="label" v-reveal:zoom="i * 120"><dd><Transition name="tick" mode="out-in"><span :key="value">{{ khmer(value) }}</span></Transition></dd><dt>{{ label }}</dt></div>
          </dl>
        </template>
        <h2 v-else class="moul">សូមអរគុណចំពោះវត្តមានរបស់លោកអ្នក</h2>
        <Sunrise v-reveal:fade />
      </section>

      <section v-for="(day, d) in program" :key="day.title" class="screen light program" :class="d ? 'slide' : 'flip'"><div class="stage">
        <h2 v-if="!d" v-reveal class="moul">កម្មវិធីសិរីមង្គលអាពាហ៍ពិពាហ៍</h2>
        <h3 v-reveal class="moul">{{ day.title }}</h3>
        <p v-reveal class="day-date">{{ day.date }}</p>
        <ol>
          <li v-for="([time, text], i) in day.items" :key="time" v-reveal:[sides[i%2]]="i * 90"><time>{{ time }}</time><span>{{ text }}</span></li>
        </ol>
        <Angkor v-if="!d" v-reveal="300" />
      </div></section>

      <section v-for="(set, g) in albums" :key="g" class="screen photos" :class="g ? 'light zoom' : 'dark flip'"><div class="stage">
        <h2 v-reveal class="moul">{{ g ? 'សិរីសួស្តីអាពាហ៍ពិពាហ៍' : 'រូបភាពអនុស្សាវរីយ៍' }}</h2>
        <div class="album">
          <button v-for="(photo, i) in set" :key="photo" v-reveal:zoom="i * 160" :aria-label="`មើលរូបភាពទី ${khmer(photos.indexOf(photo) + 1)}`" @click="show(photo)">
            <img :src="photo" alt="" />
          </button>
        </div>
      </div></section>

      <section class="screen light place slide"><div class="stage">
        <h2 v-reveal class="moul">ទីតាំងកម្មវិធី</h2>
        <RouteMap v-reveal:fade />
        <a v-reveal class="btn" :href="wedding.mapUrl" target="_blank" rel="noreferrer"><MapPin :size="18" />បើកក្នុង Google Maps</a>
      </div></section>

      <section class="screen dark contact zoom"><div class="stage">
        <h3 v-reveal class="moul">{{ wedding.venue }}</h3>
        <p v-reveal>{{ wedding.address }}</p>
        <figure v-reveal:zoom><img :src="mapQr" width="132" height="132" alt="QR code ទីតាំងកម្មវិធី" /><figcaption>ស្កេនទីតាំងកម្មវិធី</figcaption></figure>
        <h2 v-reveal class="moul">ទំនាក់ទំនងម្ចាស់កម្មវិធី</h2>
        <div class="phones">
          <a v-for="(p, i) in wedding.phones" :key="p" v-reveal:zoom="i * 120" :href="`tel:${p.replaceAll(' ', '')}`"><Phone :size="18" />{{ p }}</a>
        </div>
      </div></section>

      <section class="screen dark farewell flip">
        <Bouquet class="on-left" />
        <Bouquet class="on-right" />
        <div class="stage">
          <article class="message">
            <Corners />
            <h2 v-reveal class="moul">សេចក្តីថ្លែងអំណរគុណ<br />និងសូមអភ័យទោស</h2>
            <p v-reveal="150">យើងខ្ញុំសូមថ្លែងអំណរគុណយ៉ាងជ្រាលជ្រៅចំពោះវត្តមានដ៏ខ្ពង់ខ្ពស់របស់ ឯកឧត្តម លោកឧកញ៉ា លោកជំទាវ លោក លោកស្រី អ្នកនាង កញ្ញា និងប្រិយមិត្តទាំងអស់។</p>
            <p v-reveal="300">សូមមេត្តាអភ័យទោស ប្រសិនបើយើងខ្ញុំពុំបានជួបអញ្ជើញដោយផ្ទាល់ ឬមានកំហុសឆ្គងក្នុងការសរសេរឈ្មោះ និងងារ។</p>
            <p v-reveal="450">សូមជូនពរឱ្យមានសុខភាពល្អ និងជោគជ័យគ្រប់ភារកិច្ច។</p>
            <p v-reveal:zoom="600" class="moul thanks">សូមអរគុណ!</p>
          </article>
        </div>
      </section>
    </main>

    <button v-if="stage === 'open'" class="next-screen" :class="{ up: atEnd, first: progress < 0.02 }" :aria-label="atEnd ? 'ត្រឡប់ទៅដើមវិញ' : 'ទំព័របន្ទាប់'" @click="nextScreen">
      <svg viewBox="-36 -36 72 72" aria-hidden="true">
        <g class="lotus-ring"><path v-for="n in 12" :key="n" :transform="`rotate(${n * 30})`" d="M0 -22C-10 -25 -8 -31 0 -36 8 -31 10 -25 0 -22Z" /></g>
        <circle class="face" r="24.500" />
        <circle class="track" r="21" />
        <circle class="done" r="21" pathLength="1" transform="rotate(-90)" :style="{ strokeDashoffset: 1 - progress }" />
        <g class="arrow-turn"><g class="arrows"><path d="M-7 -6.500 0 0 7 -6.500" /><path d="M-7 1.500 0 8 7 1.500" /></g></g>
      </svg>
    </button>

    <dialog ref="dialog" class="viewer" aria-label="រូបភាព" @click.self="dialog.close()" @keydown.left="step(-1)" @keydown.right="step(1)">
      <img :key="current" :src="photos[current]" :alt="`រូបភាពទី ${khmer(current + 1)}`" />
      <button class="close" aria-label="បិទ" @click="dialog.close()"><X /></button>
      <button class="prev" aria-label="រូបមុន" @click="step(-1)"><ChevronLeft /></button>
      <button class="next" aria-label="រូបបន្ទាប់" @click="step(1)"><ChevronRight /></button>
    </dialog>
  </div>
</template>

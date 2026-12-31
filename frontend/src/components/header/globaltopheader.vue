<script setup>
import { onMounted, onUnmounted, ref, watch } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import gratechLogo from '../../assets/optimized/gratech-company-logo.webp'

const menuOpen = ref(false)
const route = useRoute()
const headerRef = ref(null)

const links = [
	{ label: 'Home', to: '/', name: 'home' },
	{ label: 'About Us', to: '/about-us', name: 'about' },
	{ label: 'Our Services', to: '/our-services', name: 'services' },
	{ label: 'Our Clients', to: '/clients', name: 'clients' },
	{ label: 'Testimonials', to: '/testimonials', name: 'testimonials' },
	{ label: 'Contact Us', to: '/contact-us', name: 'contact' },
]

watch(() => route.fullPath, () => {
	menuOpen.value = false
})

function handleOutsideClick(event) {
	if (menuOpen.value && headerRef.value && !headerRef.value.contains(event.target)) {
		menuOpen.value = false
	}
}

function handleScroll() {
	if (menuOpen.value) {
		menuOpen.value = false
	}
}

onMounted(() => {
	document.addEventListener('pointerdown', handleOutsideClick)
	window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
	document.removeEventListener('pointerdown', handleOutsideClick)
	window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
	<header ref="headerRef" class="fixed top-0 right-0 left-0 z-10 bg-white font-[Avenir_Next,Avenir,Segoe_UI,sans-serif] text-[#080a12] shadow-[0_1px_0_rgb(13_18_56_/_12%)] transition-shadow duration-300 hover:shadow-none motion-reduce:transition-none">
		<div class="bg-[#0d1238] text-xs tracking-[0.04em] text-white max-[480px]:text-[10px]">
			<div class="mx-auto flex min-h-[34px] w-[calc(100%_-_48px)] max-w-[1240px] items-center justify-between gap-4 max-[980px]:w-[calc(100%_-_36px)] max-[480px]:min-h-9 max-[480px]:w-[calc(100%_-_28px)]">
				<span class="text-[13px] font-semibold max-[480px]:text-xs">Gratech Company</span>
				<a class="inline-flex items-center gap-2 text-[13px] font-semibold text-white no-underline transition-opacity duration-200 hover:opacity-75 motion-reduce:transition-none max-[480px]:gap-1.5 max-[480px]:text-xs" href="tel:+255710132903" aria-label="Call +255 710 132 903">
					<svg class="h-4 w-4 flex-none fill-none stroke-white max-[480px]:h-3.5 max-[480px]:w-3.5" viewBox="0 0 24 24" aria-hidden="true">
						<path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.79 19.79 0 0 1 2.12 4.18 2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.13.96.36 1.9.69 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.91.33 1.85.56 2.81.69A2 2 0 0 1 22 16.92Z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" />
					</svg>
					<span>+255 710 132 903</span>
				</a>
			</div>
		</div>

		<div class="mx-auto flex min-h-[82px] w-[calc(100%_-_48px)] max-w-[1240px] items-center justify-between gap-7 max-[980px]:min-h-[72px] max-[980px]:w-[calc(100%_-_36px)] max-[480px]:w-[calc(100%_-_28px)]">
			<RouterLink class="inline-flex flex-none items-center text-inherit no-underline" to="/" aria-label="Gratech home">
				<img class="block h-14 w-14 object-contain transition-transform duration-300 hover:scale-[1.04] motion-reduce:transition-none max-[480px]:h-12 max-[480px]:w-12" :src="gratechLogo" alt="GRATECH" />
			</RouterLink>

			<button
				class="group hidden h-12 w-12 flex-none cursor-pointer rounded bg-white p-3 transition-colors duration-200 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#0d1238] motion-reduce:transition-none max-[980px]:block"
				type="button"
				:aria-expanded="menuOpen"
				aria-controls="primary-navigation"
				:aria-label="menuOpen ? 'Close navigation menu' : 'Open navigation menu'"
				:data-menu-open="menuOpen"
				@click="menuOpen = !menuOpen"
			>
				<span class="my-1 block h-[3px] rounded-full bg-[#0d1238] transition-transform duration-200 motion-reduce:transition-none group-data-[menu-open=true]:translate-y-[6px] group-data-[menu-open=true]:rotate-45"></span>
				<span class="my-1 block h-[3px] rounded-full bg-[#0d1238] transition-[opacity,transform] duration-200 motion-reduce:transition-none group-data-[menu-open=true]:scale-x-0 group-data-[menu-open=true]:opacity-0"></span>
				<span class="my-1 block h-[3px] rounded-full bg-[#0d1238] transition-transform duration-200 motion-reduce:transition-none group-data-[menu-open=true]:-translate-y-[6px] group-data-[menu-open=true]:-rotate-45"></span>
			</button>

			<nav
				id="primary-navigation"
				class="flex items-center justify-end gap-[clamp(14px,2vw,28px)] max-[980px]:absolute max-[980px]:top-full max-[980px]:right-0 max-[980px]:z-20 max-[980px]:flex max-[980px]:w-[min(86vw,360px)] max-[980px]:max-h-[calc(100vh_-_116px)] max-[980px]:overflow-y-auto max-[980px]:flex-col max-[980px]:items-stretch max-[980px]:gap-1 max-[980px]:rounded-bl-2xl max-[980px]:border-l max-[980px]:border-b max-[980px]:border-[#e1e3ef] max-[980px]:bg-white max-[980px]:px-5 max-[980px]:py-4 max-[980px]:shadow-[0_18px_40px_rgb(13_18_56_/_18%)] max-[980px]:transition-[opacity,visibility] max-[980px]:duration-200 max-[980px]:ease-out motion-reduce:transition-none max-[980px]:data-[menu-open=true]:visible max-[980px]:data-[menu-open=true]:opacity-100 max-[980px]:data-[menu-open=true]:pointer-events-auto max-[980px]:data-[menu-open=false]:invisible max-[980px]:data-[menu-open=false]:opacity-0 max-[980px]:data-[menu-open=false]:pointer-events-none"
				:data-menu-open="menuOpen"
				aria-label="Main navigation"
			>
				<RouterLink
					v-for="link in links"
					:key="link.name"
					:to="link.to"
					:class="[
						'group relative whitespace-nowrap transition-[color,background-color] duration-200 ease-out focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#0d1238] motion-reduce:transition-none',
						link.name === 'contact'
							? 'rounded bg-[#080a12] px-[17px] py-3 text-[13px] font-semibold text-white hover:bg-[#0d1238] max-[980px]:mt-3 max-[980px]:rounded-xl max-[980px]:px-4 max-[980px]:py-3.5 max-[980px]:text-center'
							: 'px-0 py-[10px] text-[13px] font-semibold text-[#252735] hover:text-[#0d1238] max-[980px]:rounded-xl max-[980px]:px-4 max-[980px]:py-3.5 max-[980px]:text-sm max-[980px]:hover:bg-[#f4f5fb]',
						{ 'text-[#0d1238]': route.name === link.name && link.name !== 'contact' },
						{ 'bg-[#0d1238]': route.name === link.name && link.name === 'contact' },
						{ 'text-[#0d1238] max-[980px]:bg-[#f0f1fb]': route.name === link.name && link.name !== 'contact' },
					]"
					:aria-current="route.name === link.name ? 'page' : undefined"
					@click="menuOpen = false"
				>
					<span class="relative inline-block">
						{{ link.label }}
						<span
							v-if="link.name !== 'contact'"
							:class="[
								'absolute right-0 bottom-[-5px] left-0 h-0.5 origin-left scale-x-0 bg-[#0d1238] transition-transform duration-300 ease-out group-hover:scale-x-100 group-focus-visible:scale-x-100 motion-reduce:transition-none',
								{ 'scale-x-100': route.name === link.name },
							]"
						></span>
					</span>
				</RouterLink>
			</nav>
		</div>
	</header>
</template>

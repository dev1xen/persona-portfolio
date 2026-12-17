<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { Howl } from 'howler';

	interface MenuItem {
		id: string;
		label: string;
		desc: string;
		externalUrl?: string;
	}

	const menuItems: MenuItem[] = [
		{ id: 'about', label: 'INTRODUCTION', desc: 'Full-Stack & AI Engineer · Co-founder @ DuoDomain' },
		{ id: 'projects', label: 'PROJECTS', desc: 'Selected Web, API & AI Engineering Builds' },
		{ id: 'skills', label: 'SKILLS', desc: 'Frontend, Backend, Databases & AI Stack' },
		{ id: 'experience', label: 'EXPERIENCE', desc: 'DuoDomain Studio & Engineering Background' },
		{ id: 'contact', label: 'SOCIALS', desc: 'Direct Email & GitHub Links' }
	];

	let hovered = $state<string>('about');
	let isMusicPlaying = $state(false);
	let hasInteracted = false;

	let navSound: Howl | null = null;
	let bgm: Howl | null = null;

	onMount(() => {
		navSound = new Howl({
			src: ['/sfx/navigation.wav'],
			volume: 0.35
		});

		bgm = new Howl({
			src: ['/music/Color Your Night.mp3'],
			loop: true,
			volume: 0.35
		});

		const startAudioOnFirstClick = () => {
			if (!hasInteracted && bgm && !bgm.playing()) {
				hasInteracted = true;
				bgm.play();
				isMusicPlaying = true;
			}
		};

		window.addEventListener('click', startAudioOnFirstClick, { once: true });
		return () => window.removeEventListener('click', startAudioOnFirstClick);
	});

	onDestroy(() => {
		bgm?.stop();
		bgm?.unload();
		navSound?.unload();
	});

	function toggleMusic(e: MouseEvent) {
		e.stopPropagation();
		hasInteracted = true;
		if (!bgm) return;
		if (bgm.playing()) {
			bgm.pause();
			isMusicPlaying = false;
		} else {
			bgm.play();
			isMusicPlaying = true;
		}
	}

	function handleHover(id: string) {
		if (hovered !== id) {
			hovered = id;
			navSound?.play();
		}
	}

	function scrollToSection(id: string) {
		navSound?.play();
		const el = document.getElementById(id);
		if (el) {
			el.scrollIntoView({ behavior: 'smooth' });
		}
	}

	const activeDesc = $derived(
		menuItems.find((item) => item.id === hovered)?.desc ?? 'Scroll or click to explore'
	);
</script>

<svelte:head>
	<title>Viraj — Persona</title>
</svelte:head>

<div class="min-h-screen w-full overflow-x-hidden bg-[#c3d8eb] text-[#0c2340] selection:bg-[#003594] selection:text-white">
	<!-- Floating Top-Right BGM Button -->
	<div class="fixed top-5 right-6 z-50 flex items-center gap-3">
		<button
			type="button"
			onclick={toggleMusic}
			class="cursor-pointer -skew-x-12 border-2 border-cyan-300 bg-[#001233]/90 px-4 py-1.5 text-xs font-black tracking-widest text-cyan-200 shadow-lg transition hover:bg-cyan-300 hover:text-[#001845]"
		>
			<span class="block skew-x-12">
				{isMusicPlaying ? '♪ BGM: ON' : '♪ BGM: OFF'}
			</span>
		</button>
	</div>

	<!-- HERO: P3R PAUSE MENU START SCREEN -->
	<section class="relative flex h-screen w-full flex-col justify-between overflow-hidden bg-[#001845] p-6 text-white select-none md:p-12">
		<video
			autoplay
			loop
			muted
			playsinline
			class="pointer-events-none absolute inset-0 h-full w-full object-cover"
		>
			<source src="/background.mp4" type="video/mp4" />
		</video>

		<div class="pointer-events-none absolute inset-0 bg-gradient-to-r from-[#001845]/35 via-transparent to-[#002878]/70"></div>

		<!-- Left Title -->
		
		<div class="relative z-10 mt-2">
			<h1 class="-rotate-6 text-4xl leading-none font-black tracking-tight text-white drop-shadow-[0_4px_12px_rgba(0,0,0,0.6)] md:text-6xl">
				viraj's<br />
				<span class="text-cyan-300">persona</span>
			</h1>
		</div>

		<!-- Right Angled Mouse Menu -->
		<div class="relative z-10 my-auto flex justify-end pr-2 md:pr-12">
			<nav class="flex flex-col items-end gap-1.5">
				{#each menuItems as item}
					<button
						type="button"
						onmouseenter={() => handleHover(item.id)}
						onclick={() => scrollToSection(item.id)}
						class="group relative cursor-pointer px-5 py-1 text-right transition-all duration-150"
					>
						{#if hovered === item.id}
							<span class="absolute inset-0 -skew-x-12 bg-white shadow-[0_0_24px_rgba(34,211,238,0.8)]"></span>
						{/if}
						<span
							class="relative block -skew-x-6 text-3xl font-black tracking-tight italic transition-transform duration-150 md:text-5xl {hovered ===
							item.id
								? '-translate-x-2 text-[#e60012]'
								: 'text-cyan-300 drop-shadow-[0_3px_8px_rgba(0,20,80,0.9)] group-hover:text-white'}"
						>
							{item.label}
						</span>
					</button>
				{/each}
			</nav>
		</div>

		<!-- Bottom Command Bar -->
		<div class="relative z-10 flex items-end justify-between border-t border-cyan-300/40 pt-3">
			<div>
				<p class="text-xs font-bold tracking-widest text-cyan-300 uppercase">Command</p>
				<p class="text-base font-bold italic drop-shadow md:text-xl">{activeDesc}</p>
			</div>
			<button
				type="button"
				onclick={() => scrollToSection('about')}
				class="cursor-pointer text-xs font-bold tracking-widest text-cyan-200 uppercase transition hover:text-white"
			>
				SCROLL DOWN ↓
			</button>
		</div>
	</section>

	<!-- SECTION 1: INTRODUCTION (p3re.jp/en/ exact icy-blue editorial look) -->
	<section id="about" class="w-full bg-[#c3d8eb] px-6 py-24 md:px-16 lg:px-24">
		<div class="mx-auto grid max-w-6xl grid-cols-1 items-center gap-12 lg:grid-cols-12">
			<div class="lg:col-span-6">
				<h2 class="mb-8 font-serif text-5xl font-normal tracking-tight text-[#0d253f] md:text-6xl">
					Introduction
				</h2>
				<div class="space-y-5 text-base leading-relaxed text-[#1d3b5c] md:text-lg">
					<p>
						Building on the web doesn't have to be boring. I'm <strong class="font-semibold text-[#0d253f]">Viraj</strong>—a Full-Stack &amp; AI Engineer based in Mumbai, pursuing a B.E. in Computer Engineering.
					</p>
					<p>
						I co-run <strong class="font-semibold text-[#0d253f]">DuoDomain</strong>, a freelance web development and custom API studio helping local and growing businesses launch fast, modern digital products.
					</p>
					<p>
						From clean React &amp; Next.js interfaces to Supabase backends, Python/FastAPI services, and LLM/RAG pipelines—I focus on turning ideas into shipped, working code.
					</p>
				</div>
			</div>

			<!-- Right Visual Card (p3re.jp style framed panel) -->
			<div class="lg:col-span-6">
				<div class="relative overflow-hidden border-4 border-[#0d253f] bg-[#001845] p-8 text-white shadow-2xl">
					<div class="mb-6 flex items-center justify-between border-b border-cyan-400/30 pb-3">
						<span class="text-xs font-bold tracking-[0.25em] text-cyan-300 uppercase">PROFILE // S.E.E.S</span>
						<span class="text-xs font-semibold text-cyan-200">MUMBAI, IN</span>
					</div>
					<p class="font-serif text-3xl text-white">Viraj</p>
					<p class="mt-1 text-sm font-medium text-cyan-300">Full-Stack &amp; AI Engineer · Co-founder @ DuoDomain</p>
					<div class="mt-6 grid grid-cols-2 gap-4 border-t border-cyan-400/20 pt-5 text-sm">
						<div>
							<p class="text-xs tracking-wider text-cyan-300/80 uppercase">Focus</p>
							<p class="mt-1 font-semibold">Next.js, Python, RAG</p>
						</div>
						<div>
							<p class="text-xs tracking-wider text-cyan-300/80 uppercase">Status</p>
							<p class="mt-1 font-semibold">Open for Projects</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- SECTION 2: PROJECTS (Dark Persona Navy Contrast Block) -->
	<section id="projects" class="w-full bg-[#001845] px-6 py-24 text-white md:px-16 lg:px-24">
		<div class="mx-auto max-w-6xl">
			<p class="mb-2 text-xs font-bold tracking-[0.3em] text-cyan-300 uppercase">Selected Work</p>
			<h2 class="mb-12 font-serif text-4xl font-normal tracking-tight text-white md:text-5xl">
				Projects &amp; Builds
			</h2>

			<div class="grid grid-cols-1 gap-6 md:grid-cols-2">
				<div class="border-l-4 border-cyan-300 bg-[#002366]/60 p-6 transition hover:bg-[#002b7a]/80">
					<div class="flex items-center justify-between gap-2">
						<h3 class="text-xl font-bold text-white">DuoDomain Agency Platform</h3>
						<span class="text-xs font-semibold text-cyan-300">Next.js · Supabase</span>
					</div>
					<p class="mt-3 text-sm leading-relaxed text-slate-300">
						Official freelance studio website with an instant project estimator, custom chatbot, and Supabase lead tracking secured with Row Level Security.
					</p>
				</div>

				<div class="border-l-4 border-cyan-300 bg-[#002366]/60 p-6 transition hover:bg-[#002b7a]/80">
					<div class="flex items-center justify-between gap-2">
						<h3 class="text-xl font-bold text-white">Civic Analytics &amp; Route Planner</h3>
						<span class="text-xs font-semibold text-cyan-300">React · OSRM · Recharts</span>
					</div>
					<p class="mt-3 text-sm leading-relaxed text-slate-300">
						Full-stack Mumbai &amp; Thane routing app featuring Nominatim autocomplete, Crisis Mode, live webcam feeds, and automated Resend email alerts.
					</p>
				</div>

				<div class="border-l-4 border-cyan-300 bg-[#002366]/60 p-6 transition hover:bg-[#002b7a]/80">
					<div class="flex items-center justify-between gap-2">
						<h3 class="text-xl font-bold text-white">DualFrame Studio</h3>
						<span class="text-xs font-semibold text-cyan-300">Web · Cloudinary</span>
					</div>
					<p class="mt-3 text-sm leading-relaxed text-slate-300">
						Photography and videography portfolio with categorized media folders, photo/video toggles, and optimized Cloudinary reel streaming.
					</p>
				</div>

				<div class="border-l-4 border-cyan-300 bg-[#002366]/60 p-6 transition hover:bg-[#002b7a]/80">
					<div class="flex items-center justify-between gap-2">
						<h3 class="text-xl font-bold text-white">RSW Nutrition Storefront</h3>
						<span class="text-xs font-semibold text-cyan-300">E-Commerce · Interactive UI</span>
					</div>
					<p class="mt-3 text-sm leading-relaxed text-slate-300">
						Supplement storefront built with anime-inspired power-up animations, manga reader mode, and quick checkout workflows.
					</p>
				</div>
			</div>
		</div>
	</section>

	<!-- SECTION 3: SKILLS & EXPERIENCE (Icy-Blue Editorial Block) -->
	<section id="skills" class="w-full bg-[#c3d8eb] px-6 py-24 md:px-16 lg:px-24">
		<div class="mx-auto max-w-6xl">
			<h2 class="mb-10 font-serif text-4xl font-normal tracking-tight text-[#0d253f] md:text-5xl">
				Skills &amp; Stack
			</h2>
			<div class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4">
				<div class="border-t-2 border-[#0d253f] pt-4">
					<h3 class="text-xs font-bold tracking-widest text-[#003594] uppercase">Frontend</h3>
					<p class="mt-2 text-sm leading-relaxed text-[#1d3b5c]">
						Next.js, React, Svelte, JavaScript, TypeScript, Tailwind CSS, HTML5, CSS3
					</p>
				</div>
				<div class="border-t-2 border-[#0d253f] pt-4">
					<h3 class="text-xs font-bold tracking-widest text-[#003594] uppercase">Backend &amp; APIs</h3>
					<p class="mt-2 text-sm leading-relaxed text-[#1d3b5c]">
						Node.js, Python, FastAPI, REST APIs, PHP
					</p>
				</div>
				<div class="border-t-2 border-[#0d253f] pt-4">
					<h3 class="text-xs font-bold tracking-widest text-[#003594] uppercase">Data &amp; Cloud</h3>
					<p class="mt-2 text-sm leading-relaxed text-[#1d3b5c]">
						Supabase (PostgreSQL + RLS), Cloudinary, Vercel, Git/GitHub, Ubuntu Linux
					</p>
				</div>
				<div class="border-t-2 border-[#0d253f] pt-4">
					<h3 class="text-xs font-bold tracking-widest text-[#003594] uppercase">Core &amp; AI</h3>
					<p class="mt-2 text-sm leading-relaxed text-[#1d3b5c]">
						DSA (Java), LLM Integration, RAG Pipelines
					</p>
				</div>
			</div>

			<!-- Experience -->
			<div id="experience" class="mt-20 border-t border-[#0d253f]/20 pt-16">
				<h2 class="mb-10 font-serif text-4xl font-normal tracking-tight text-[#0d253f] md:text-5xl">
					Experience
				</h2>
				<div class="grid grid-cols-1 gap-8 md:grid-cols-2">
					<div>
						<h3 class="text-xl font-bold text-[#0d253f]">Co-founder &amp; Developer — DuoDomain</h3>
						<p class="text-xs font-bold tracking-wider text-[#003594] uppercase">Freelance Studio · Mumbai</p>
						<p class="mt-2 text-sm leading-relaxed text-[#1d3b5c]">
							Building custom websites, lead-capture pipelines, and API integrations for gyms, studios, and growing Indian businesses.
						</p>
					</div>
					<div>
						<h3 class="text-xl font-bold text-[#0d253f]">B.E. in Computer Engineering</h3>
						<p class="text-xs font-bold tracking-wider text-[#003594] uppercase">Third Year (Sem 6) · Mumbai</p>
						<p class="mt-2 text-sm leading-relaxed text-[#1d3b5c]">
							Focused on Full-Stack AI Engineering, Data Structures &amp; Algorithms, and backend architecture.
						</p>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- SECTION 4: CONTACT / FOOTER -->
	<footer id="contact" class="w-full bg-[#001233] px-6 py-20 text-white md:px-16 lg:px-24">
		<div class="mx-auto flex max-w-6xl flex-col items-start justify-between gap-8 md:flex-row md:items-end">
			<div>
				<p class="text-xs font-bold tracking-[0.3em] text-cyan-300 uppercase">Social Link</p>
				<h2 class="mt-2 font-serif text-4xl text-white">Let's build something.</h2>
				<p class="mt-2 text-sm text-slate-300">
					Open to freelance projects, custom APIs, and AI engineering collaborations.
				</p>
			</div>
			<div class="flex flex-wrap gap-3">
				<a
					href="mailto:mishviraj2411@gmail.com"
					class="bg-cyan-300 px-6 py-3 text-sm font-black tracking-wide text-[#001845] transition hover:bg-white"
				>
					MISHVIRAJ2411@GMAIL.COM
				</a>
				<a
					href="https://github.com/dev1xen"
					target="_blank"
					rel="noreferrer"
					class="border border-cyan-300 px-6 py-3 text-sm font-bold tracking-wide text-cyan-200 transition hover:bg-cyan-300 hover:text-[#001845]"
				>
					GITHUB ↗
				</a>
			</div>
		</div>
	</footer>
</div>
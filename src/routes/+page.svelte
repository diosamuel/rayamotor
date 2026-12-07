<script lang="ts">
	const description =
		'Bengkel Mobil Raya Motor melayani servis mobil di Citayam, Depok, dan Cipayung. Teknisi berpengalaman, peralatan modern, dan harga transparan. Jl. Raya Cipayung No.19, Bojong Pondok Terong, Kota Depok.';

	const jsonLd = JSON.stringify({
		'@context': 'https://schema.org',
		'@type': ['AutoRepair', 'LocalBusiness'],
		name: 'Bengkel Mobil Raya Motor',
		description,
		image: '/jumbotron.jpg',
		address: {
			'@type': 'PostalAddress',
			streetAddress:
				'Jl. Raya Cipayung No.19, RT.06/RW.10, Bojong Pondok Terong, Kec. Cipayung',
			addressLocality: 'Depok',
			addressRegion: 'Jawa Barat',
			postalCode: '16437',
			addressCountry: 'ID'
		},
		areaServed: [
			{ '@type': 'Place', name: 'Citayam' },
			{ '@type': 'Place', name: 'Bojong Pondok Terong' },
			{ '@type': 'Place', name: 'Cipayung' },
			{ '@type': 'Place', name: 'Depok' }
		],
		knowsAbout: [
			'servis mobil',
			'bengkel mobil',
			'tune up',
			'ganti oli',
			'servis rem',
			'servis AC mobil',
			'perbaikan mesin mobil'
		],
		priceRange: '$$'
	});

	const mapsUrl = 'https://share.google/7Knw9jgmn3GQCjOsx';
	const mapsEmbedUrl =
		'https://www.google.com/maps?q=Bengkel%20Mobil%20Raya%20Motor%2C%20Jl.%20Raya%20Cipayung%20No.19%2C%20Bojong%20Pondok%20Terong%2C%20Depok&output=embed';
</script>

<svelte:head>
	<title>Bengkel Mobil Raya Motor | Servis Mobil Citayam & Depok</title>
	<meta name="description" content={description} />
	<meta
		name="keywords"
		content="bengkel mobil, bengkel mobil citayam, bengkel, servis mobil citayam, bengkel depok, bengkel mobil depok, servis citayam, bengkel mobil hek, bengkel mobil raya motor, servis mobil depok, bengkel citayam, servis mobil cipayung, bengkel cipayung, ganti oli citayam, tune up depok"
	/>
	<meta name="robots" content="index, follow, max-image-preview:large" />
	<meta name="geo.region" content="ID-JB" />
	<meta name="geo.placename" content="Depok, Jawa Barat" />

	<meta property="og:type" content="website" />
	<meta property="og:locale" content="id_ID" />
	<meta property="og:site_name" content="Bengkel Mobil Raya Motor" />
	<meta property="og:title" content="Bengkel Mobil Raya Motor | Servis Mobil Citayam & Depok" />
	<meta property="og:description" content={description} />
	<meta property="og:image" content="/jumbotron.jpg" />
	<meta property="og:image:alt" content="Montir Bengkel Mobil Raya Motor memeriksa mesin mobil" />

	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Bengkel Mobil Raya Motor | Servis Mobil Citayam & Depok" />
	<meta name="twitter:description" content={description} />
	<meta name="twitter:image" content="/jumbotron.jpg" />

	{@html `<script type="application/ld+json">${jsonLd}</script>`}
</svelte:head>

<section class="relative flex min-h-dvh w-full flex-col overflow-hidden bg-[#0b1512] text-white">
	<img
		src="/jumbotron.jpg"
		alt="Montir Raya Motor sedang memeriksa mesin mobil"
		class="absolute inset-0 h-full w-full object-cover object-center"
	/>
	<div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/45 to-black/25"></div>
	<div class="absolute inset-0 bg-gradient-to-r from-black/65 via-black/10 to-transparent"></div>

	<header
		class="relative z-10 mx-auto flex w-full max-w-7xl items-center justify-between gap-6 px-6 py-6 lg:px-10 lg:py-8"
	>
		<a href="/" class="flex items-center gap-2.5 text-lg font-extrabold tracking-tight">
			<span
				class="grid size-9 place-items-center rounded-xl bg-lime-accent text-[#0b1512] shadow-lg shadow-lime-accent/20"
			>
				<svg viewBox="0 0 24 24" fill="none" class="size-5" aria-hidden="true">
					<path
						d="M14.7 6.3a4 4 0 0 0-5.4 5.4l-6 6a1.4 1.4 0 0 0 2 2l6-6a4 4 0 0 0 5.4-5.4l-2.3 2.3-2-2 2.3-2.3Z"
						fill="currentColor"
					/>
				</svg>
			</span>
			<span class="uppercase tracking-[0.18em]">Raya Motor</span>
		</a>

		<nav class="hidden items-center gap-8 text-sm font-medium text-white/75 md:flex">
			<a href="#layanan" class="transition-colors hover:text-white">Layanan</a>
			<a href="#tentang" class="transition-colors hover:text-white">Tentang</a>
			<a href="#harga" class="transition-colors hover:text-white">Harga</a>
			<a href="#kontak" class="transition-colors hover:text-white">Kontak</a>
		</nav>

		<a
			href="#kontak"
			class="rounded-full border border-white/25 bg-white/5 px-5 py-2.5 text-sm font-semibold text-white backdrop-blur-sm transition-colors hover:bg-white/15"
		>
			Hubungi Kami
		</a>
	</header>

	<div class="relative z-10 mt-auto w-full">
		<div class="mx-auto w-full max-w-7xl px-6 pb-12 lg:px-10 lg:pb-20">
			<div class="max-w-2xl">
				<h1
					class="text-5xl font-extrabold leading-[0.98] tracking-tight text-balance sm:text-6xl lg:text-7xl"
				>
					Bengkel Mobil <span class="text-lime-accent">Raya Motor</span>
				</h1>

				<p class="mt-6 max-w-xl text-base leading-relaxed text-white/70 sm:text-lg">
					Bengkel mobil Raya Motor di Citayam, Depok. Servis, perawatan, dan perbaikan mobil
					dengan teknisi berpengalaman serta peralatan modern—presisi, transparan, dan tepat
					waktu.
				</p>

				<div class="mt-9 flex flex-wrap items-center gap-3">
					<a
						href="#kontak"
						class="group inline-flex items-center gap-2.5 rounded-full bg-lime-accent px-6 py-3.5 text-sm font-bold text-[#0b1512] transition-transform hover:-translate-y-0.5"
					>
						Booking Servis
						<svg
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2.5"
							stroke-linecap="round"
							stroke-linejoin="round"
							class="size-4 transition-transform group-hover:translate-x-0.5"
							aria-hidden="true"
						>
							<path d="M7 17 17 7M9 7h8v8" />
						</svg>
					</a>
					<a
						href="#layanan"
						class="inline-flex items-center gap-2 rounded-full border border-white/25 px-6 py-3.5 text-sm font-semibold text-white backdrop-blur-sm transition-colors hover:bg-white/10"
					>
						Lihat Layanan
					</a>
				</div>
			</div>

			<div
				class="mt-12 grid gap-8 border-t border-white/15 pt-6 sm:grid-cols-[minmax(0,1fr)_18rem] sm:items-end lg:mt-16"
			>
				<address class="flex max-w-lg gap-3 not-italic">
					<svg
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="1.8"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="mt-0.5 size-5 shrink-0 text-lime-accent"
						aria-hidden="true"
					>
						<path d="M20 10c0 5-8 12-8 12s-8-7-8-12a8 8 0 1 1 16 0Z" />
						<circle cx="12" cy="10" r="2.5" />
					</svg>
					<div class="text-sm">
						<span class="block text-xs font-semibold uppercase tracking-[0.14em] text-white/50">
							Lokasi Bengkel
						</span>
						<p class="mt-1 leading-relaxed text-white/80">
							Jl. Raya Cipayung No.19, RT.06/RW.10, Bojong Pondok Terong, Kec. Cipayung,
							Kota Depok, Jawa Barat 16437
						</p>
						<a
							href={mapsUrl}
							target="_blank"
							rel="noopener noreferrer"
							class="mt-1.5 inline-flex items-center gap-1.5 font-semibold text-lime-accent hover:underline"
						>
							Buka di Google Maps
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2.5"
								stroke-linecap="round"
								stroke-linejoin="round"
								class="size-3.5"
								aria-hidden="true"
							>
								<path d="M7 17 17 7M9 7h8v8" />
							</svg>
						</a>
					</div>
				</address>

				<iframe
					src={mapsEmbedUrl}
					title="Lokasi Bengkel Mobil Raya Motor di Google Maps"
					loading="lazy"
					referrerpolicy="no-referrer-when-downgrade"
					allowfullscreen
					class="h-44 w-full rounded-2xl border border-white/15 shadow-lg shadow-black/20"
				></iframe>
			</div>
		</div>
	</div>
</section>

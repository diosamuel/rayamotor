<script lang="ts">
	const description =
		'Bengkel Mobil Raya Motor melayani servis mobil di Citayam, Depok, dan Cipayung. Teknisi berpengalaman, peralatan modern, dan harga transparan. Jl. Raya Cipayung No.19, Bojong Pondok Terong, Kota Depok.';

	const jsonLd = JSON.stringify({
		'@context': 'https://schema.org',
		'@type': ['AutoRepair', 'LocalBusiness'],
		name: 'Bengkel Mobil Raya Motor',
		description,
		image: '/jumbotron.jpg',
		telephone: '+6281281590661',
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
			'ganti kampas kopling',
			'kelistrikan mobil',
			'servis AC mobil',
			'perbaikan mesin mobil'
		],
		priceRange: '$$'
	});

	const mapsUrl = 'https://share.google/7Knw9jgmn3GQCjOsx';
	const mapsEmbedUrl =
		'https://www.google.com/maps?q=Bengkel%20Mobil%20Raya%20Motor%2C%20Jl.%20Raya%20Cipayung%20No.19%2C%20Bojong%20Pondok%20Terong%2C%20Depok&output=embed';

	const phoneDisplay = '0812-8159-0661';
	const phoneHref = 'tel:+6281281590661';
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

<main class="flex min-h-dvh w-full flex-col bg-black">
<section class="relative flex flex-1 flex-col overflow-hidden bg-black text-white">
	<img
		src="/jumbotron.jpg"
		alt="Montir Raya Motor sedang memeriksa mesin mobil"
		class="absolute inset-0 h-full w-full object-cover object-center"
	/>
	<div class="absolute inset-0 bg-black/40"></div>

	<header class="absolute inset-x-0 top-0 z-20 border-b border-white/10 bg-black">
		<div
			class="mx-auto flex h-16 w-full max-w-7xl items-center justify-between gap-6 px-6 lg:h-20 lg:px-10"
		>
			<a href="/" class="text-base font-extrabold tracking-tight lg:text-lg">RayaMotor</a>

			<div class="flex items-center gap-6 lg:gap-10">
				<nav class="hidden items-center gap-6 text-sm font-medium text-white/75 lg:flex">
					<a href="#layanan" class="transition-colors hover:text-white">Layanan</a>
					<a href="#tentang" class="transition-colors hover:text-white">Tentang</a>
					<a href="#harga" class="transition-colors hover:text-white">Harga</a>
					<a href="#kontak" class="transition-colors hover:text-white">Kontak</a>
				</nav>

				<a
					href={phoneHref}
					class="inline-flex h-10 items-center rounded-full border border-white/30 bg-white/5 px-5 text-sm font-semibold text-white backdrop-blur-sm transition-colors hover:bg-white/15"
				>
					Hubungi Kami
				</a>
			</div>
		</div>
	</header>

	<div class="relative z-10 mt-[10px] w-full">
		<div class="mx-auto w-full max-w-7xl px-6 pb-8 pt-20 lg:px-10 lg:pb-10 lg:pt-24">
			<div class="grid grid-cols-12 items-end gap-6 lg:gap-8">
				<div class="relative isolate col-span-12 lg:col-span-7">
					<p class="text-xs uppercase tracking-[0.96px] text-white/70">
						Citayam · Depok · Jawa Barat
					</p>

					<h1
						class="mt-2 max-w-[815px] text-4xl font-semibold leading-[1.05] tracking-tight text-balance text-white sm:text-5xl lg:text-6xl"
					>
						Bengkel Mobil Raya Motor
					</h1>

					<p class="mt-5 max-w-[560px] text-base leading-relaxed text-white/70 sm:text-lg">
						Bengkel mobil Raya Motor di Citayam, Depok. Servis, perawatan, dan perbaikan mobil
						dengan teknisi berpengalaman serta peralatan modern, presisi dan tepat waktu.
					</p>

					<a
						href={phoneHref}
						class="group mt-7 inline-flex h-10 items-center gap-2 rounded-full border border-white/40 bg-white/5 px-6 text-sm font-semibold text-white backdrop-blur-sm transition-colors hover:bg-white/15"
					>
						Booking Servis
						<i
							class="fa-solid fa-arrow-right text-xs transition-transform group-hover:translate-x-0.5"
							aria-hidden="true"
						></i>
					</a>
				</div>

				<div class="col-span-12 lg:col-span-5">
					<div class="rounded-3xl border border-white/10 bg-black/30 p-4 backdrop-blur-md sm:p-5">
						<address class="flex gap-3 not-italic">
							<i
								class="fa-solid fa-location-dot mt-0.5 shrink-0 text-lg text-white"
								aria-hidden="true"
							></i>
							<div class="text-sm">
								<span
									class="block text-xs font-semibold uppercase tracking-[0.14em] text-white/50"
								>
									Lokasi Bengkel
								</span>
								<p class="mt-1 leading-relaxed text-white/80">
									Jl. Raya Cipayung No.19, RT.06/RW.10, Bojong Pondok Terong, Kec. Cipayung,
									Kota Depok, Jawa Barat 16437
								</p>
								<a
									href={phoneHref}
									class="mt-1.5 flex items-center gap-1.5 font-semibold text-white hover:underline"
								>
									<i class="fa-solid fa-phone text-xs" aria-hidden="true"></i>
									{phoneDisplay}
								</a>
								<a
									href={mapsUrl}
									target="_blank"
									rel="noopener noreferrer"
									class="mt-1 inline-flex items-center gap-1.5 font-semibold text-white hover:underline"
								>
									Buka di Google Maps
									<i
										class="fa-solid fa-arrow-up-right-from-square text-xs"
										aria-hidden="true"
									></i>
								</a>
							</div>
						</address>

						<iframe
							src={mapsEmbedUrl}
							title="Lokasi Bengkel Mobil Raya Motor di Google Maps"
							loading="lazy"
							referrerpolicy="no-referrer-when-downgrade"
							allowfullscreen
							class="mt-4 h-32 w-full rounded-2xl border border-white/10 lg:h-36"
						></iframe>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<section class="bg-white text-black">
	<div class="mx-auto w-full max-w-7xl px-6 lg:px-10">
		<div class="grid grid-cols-1 divide-y divide-black/10 py-0 sm:grid-cols-3 sm:divide-x sm:divide-y-0">
			<div class="animate-float py-4 motion-reduce:animate-none sm:px-8">
				<p class="text-3xl font-bold tracking-tight lg:text-4xl">10+</p>
				<p class="mt-1 text-xs font-semibold uppercase tracking-[0.18em] text-black/55">
					Tahun Layanan
				</p>
			</div>
			<div
				class="animate-float py-4 [animation-delay:-1.6s] motion-reduce:animate-none sm:px-8"
			>
				<p class="text-3xl font-bold tracking-tight lg:text-4xl">300+</p>
				<p class="mt-1 text-xs font-semibold uppercase tracking-[0.18em] text-black/55">Servis</p>
			</div>
			<div
				class="animate-float py-4 [animation-delay:-3.2s] motion-reduce:animate-none sm:px-8"
			>
				<div class="relative h-7 overflow-hidden text-lg font-semibold whitespace-nowrap lg:h-8 lg:text-xl">
					<span class="absolute inset-0 animate-roll-text motion-reduce:animate-none">
						Ganti Oli
					</span>
					<span
						class="absolute inset-0 animate-roll-text [animation-delay:3s] motion-reduce:hidden"
					>
						Tune-Up
					</span>
					<span
						class="absolute inset-0 animate-roll-text [animation-delay:6s] motion-reduce:hidden"
					>
						Servis Rem
					</span>
					<span
						class="absolute inset-0 animate-roll-text [animation-delay:9s] motion-reduce:hidden"
					>
						Ganti Kampas Kopling
					</span>
					<span
						class="absolute inset-0 animate-roll-text [animation-delay:12s] motion-reduce:hidden"
					>
						Kelistrikan
					</span>
				</div>
				<p class="mt-1 text-xs font-semibold uppercase tracking-[0.18em] text-black/55">
					Perbaikan Umum
				</p>
			</div>
		</div>
	</div>
</section>
</main>

<script lang="ts">
	import { onMount } from 'svelte';

	let mounted = $state(false);

	onMount(() => {
		mounted = true;
	});

	const stats = [
		{ label: 'MARKET_SIZE', value: '$4.7T', sub: 'GLOBAL FASHION' },
		{ label: 'TARGET_CAP', value: '$120M', sub: 'SERIES A' },
		{ label: 'UNIT_MARGIN', value: '74%', sub: 'GROSS PROFIT' },
		{ label: 'GROWTH_RATE', value: '340%', sub: 'YOY REVENUE' }
	];

	const dnaSpecs = [
		{ key: 'SILHOUETTE', val: 'Heavyweight Boxy Crop' },
		{ key: 'HARDWARE', val: 'Chrome-Plated Rectilinear' },
		{ key: 'FABRIC_WEIGHT', val: '380 GSM Premium Cotton' },
		{ key: 'EDGE_RADIUS', val: '0.000° — ABSOLUTE ZERO' },
		{ key: 'COLORWAY', val: 'Monochrome Industrial' },
		{ key: 'ORIGIN', val: 'Engineered, Not Designed' }
	];
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@100;200;300;400&display=swap" rel="stylesheet" />
</svelte:head>

<div class="page-root">
	<!-- ═══════════════════════════════════════════════ -->
	<!-- HERO SECTION                                    -->
	<!-- ═══════════════════════════════════════════════ -->
	<section class="hero">
		<div class="grid-overlay" aria-hidden="true"></div>
		<div class="scanline" aria-hidden="true"></div>

		<!-- Corner markers -->
		<div class="corner-mark top-left" aria-hidden="true">
			<span class="h-line"></span>
			<span class="v-line"></span>
		</div>
		<div class="corner-mark top-right" aria-hidden="true">
			<span class="h-line"></span>
			<span class="v-line"></span>
		</div>
		<div class="corner-mark bottom-left" aria-hidden="true">
			<span class="h-line"></span>
			<span class="v-line"></span>
		</div>
		<div class="corner-mark bottom-right" aria-hidden="true">
			<span class="h-line"></span>
			<span class="v-line"></span>
		</div>

		<!-- Vertical side labels -->
		<div class="side-label left-label" class:visible={mounted}>
			<span>EST. 2026</span>
		</div>
		<div class="side-label right-label" class:visible={mounted}>
			<span>RECTILINEAR FASHION SYSTEMS</span>
		</div>

		<!-- Main hero content -->
		<div class="hero-content" class:visible={mounted}>
			<!-- Massive vertical brand -->
			<div class="brand-vertical">
				<span class="brand-letter" style="--i:0">N</span>
				<span class="brand-letter" style="--i:1">Ø</span>
				<span class="brand-letter" style="--i:2">C</span>
				<span class="brand-letter" style="--i:3">U</span>
				<span class="brand-letter" style="--i:4">R</span>
				<span class="brand-letter" style="--i:5">V</span>
				<span class="brand-letter" style="--i:6">E</span>
			</div>

			<!-- Right content block -->
			<div class="hero-right">
				<div class="hero-tagline">
					<div class="tag-line-1">THE</div>
					<div class="tag-line-2 chrome-text">RECTILINEAR</div>
					<div class="tag-line-3">ERA.</div>
				</div>

				<div class="hero-sub">
					<div class="sub-line"></div>
					<p class="mono-text">
						ZERO CURVES. ZERO COMPROMISE.<br />
						FASHION ENGINEERED AT 90°.
					</p>
				</div>

				<div class="hero-coords mono-text">
					<span>LAT 13.7563° N</span>
					<span class="coord-sep">|</span>
					<span>LONG 100.5018° E</span>
					<span class="coord-sep">|</span>
					<span>SECTOR 09</span>
				</div>
			</div>
		</div>

		<!-- Scroll indicator -->
		<div class="scroll-indicator" class:visible={mounted}>
			<div class="scroll-line"></div>
			<span class="mono-text">SCROLL_DOWN</span>
		</div>
	</section>

	<!-- ═══════════════════════════════════════════════ -->
	<!-- STATS SECTION                                   -->
	<!-- ═══════════════════════════════════════════════ -->
	<section class="stats-section">
		<div class="stats-header">
			<span class="mono-text section-tag">[ METRICS : FINANCIAL_OVERVIEW ]</span>
			<div class="header-line"></div>
		</div>
		<div class="stats-grid">
			{#each stats as stat, i}
				<div class="stat-card sharp-glass">
					<span class="stat-label mono-text">{stat.label}</span>
					<span class="stat-value chrome-text">{stat.value}</span>
					<span class="stat-sub mono-text">{stat.sub}</span>
				</div>
			{/each}
		</div>
	</section>

	<!-- ═══════════════════════════════════════════════ -->
	<!-- DNA CARD SECTION                                -->
	<!-- ═══════════════════════════════════════════════ -->
	<section class="dna-section">
		<div class="dna-layout">
			<div class="dna-left">
				<span class="mono-text section-tag">[ SYSTEM : BRAND_DNA ]</span>
				<h2 class="dna-title">
					<span class="chrome-text">PRODUCT</span>
					<span>GENOME</span>
				</h2>
				<p class="mono-text dna-description">
					Every NØCURVE garment is constructed from a singular geometric principle —
					the absolute rejection of curvature. Each piece is an architectural statement,
					precision-cut to industrial tolerances.
				</p>
			</div>

			<div class="dna-card sharp-glass">
				<div class="dna-card-header">
					<span class="mono-text">SPEC_SHEET::CORE</span>
					<span class="mono-text dna-version">v2.026</span>
				</div>
				<div class="dna-card-divider"></div>
				{#each dnaSpecs as spec}
					<div class="dna-row">
						<span class="dna-key mono-text">{spec.key}</span>
						<span class="dna-dots"></span>
						<span class="dna-val mono-text">{spec.val}</span>
					</div>
				{/each}
				<div class="dna-card-divider"></div>
				<div class="dna-card-footer mono-text">
					CLASSIFICATION: RESTRICTED — INVESTOR ACCESS ONLY
				</div>
			</div>
		</div>
	</section>

	<!-- ═══════════════════════════════════════════════ -->
	<!-- PROTOTYPE SHOWCASE                              -->
	<!-- ═══════════════════════════════════════════════ -->
	<section class="proto-section">
		<div class="proto-layout">
			<div class="proto-canvas">
				<!-- Crosshair overlay -->
				<div class="crosshair-h" aria-hidden="true"></div>
				<div class="crosshair-v" aria-hidden="true"></div>

				<!-- Corner brackets -->
				<div class="bracket tl" aria-hidden="true"></div>
				<div class="bracket tr" aria-hidden="true"></div>
				<div class="bracket bl" aria-hidden="true"></div>
				<div class="bracket br" aria-hidden="true"></div>

				<!-- Center content -->
				<div class="proto-center">
					<div class="proto-wireframe">
						<div class="wire-box outer"></div>
						<div class="wire-box mid"></div>
						<div class="wire-box inner"></div>
						<div class="wire-cross-h"></div>
						<div class="wire-cross-v"></div>
					</div>
				</div>

				<!-- Labels -->
				<span class="proto-label top-l mono-text">X: 0.000</span>
				<span class="proto-label right-l mono-text">Y: 0.000</span>
				<span class="proto-label bottom-l mono-text">Z: 0.000</span>
				<span class="proto-label left-l mono-text">R: 0.000°</span>
			</div>

			<div class="proto-info">
				<span class="mono-text section-tag">[ PROTOTYPE 01 : INTERACTIVE RENDER ]</span>
				<h2 class="proto-title">
					<span>STRUCTURAL</span>
					<span class="chrome-text">PREVIEW</span>
				</h2>
				<div class="proto-details">
					<div class="proto-detail-row">
						<span class="mono-text detail-label">STATUS</span>
						<span class="mono-text detail-value">
							<span class="status-dot"></span>
							RENDER_ACTIVE
						</span>
					</div>
					<div class="proto-detail-row">
						<span class="mono-text detail-label">POLY_COUNT</span>
						<span class="mono-text detail-value">24,576</span>
					</div>
					<div class="proto-detail-row">
						<span class="mono-text detail-label">MATERIAL</span>
						<span class="mono-text detail-value">PBR_CHROME_MATTE</span>
					</div>
					<div class="proto-detail-row">
						<span class="mono-text detail-label">LIGHT_RIG</span>
						<span class="mono-text detail-value">STUDIO_INDUSTRIAL_03</span>
					</div>
				</div>
				<p class="mono-text proto-note">
					Interactive 3D viewport — drag to rotate. Pinch to zoom.
					Final production model rendered at 8K resolution.
				</p>
			</div>
		</div>
	</section>

	<!-- ═══════════════════════════════════════════════ -->
	<!-- INVESTOR CTA                                    -->
	<!-- ═══════════════════════════════════════════════ -->
	<section class="cta-section">
		<div class="cta-grid-bg" aria-hidden="true"></div>
		<div class="cta-content">
			<span class="mono-text section-tag">[ ACTION : INVESTOR_ACCESS ]</span>
			<h2 class="cta-headline">
				<span>THE FUTURE IS</span>
				<span class="chrome-text">ANGULAR.</span>
			</h2>
			<p class="mono-text cta-sub">
				Join the rectilinear revolution. Access proprietary market research,<br />
				financial projections, and the complete NØCURVE blueprint.
			</p>

			<a href="#blueprint" class="cta-button">
				<span class="cta-button-text">ACCESS THE BLUEPRINT</span>
				<span class="cta-arrow">&#8594;</span>
			</a>

			<div class="cta-footer-info mono-text">
				<span>CLASSIFICATION: CONFIDENTIAL</span>
				<span>|</span>
				<span>NDA REQUIRED</span>
				<span>|</span>
				<span>REF: NCV-2026-INV</span>
			</div>
		</div>
	</section>

	<!-- ═══════════════════════════════════════════════ -->
	<!-- FOOTER                                          -->
	<!-- ═══════════════════════════════════════════════ -->
	<footer class="site-footer">
		<div class="footer-line"></div>
		<div class="footer-content">
			<span class="footer-brand chrome-text">NØCURVE</span>
			<span class="mono-text footer-copy">&copy; 2026 NØCURVE SYSTEMS INC. ALL RIGHTS RESERVED.</span>
			<span class="mono-text footer-legal">THIS DOCUMENT IS CONFIDENTIAL AND INTENDED FOR AUTHORIZED INVESTORS ONLY.</span>
		</div>
	</footer>
</div>

<style>
	/* ═══════════════════════════════════════════════ */
	/* CUSTOM EFFECTS                                  */
	/* ═══════════════════════════════════════════════ */

	:global(*) {
		border-radius: 0 !important;
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		padding: 0;
		background: #000;
		color: #fff;
		font-family: 'Space Grotesk', 'Arial Black', sans-serif;
		-webkit-font-smoothing: antialiased;
		overflow-x: hidden;
	}

	.mono-text {
		font-family: 'JetBrains Mono', 'Courier New', monospace;
		font-weight: 300;
		letter-spacing: 0.05em;
	}

	/* Chrome / metallic text */
	.chrome-text {
		background: linear-gradient(
			180deg,
			#e8e8e8 0%,
			#fff 15%,
			#8a8a8a 30%,
			#d4d4d4 45%,
			#fff 50%,
			#a0a0a0 55%,
			#c8c8c8 70%,
			#fff 85%,
			#b0b0b0 100%
		);
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	/* Sharp glassmorphism */
	.sharp-glass {
		background: rgba(255, 255, 255, 0.03);
		border: 1px solid rgba(255, 255, 255, 0.12);
		backdrop-filter: blur(20px);
		-webkit-backdrop-filter: blur(20px);
	}

	/* ═══════════════════════════════════════════════ */
	/* PAGE ROOT                                       */
	/* ═══════════════════════════════════════════════ */

	.page-root {
		width: 100%;
		min-height: 100vh;
		background: #000;
	}

	.section-tag {
		font-size: 0.65rem;
		color: rgba(255, 255, 255, 0.35);
		text-transform: uppercase;
	}

	/* ═══════════════════════════════════════════════ */
	/* HERO SECTION                                    */
	/* ═══════════════════════════════════════════════ */

	.hero {
		position: relative;
		width: 100%;
		height: 100vh;
		min-height: 700px;
		display: flex;
		align-items: center;
		justify-content: center;
		overflow: hidden;
		background: #000;
	}

	.grid-overlay {
		position: absolute;
		inset: 0;
		background-image:
			linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
			linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
		background-size: 60px 60px;
		pointer-events: none;
	}

	.scanline {
		position: absolute;
		inset: 0;
		background: repeating-linear-gradient(
			0deg,
			transparent,
			transparent 2px,
			rgba(255, 255, 255, 0.008) 2px,
			rgba(255, 255, 255, 0.008) 4px
		);
		pointer-events: none;
	}

	/* Corner markers */
	.corner-mark {
		position: absolute;
		width: 40px;
		height: 40px;
		z-index: 2;
	}
	.corner-mark .h-line,
	.corner-mark .v-line {
		position: absolute;
		background: rgba(255, 255, 255, 0.15);
	}
	.corner-mark .h-line { width: 100%; height: 1px; }
	.corner-mark .v-line { width: 1px; height: 100%; }
	.top-left { top: 30px; left: 30px; }
	.top-left .h-line { top: 0; left: 0; }
	.top-left .v-line { top: 0; left: 0; }
	.top-right { top: 30px; right: 30px; }
	.top-right .h-line { top: 0; right: 0; }
	.top-right .v-line { top: 0; right: 0; }
	.bottom-left { bottom: 30px; left: 30px; }
	.bottom-left .h-line { bottom: 0; left: 0; }
	.bottom-left .v-line { bottom: 0; left: 0; }
	.bottom-right { bottom: 30px; right: 30px; }
	.bottom-right .h-line { bottom: 0; right: 0; }
	.bottom-right .v-line { bottom: 0; right: 0; }

	/* Side labels */
	.side-label {
		position: absolute;
		z-index: 3;
		opacity: 0;
		transition: opacity 1.5s ease 1s;
	}
	.side-label.visible { opacity: 1; }
	.side-label span {
		font-family: 'JetBrains Mono', monospace;
		font-size: 0.55rem;
		letter-spacing: 0.3em;
		color: rgba(255, 255, 255, 0.2);
		text-transform: uppercase;
	}
	.left-label {
		left: 30px;
		top: 50%;
		transform: rotate(-90deg) translateX(-50%);
		transform-origin: left center;
	}
	.right-label {
		right: 30px;
		top: 50%;
		transform: rotate(90deg) translateX(50%);
		transform-origin: right center;
	}

	/* Hero content */
	.hero-content {
		position: relative;
		z-index: 5;
		display: flex;
		align-items: center;
		gap: 4rem;
		padding: 0 6rem;
		opacity: 0;
		transform: translateY(20px);
		transition: opacity 0.8s ease, transform 0.8s ease;
	}
	.hero-content.visible {
		opacity: 1;
		transform: translateY(0);
	}

	/* Vertical brand letters */
	.brand-vertical {
		display: flex;
		flex-direction: column;
		gap: 0;
		line-height: 0.85;
	}
	.brand-letter {
		font-family: 'Space Grotesk', sans-serif;
		font-size: clamp(5rem, 12vw, 10rem);
		font-weight: 700;
		color: #fff;
		display: block;
		opacity: 0;
		transform: translateX(-30px);
		animation: letterIn 0.6s ease forwards;
		animation-delay: calc(0.3s + var(--i) * 0.08s);
	}

	@keyframes letterIn {
		to {
			opacity: 1;
			transform: translateX(0);
		}
	}

	/* Hero right block */
	.hero-right {
		display: flex;
		flex-direction: column;
		gap: 2rem;
		max-width: 500px;
	}

	.hero-tagline {
		display: flex;
		flex-direction: column;
		gap: 0;
	}
	.tag-line-1 {
		font-size: 1.2rem;
		font-weight: 300;
		letter-spacing: 0.5em;
		color: rgba(255, 255, 255, 0.4);
	}
	.tag-line-2 {
		font-size: clamp(2rem, 5vw, 3.5rem);
		font-weight: 700;
		line-height: 1;
		letter-spacing: 0.02em;
	}
	.tag-line-3 {
		font-size: clamp(2rem, 5vw, 3.5rem);
		font-weight: 700;
		line-height: 1;
		color: #fff;
	}

	.hero-sub {
		display: flex;
		align-items: flex-start;
		gap: 1rem;
	}
	.sub-line {
		width: 40px;
		height: 1px;
		background: rgba(255, 255, 255, 0.3);
		margin-top: 0.6em;
		flex-shrink: 0;
	}
	.hero-sub p {
		font-size: 0.7rem;
		line-height: 1.8;
		color: rgba(255, 255, 255, 0.45);
		margin: 0;
	}

	.hero-coords {
		font-size: 0.55rem;
		color: rgba(255, 255, 255, 0.2);
		display: flex;
		gap: 0.5rem;
	}
	.coord-sep { opacity: 0.3; }

	/* Scroll indicator */
	.scroll-indicator {
		position: absolute;
		bottom: 40px;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.75rem;
		opacity: 0;
		transition: opacity 1s ease 2s;
		z-index: 5;
	}
	.scroll-indicator.visible { opacity: 1; }
	.scroll-line {
		width: 1px;
		height: 40px;
		background: linear-gradient(to bottom, transparent, rgba(255, 255, 255, 0.3));
		animation: scrollPulse 2s ease infinite;
	}
	.scroll-indicator span {
		font-size: 0.5rem;
		color: rgba(255, 255, 255, 0.2);
		letter-spacing: 0.3em;
	}

	@keyframes scrollPulse {
		0%, 100% { opacity: 0.3; }
		50% { opacity: 1; }
	}

	/* ═══════════════════════════════════════════════ */
	/* STATS SECTION                                   */
	/* ═══════════════════════════════════════════════ */

	.stats-section {
		padding: 6rem 4rem;
		background: #000;
	}

	.stats-header {
		display: flex;
		align-items: center;
		gap: 1.5rem;
		margin-bottom: 3rem;
	}
	.header-line {
		flex: 1;
		height: 1px;
		background: rgba(255, 255, 255, 0.08);
	}

	.stats-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 1px;
	}

	.stat-card {
		padding: 2.5rem 2rem;
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		transition: background 0s;
	}
	.stat-card:hover {
		background: rgba(255, 255, 255, 0.06);
	}
	.stat-label {
		font-size: 0.6rem;
		color: rgba(255, 255, 255, 0.3);
		letter-spacing: 0.15em;
	}
	.stat-value {
		font-family: 'Space Grotesk', sans-serif;
		font-size: clamp(2rem, 4vw, 3rem);
		font-weight: 700;
		line-height: 1;
	}
	.stat-sub {
		font-size: 0.55rem;
		color: rgba(255, 255, 255, 0.2);
	}

	/* ═══════════════════════════════════════════════ */
	/* DNA SECTION                                     */
	/* ═══════════════════════════════════════════════ */

	.dna-section {
		padding: 6rem 4rem;
		background: #000;
	}

	.dna-layout {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 4rem;
		align-items: start;
	}

	.dna-left {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
		position: sticky;
		top: 4rem;
	}

	.dna-title {
		font-size: clamp(2.5rem, 5vw, 4rem);
		font-weight: 700;
		line-height: 1;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		margin: 0;
	}

	.dna-description {
		font-size: 0.7rem;
		line-height: 2;
		color: rgba(255, 255, 255, 0.35);
		margin: 0;
		max-width: 400px;
	}

	.dna-card {
		padding: 2rem;
		display: flex;
		flex-direction: column;
		gap: 0;
	}

	.dna-card-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding-bottom: 1rem;
	}
	.dna-card-header span:first-child {
		font-size: 0.65rem;
		color: rgba(255, 255, 255, 0.5);
		letter-spacing: 0.1em;
	}
	.dna-version {
		font-size: 0.55rem;
		color: rgba(255, 255, 255, 0.2);
	}

	.dna-card-divider {
		width: 100%;
		height: 1px;
		background: rgba(255, 255, 255, 0.08);
	}

	.dna-row {
		display: flex;
		align-items: baseline;
		padding: 0.85rem 0;
		border-bottom: 1px solid rgba(255, 255, 255, 0.04);
	}
	.dna-row:last-of-type { border-bottom: none; }

	.dna-key {
		font-size: 0.6rem;
		color: rgba(255, 255, 255, 0.35);
		letter-spacing: 0.1em;
		white-space: nowrap;
		min-width: 120px;
	}
	.dna-dots {
		flex: 1;
		border-bottom: 1px dotted rgba(255, 255, 255, 0.1);
		margin: 0 0.75rem;
		min-width: 20px;
	}
	.dna-val {
		font-size: 0.65rem;
		color: rgba(255, 255, 255, 0.7);
		text-align: right;
		white-space: nowrap;
	}

	.dna-card-footer {
		padding-top: 1rem;
		font-size: 0.5rem;
		color: rgba(255, 255, 255, 0.15);
		letter-spacing: 0.15em;
	}

	/* ═══════════════════════════════════════════════ */
	/* PROTOTYPE SECTION                               */
	/* ═══════════════════════════════════════════════ */

	.proto-section {
		padding: 6rem 4rem;
		background: #000;
	}

	.proto-layout {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 4rem;
		align-items: center;
	}

	.proto-canvas {
		position: relative;
		width: 100%;
		aspect-ratio: 1 / 1;
		background: rgba(255, 255, 255, 0.02);
		border: 1px solid rgba(255, 255, 255, 0.08);
		overflow: hidden;
	}

	/* Crosshairs */
	.crosshair-h,
	.crosshair-v {
		position: absolute;
		background: rgba(255, 255, 255, 0.06);
	}
	.crosshair-h {
		width: 100%;
		height: 1px;
		top: 50%;
	}
	.crosshair-v {
		width: 1px;
		height: 100%;
		left: 50%;
	}

	/* Corner brackets */
	.bracket {
		position: absolute;
		width: 24px;
		height: 24px;
	}
	.bracket::before,
	.bracket::after {
		content: '';
		position: absolute;
		background: rgba(255, 255, 255, 0.25);
	}
	.bracket::before { width: 100%; height: 1px; }
	.bracket::after { width: 1px; height: 100%; }

	.bracket.tl { top: 12px; left: 12px; }
	.bracket.tl::before { top: 0; left: 0; }
	.bracket.tl::after { top: 0; left: 0; }

	.bracket.tr { top: 12px; right: 12px; }
	.bracket.tr::before { top: 0; right: 0; }
	.bracket.tr::after { top: 0; right: 0; }

	.bracket.bl { bottom: 12px; left: 12px; }
	.bracket.bl::before { bottom: 0; left: 0; }
	.bracket.bl::after { bottom: 0; left: 0; }

	.bracket.br { bottom: 12px; right: 12px; }
	.bracket.br::before { bottom: 0; right: 0; }
	.bracket.br::after { bottom: 0; right: 0; }

	/* Wireframe prototype */
	.proto-center {
		position: absolute;
		inset: 0;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.proto-wireframe {
		position: relative;
		width: 50%;
		height: 60%;
	}
	.wire-box {
		position: absolute;
		border: 1px solid rgba(255, 255, 255, 0.1);
	}
	.wire-box.outer {
		inset: 0;
		animation: wireRotate 20s linear infinite;
	}
	.wire-box.mid {
		inset: 15%;
		border-color: rgba(255, 255, 255, 0.15);
		animation: wireRotate 15s linear infinite reverse;
	}
	.wire-box.inner {
		inset: 30%;
		border-color: rgba(255, 255, 255, 0.2);
		animation: wireRotate 10s linear infinite;
	}
	.wire-cross-h,
	.wire-cross-v {
		position: absolute;
		background: rgba(255, 255, 255, 0.05);
	}
	.wire-cross-h {
		width: 100%;
		height: 1px;
		top: 50%;
	}
	.wire-cross-v {
		width: 1px;
		height: 100%;
		left: 50%;
	}

	@keyframes wireRotate {
		from { transform: rotate(0deg); }
		to { transform: rotate(360deg); }
	}

	/* Proto labels */
	.proto-label {
		position: absolute;
		font-size: 0.5rem;
		color: rgba(255, 255, 255, 0.2);
	}
	.proto-label.top-l { top: 8px; left: 50%; transform: translateX(-50%); }
	.proto-label.right-l { right: 8px; top: 50%; transform: translateY(-50%); }
	.proto-label.bottom-l { bottom: 8px; left: 50%; transform: translateX(-50%); }
	.proto-label.left-l { left: 8px; top: 50%; transform: translateY(-50%); }

	/* Proto info */
	.proto-info {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.proto-title {
		font-size: clamp(2.5rem, 5vw, 4rem);
		font-weight: 700;
		line-height: 1;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		margin: 0;
	}

	.proto-details {
		display: flex;
		flex-direction: column;
		gap: 0;
	}
	.proto-detail-row {
		display: flex;
		justify-content: space-between;
		padding: 0.65rem 0;
		border-bottom: 1px solid rgba(255, 255, 255, 0.05);
	}
	.detail-label {
		font-size: 0.6rem;
		color: rgba(255, 255, 255, 0.3);
		letter-spacing: 0.1em;
	}
	.detail-value {
		font-size: 0.6rem;
		color: rgba(255, 255, 255, 0.6);
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.status-dot {
		width: 6px;
		height: 6px;
		background: #4ade80;
		display: inline-block;
		animation: statusBlink 2s ease infinite;
	}

	@keyframes statusBlink {
		0%, 100% { opacity: 1; }
		50% { opacity: 0.3; }
	}

	.proto-note {
		font-size: 0.6rem;
		line-height: 1.8;
		color: rgba(255, 255, 255, 0.2);
		margin: 0;
	}

	/* ═══════════════════════════════════════════════ */
	/* CTA SECTION                                     */
	/* ═══════════════════════════════════════════════ */

	.cta-section {
		position: relative;
		padding: 10rem 4rem;
		background: #000;
		text-align: center;
		overflow: hidden;
	}

	.cta-grid-bg {
		position: absolute;
		inset: 0;
		background-image:
			linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
			linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
		background-size: 40px 40px;
		pointer-events: none;
	}

	.cta-content {
		position: relative;
		z-index: 2;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 2rem;
	}

	.cta-headline {
		font-size: clamp(2.5rem, 6vw, 5rem);
		font-weight: 700;
		line-height: 1;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		margin: 0;
	}

	.cta-sub {
		font-size: 0.7rem;
		line-height: 2;
		color: rgba(255, 255, 255, 0.35);
		margin: 0;
		max-width: 500px;
	}

	.cta-button {
		display: inline-flex;
		align-items: center;
		gap: 1rem;
		padding: 1.25rem 3rem;
		background: #fff;
		color: #000;
		text-decoration: none;
		font-family: 'Space Grotesk', sans-serif;
		font-size: 0.85rem;
		font-weight: 700;
		letter-spacing: 0.2em;
		border: 2px solid #fff;
		cursor: pointer;
		margin-top: 1rem;
	}
	.cta-button:hover {
		background: #000;
		color: #fff;
	}

	.cta-arrow {
		font-size: 1.2rem;
	}

	.cta-footer-info {
		display: flex;
		gap: 1rem;
		font-size: 0.5rem;
		color: rgba(255, 255, 255, 0.15);
		margin-top: 2rem;
	}

	/* ═══════════════════════════════════════════════ */
	/* FOOTER                                          */
	/* ═══════════════════════════════════════════════ */

	.site-footer {
		padding: 3rem 4rem;
		background: #000;
	}

	.footer-line {
		width: 100%;
		height: 1px;
		background: rgba(255, 255, 255, 0.06);
		margin-bottom: 2rem;
	}

	.footer-content {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.75rem;
	}

	.footer-brand {
		font-family: 'Space Grotesk', sans-serif;
		font-size: 1.5rem;
		font-weight: 700;
		letter-spacing: 0.3em;
	}

	.footer-copy {
		font-size: 0.5rem;
		color: rgba(255, 255, 255, 0.25);
		letter-spacing: 0.15em;
	}

	.footer-legal {
		font-size: 0.45rem;
		color: rgba(255, 255, 255, 0.12);
		letter-spacing: 0.1em;
	}

	/* ═══════════════════════════════════════════════ */
	/* RESPONSIVE                                      */
	/* ═══════════════════════════════════════════════ */

	@media (max-width: 1024px) {
		.hero-content {
			flex-direction: column;
			gap: 2rem;
			padding: 0 3rem;
		}
		.brand-vertical {
			flex-direction: row;
			flex-wrap: wrap;
		}
		.brand-letter {
			font-size: clamp(3rem, 10vw, 5rem);
		}
		.stats-grid {
			grid-template-columns: repeat(2, 1fr);
		}
		.dna-layout,
		.proto-layout {
			grid-template-columns: 1fr;
			gap: 3rem;
		}
		.dna-left {
			position: static;
		}
	}

	@media (max-width: 640px) {
		.hero-content {
			padding: 0 1.5rem;
		}
		.stats-section,
		.dna-section,
		.proto-section,
		.cta-section,
		.site-footer {
			padding-left: 1.5rem;
			padding-right: 1.5rem;
		}
		.stats-grid {
			grid-template-columns: 1fr;
		}
		.side-label {
			display: none;
		}
		.cta-footer-info {
			flex-direction: column;
			align-items: center;
		}
	}
</style>

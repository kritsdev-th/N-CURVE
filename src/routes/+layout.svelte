<script lang="ts">
	import '../app.css';
	let { children } = $props();
</script>

<svelte:head>
	<title>NØCURVE — The Rectilinear Era</title>
	<meta name="description" content="NØCURVE — Investor Pitch. The future of fashion is rectilinear." />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
</svelte:head>

{@render children()}

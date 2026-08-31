<script lang="ts">
	import { ModeWatcher } from 'mode-watcher';
	import './layout.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Brrr: FPGA as a Service</title>
	<link rel="icon" href="https://fav.farm/❄️" />
</svelte:head>

<ModeWatcher defaultMode="system" />
{@render children()}

<script lang="ts">
	import { page } from '$app/state';
	import Gupy from '#lib/gupy/Gupy.svelte';
	import '#lib/app/app.css';

	const missing = $derived(page.status === 404);
	const title = $derived(missing ? 'Halaman tidak ditemukan' : 'Ada yang bermasalah');
</script>

<svelte:head><title>{title} · GROUPLY</title></svelte:head>

<main>
	<Gupy size={180} pose="santai" />
	<h1>{title}</h1>
	<p>{missing ? 'Tautannya mungkin salah ketik atau halamannya sudah dipindahkan.' : 'Halaman ini gagal dimuat. Muat ulang, atau coba lagi sebentar.'}</p>
	<div class="actions">
		{#if !missing}<button class="btn btn-ghost" onclick={() => location.reload()}>Muat ulang</button>{/if}
		<a class="btn btn-primary" href="/">Kembali ke halaman utama</a>
	</div>
</main>

<style>
	main {
		min-height: 100dvh;
		padding: 24px 20px 64px;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 12px;
		text-align: center;
	}
	h1 {
		margin: 8px 0 0;
		font-size: clamp(28px, 5vw, 40px);
		font-weight: 800;
		letter-spacing: -0.035em;
		line-height: 1.1;
		text-wrap: balance;
	}
	p {
		margin: 0;
		max-width: 420px;
		font-size: 16px;
		line-height: 1.55;
		color: var(--text2);
		text-wrap: pretty;
	}
	.actions {
		margin-top: 12px;
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 10px;
	}
</style>

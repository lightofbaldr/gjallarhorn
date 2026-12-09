<script lang="ts">
	import '../app.css';
	import type { Snippet } from 'svelte';
	import { prefersReducedMotion } from 'svelte/motion';
	import { resolve } from '$app/paths';
	import { GlyphMatrix } from '$lib/magic/glyph-matrix';

	let { children }: { children: Snippet } = $props();

	// The matrix redraws on a timer. When the visitor asks for reduced motion,
	// draw it once and leave it still.
	const interval = $derived(prefersReducedMotion.current ? 3_600_000 : 110);
</script>

<svelte:head>
	<title>Gjallarhorn</title>
	<meta
		name="description"
		content="A terminal-style live view of what a home lab's firewall sees and blocks. Interface preview."
	/>
</svelte:head>

<div class="pointer-events-none fixed inset-0 z-0 opacity-55" aria-hidden="true">
	<GlyphMatrix {interval} cellSize={16} fadeBottom={0.8} boost={1} />
</div>

<div class="relative z-10 flex min-h-dvh flex-col">
	<header class="border-b border-border bg-background/70 backdrop-blur-sm">
		<div class="mx-auto flex h-14 w-full max-w-6xl items-center justify-between px-4 sm:px-6">
			<a href={resolve('/')} class="flex items-center gap-2.5 text-sm font-medium tracking-tight">
				<svg viewBox="0 0 16 16" class="size-4" aria-hidden="true">
					<path
						d="M2.5 12 8 3.5 13.5 12"
						fill="none"
						stroke="currentColor"
						stroke-width="1.6"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>
					<circle cx="8" cy="12.6" r="1.1" fill="currentColor" />
				</svg>
				Gjallarhorn
			</a>
			<span class="font-mono text-xs text-muted">interface preview</span>
		</div>
	</header>

	<main class="mx-auto w-full max-w-6xl flex-1 px-4 py-12 sm:px-6 sm:py-20">
		{@render children()}
	</main>

	<footer class="border-t border-border bg-background/70 backdrop-blur-sm">
		<div
			class="mx-auto flex w-full max-w-6xl flex-wrap items-center justify-between gap-x-6 gap-y-2 px-4 py-4 font-mono text-xs text-subtle sm:px-6"
		>
			<span>Apache-2.0</span>
			<a
				href="https://github.com/lightofbaldr/gjallarhorn"
				class="text-muted underline-offset-4 hover:text-foreground hover:underline"
			>
				source on GitHub
			</a>
		</div>
	</footer>
</div>

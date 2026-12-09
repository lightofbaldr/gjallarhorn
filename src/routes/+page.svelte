<script lang="ts">
	import { AnimatedSpan, Terminal, TypingAnimation } from '$lib/magic/terminal';
</script>

<section class="grid gap-10 lg:grid-cols-[minmax(0,5fr)_minmax(0,6fr)] lg:items-center lg:gap-16">
	<div>
		<p class="font-mono text-xs tracking-widest text-muted uppercase">Home lab security, in the open</p>
		<h1 class="mt-4 text-4xl font-semibold tracking-tighter sm:text-5xl">Gjallarhorn</h1>
		<p class="mt-5 max-w-md leading-relaxed text-muted">
			A live view of what a home lab's firewall sees and blocks. This is the interface on its own: no
			feed is connected yet, and the terminal shows sample text only.
		</p>
		<p class="mt-6 max-w-md font-mono text-xs leading-relaxed text-subtle">
			Named after the horn Heimdall sounds when attackers approach.
		</p>
	</div>

	<div role="group" aria-label="Sample terminal: placeholder text, not live data">
		<Terminal sequence={false} class="max-w-none bg-background/85 backdrop-blur-sm">
			<TypingAnimation text="$ gjallarhorn watch" class="font-mono text-foreground" />
			<AnimatedSpan delay={1500} class="font-mono text-ok">
				<span>ok  interface loaded</span>
			</AnimatedSpan>
			<AnimatedSpan delay={2000} class="font-mono text-ok">
				<span>ok  background running</span>
			</AnimatedSpan>
			<AnimatedSpan delay={2500} class="font-mono text-muted">
				<span>--  no feed connected (sample text)</span>
			</AnimatedSpan>
			<TypingAnimation
				delay={3200}
				text="waiting for the first events..."
				class="font-mono text-muted"
			/>
		</Terminal>
	</div>
</section>

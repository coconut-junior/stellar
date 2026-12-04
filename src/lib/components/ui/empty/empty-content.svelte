<script lang="ts">
	import { cn } from "$lib/utils.js";
	import type { Snippet } from "svelte";

	let { class: className, children }: { class?: string; children?: Snippet } = $props();
</script>

<div
	data-slot="empty-content"
	class={cn(
		"gap-2.5 text-sm flex w-full max-w-sm min-w-0 flex-col items-center text-balance",
		className
	)}
>
	{@render children?.()}
</div>

<script lang="ts">
	import { cn } from "$lib/utils.js";
	import type { Snippet } from "svelte";

	let { class: className, children }: { class?: string; children?: Snippet } = $props();
</script>

<div
	data-slot="empty-title"
	class={cn("text-sm font-medium tracking-tight", className)}
>
	{@render children?.()}
</div>

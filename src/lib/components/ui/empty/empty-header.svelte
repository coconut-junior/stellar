<script lang="ts">
	import { cn } from "$lib/utils.js";
	import type { Snippet } from "svelte";

	let { class: className, children }: { class?: string; children?: Snippet } = $props();
</script>

<div
	data-slot="empty-header"
	class={cn("gap-2 flex max-w-sm flex-col items-center", className)}
>
	{@render children?.()}
</div>

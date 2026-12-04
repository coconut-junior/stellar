<script lang="ts">
	import { cn } from "$lib/utils.js";
	import type { Snippet } from "svelte";

	let { class: className, children }: { class?: string; children?: Snippet } = $props();
</script>

<kbd
	data-slot="kbd-group"
	class={cn("gap-1 inline-flex items-center", className)}
>
	{@render children?.()}
</kbd>

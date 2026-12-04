<script lang="ts">
   import { invoke } from "@tauri-apps/api/core";
   import { onMount } from "svelte";
   import Check from "@lucide/svelte/icons/check";
   import ChevronDown from "@lucide/svelte/icons/chevron-down";
   import Keyboard from "@lucide/svelte/icons/keyboard";
   import Pencil from "@lucide/svelte/icons/pencil";
   import Plus from "@lucide/svelte/icons/plus";
   import Search from "@lucide/svelte/icons/search";
   import Trash2 from "@lucide/svelte/icons/trash-2";
   import X from "@lucide/svelte/icons/x";
   import Zap from "@lucide/svelte/icons/zap";
   import { Badge } from "$lib/components/ui/badge/index.js";
   import { Button, buttonVariants } from "$lib/components/ui/button";
   import * as ButtonGroup from "$lib/components/ui/button-group/index.js";
   import * as Card from "$lib/components/ui/card/index.js";
   import * as Collapsible from "$lib/components/ui/collapsible/index.js";
   import * as DropdownMenu from "$lib/components/ui/dropdown-menu/index.js";
   import * as Empty from "$lib/components/ui/empty/index.js";
   import { Input } from "$lib/components/ui/input/index.js";
   import * as InputGroup from "$lib/components/ui/input-group/index.js";
   import * as Item from "$lib/components/ui/item/index.js";
   import * as Kbd from "$lib/components/ui/kbd/index.js";
   import { Toaster } from "$lib/components/ui/sonner/index.js";
   import { Switch } from "$lib/components/ui/switch/index.js";
   import { toast } from "svelte-sonner";
   import { cn, isInDesignDoScriptNotUnderstoodError } from "$lib/utils";

   type Modifier = "Meta" | "Control" | "Alt" | "Shift";
   type Shortcut = {
      id: string;
      name: string;
      key: string;
      modifiers: Modifier[];
      scripts: string[];
      enabled: boolean;
   };
   type Script = {
      name: string;
      filename: string;
      url: string;
      hidden: boolean;
   };
   type Props = {
      darkMode: boolean;
   };

   let { darkMode }: Props = $props();

   const storageKey = "stellar-keyboard-shortcuts";
   const modifierOrder: Modifier[] = ["Meta", "Control", "Alt", "Shift"];
   const letterKeys = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("");
   const numberKeys = "0123456789".split("");
   const functionKeys = Array.from({ length: 12 }, (_, index) => `F${index + 1}`);
   const modifierLabel: Record<Modifier, string> = {
      Meta: "⌘",
      Control: "⌃",
      Alt: "⌥",
      Shift: "⇧"
   };
   const modifierPresets: {
      label: string;
      description: string;
      modifiers: Modifier[];
      recommended?: boolean;
   }[] = [
      {
         label: "Hyper",
         description: "Least likely to conflict with system or app shortcuts",
         modifiers: ["Meta", "Control", "Alt", "Shift"],
         recommended: true
      },
      {
         label: "Control + Option + Shift",
         description: "A less common three-modifier combination",
         modifiers: ["Control", "Alt", "Shift"]
      },
      {
         label: "Command + Control + Option",
         description: "A less common three-modifier combination",
         modifiers: ["Meta", "Control", "Alt"]
      }
   ];

   let shortcuts = $state<Shortcut[]>([]);
   let scripts = $state<Script[]>([]);
   let scriptsLoaded = $state(false);
   let scriptsError = $state("");
   let shortcutName = $state("");
   let shortcutKey = $state("");
   let shortcutModifiers = $state<Modifier[]>(modifierPresets[0].modifiers);
   let selectedScripts = $state<string[]>([]);
   let scriptSearch = $state("");
   let editingId = $state<string | null>(null);
   let runningIds = $state<string[]>([]);
   let editorOpen = $state(false);

   const visibleScripts = $derived(
      scripts
         .filter((script) => !script.hidden)
         .filter((script) => script.name.toLowerCase().includes(scriptSearch.trim().toLowerCase()))
   );

   onMount(() => {
      try {
         const stored = localStorage.getItem(storageKey);
         if (stored) {
            const parsed: unknown = JSON.parse(stored);
            if (Array.isArray(parsed) && parsed.every(isShortcut)) {
               shortcuts = parsed;
            } else {
               toast.error("Saved shortcuts have an invalid format", {
                  description: "Create a new shortcut to replace them."
               });
            }
         }
      } catch (error) {
         toast.error("Unable to load saved shortcuts", { description: String(error) });
      }

      void loadScripts();
   });

   function isShortcut(value: unknown): value is Shortcut {
      if (typeof value !== "object" || value === null) return false;
      const candidate = value as Partial<Shortcut>;
      return (
         typeof candidate.id === "string" &&
         typeof candidate.name === "string" &&
         typeof candidate.key === "string" &&
         Array.isArray(candidate.modifiers) &&
         candidate.modifiers.every((modifier) => modifierOrder.includes(modifier)) &&
         Array.isArray(candidate.scripts) &&
         candidate.scripts.every((filename) => typeof filename === "string") &&
         typeof candidate.enabled === "boolean"
      );
   }

   async function loadScripts() {
      try {
         const response = await invoke<{ dependencies: { scripts: Script[] } }>("get_id_info");
         scripts = response.dependencies.scripts;
         scriptsLoaded = true;
      } catch (error) {
         scriptsError = `Unable to load InDesign scripts: ${String(error)}`;
         scriptsLoaded = true;
      }
   }

   function persist(next: Shortcut[]) {
      try {
         localStorage.setItem(storageKey, JSON.stringify(next));
         shortcuts = next;
         return true;
      } catch (error) {
         toast.error("Unable to save shortcuts", { description: String(error) });
         return false;
      }
   }

   function chordKey(shortcut: Pick<Shortcut, "key" | "modifiers">) {
      return `${modifierOrder.filter((modifier) => shortcut.modifiers.includes(modifier)).join("+")}+${shortcut.key}`;
   }

   function resetEditor() {
      shortcutName = "";
      shortcutKey = "";
      shortcutModifiers = modifierPresets[0].modifiers;
      selectedScripts = [];
      scriptSearch = "";
      editingId = null;
      editorOpen = shortcuts.length === 0;
   }

   function startEditing(shortcut: Shortcut) {
      editorOpen = true;
      editingId = shortcut.id;
      shortcutName = shortcut.name;
      shortcutKey = shortcut.key;
      shortcutModifiers = [...shortcut.modifiers];
      selectedScripts = [...shortcut.scripts];
   }

   function toggleScript(filename: string) {
      selectedScripts = selectedScripts.includes(filename)
         ? selectedScripts.filter((selected) => selected !== filename)
         : [...selectedScripts, filename];
   }

   function saveShortcut() {
      const name = shortcutName.trim();
      const key = shortcutKey.trim().toUpperCase();
      if (!name) {
         toast.error("Give this shortcut a name.");
         return;
      }
      if (!/^(?:[A-Z0-9]|F(?:[1-9]|1[0-2]))$/.test(key)) {
         toast.error("Choose one letter, number, or function key from F1 to F12.");
         return;
      }
      if (shortcutModifiers.length === 0) {
         toast.error("Choose at least one modifier to reduce conflicts with other apps.");
         return;
      }
      if (selectedScripts.length === 0) {
         toast.error("Select at least one InDesign script.");
         return;
      }

      const draft: Shortcut = {
         id: editingId ?? crypto.randomUUID(),
         name,
         key,
         modifiers: modifierOrder.filter((modifier) => shortcutModifiers.includes(modifier)),
         scripts: selectedScripts,
         enabled: editingId ? shortcuts.find((shortcut) => shortcut.id === editingId)?.enabled ?? true : true
      };
      const duplicate = shortcuts.find(
         (shortcut) => shortcut.id !== draft.id && chordKey(shortcut) === chordKey(draft)
      );
      if (duplicate) {
         toast.error("That key combination is already assigned.", {
            description: duplicate.name
         });
         return;
      }

      const updating = editingId !== null;
      const next = editingId
         ? shortcuts.map((shortcut) => (shortcut.id === editingId ? draft : shortcut))
         : [...shortcuts, draft];
      if (persist(next)) {
         resetEditor();
         toast.success(updating ? "Shortcut updated" : "Shortcut added", {
            description: `${name} · ${draft.scripts.length} script${draft.scripts.length === 1 ? "" : "s"}`
         });
      }
   }

   function setEnabled(id: string, enabled: boolean) {
      persist(shortcuts.map((shortcut) => (shortcut.id === id ? { ...shortcut, enabled } : shortcut)));
   }

   function deleteShortcut(id: string) {
      persist(shortcuts.filter((shortcut) => shortcut.id !== id));
      if (editingId === id) resetEditor();
   }

   function isEditableTarget(target: EventTarget | null) {
      return (
         target instanceof HTMLElement &&
         (target.isContentEditable ||
            target.closest(
               "input, textarea, select, [contenteditable='true'], [data-slot='dropdown-menu-trigger'], [data-slot='dropdown-menu-content']"
            ) !== null)
      );
   }

   function handleShortcutKeydown(event: KeyboardEvent) {
      if (event.repeat || isEditableTarget(event.target)) return;
      const physicalKey = event.code;
      const key = physicalKey.startsWith("Key")
         ? physicalKey.slice(3)
         : physicalKey.startsWith("Digit")
           ? physicalKey.slice(5)
           : physicalKey;
      if (!/^(?:[A-Z0-9]|F(?:[1-9]|1[0-2]))$/.test(key)) return;
      const modifiers: Modifier[] = [];
      if (event.metaKey) modifiers.push("Meta");
      if (event.ctrlKey) modifiers.push("Control");
      if (event.altKey) modifiers.push("Alt");
      if (event.shiftKey) modifiers.push("Shift");
      const pressed = `${modifierOrder.filter((modifier) => modifiers.includes(modifier)).join("+")}+${key}`;
      const shortcut = shortcuts.find((candidate) => candidate.enabled && chordKey(candidate) === pressed);
      if (!shortcut) return;

      event.preventDefault();
      event.stopPropagation();
      void launchShortcut(shortcut);
   }

   async function launchShortcut(shortcut: Shortcut) {
      if (runningIds.includes(shortcut.id)) return;
      runningIds = [...runningIds, shortcut.id];
      const failures: string[] = [];
      const minimizeAfterLaunch = localStorage.getItem("stellar-minimize-after-launch") === "true";

      try {
         for (const filename of shortcut.scripts) {
            const script = scripts.find((candidate) => candidate.filename === filename);
            try {
               await invoke("run_script", {
                  filename,
                  url: filename.toLowerCase().endsWith(".html") ? script?.url : undefined,
                  minimizeAfterLaunch
               });
            } catch (error) {
               const message = String(error);
               if (isInDesignDoScriptNotUnderstoodError(error)) {
                  console.warn(message);
               } else {
                  failures.push(`${script?.name ?? filename}: ${message}`);
               }
            }
         }
      } finally {
         runningIds = runningIds.filter((id) => id !== shortcut.id);
      }

      if (failures.length > 0) {
         alert(`InDesign returned an error for one or more scripts in “${shortcut.name}”:\n${failures.join("\n")}`);
      }
   }

</script>

<svelte:window onkeydown={handleShortcutKeydown} />
<Toaster theme={darkMode ? "dark" : "light"} />

<div class="mx-auto flex w-full max-w-5xl flex-col gap-4 py-4">
   <Card.Root>
      <Card.Header>
         <Card.Title class="flex items-center gap-2">
            <Keyboard class="size-5 text-primary" aria-hidden="true" />
            Keyboard shortcuts
            <Badge variant="outline" class="gap-1.5 self-start">
               <Zap aria-hidden="true" />
               Run While Stellar is focused
            </Badge>
         </Card.Title>         
      </Card.Header>
      <Card.Content class="space-y-3">
         {#if shortcuts.length === 0}
            <Empty.Root class="min-h-40 border border-border">
               <Empty.Header>
                  <Empty.Media variant="icon" class="size-10 rounded-xl bg-muted">
                     <Keyboard aria-hidden="true" />
                  </Empty.Media>
                  <Empty.Title>No shortcuts yet</Empty.Title>
                  <Empty.Description>
                     Create a shortcut below to quickly run one or more InDesign scripts.
                  </Empty.Description>
               </Empty.Header>
            </Empty.Root>
         {:else}
            {#each shortcuts as shortcut (shortcut.id)}
               <Item.Root variant="outline" size="sm" class="flex-wrap gap-4 sm:flex-nowrap">
                  <Item.Media variant="icon" class="rounded-md bg-primary/10 p-2 text-primary">
                     <Zap aria-hidden="true" />
                  </Item.Media>
                  <Item.Content class="min-w-0 gap-1.5">
                     <div class="flex flex-wrap items-center gap-2.5">
                        <Item.Title>{shortcut.name}</Item.Title>
                     </div>
                     <Item.Description class="flex flex-wrap items-center gap-x-3 gap-y-2">
                        <Kbd.Group>
                           {#each modifierOrder.filter((modifier) => shortcut.modifiers.includes(modifier)) as modifier (modifier)}
                              <Kbd.Root>{modifierLabel[modifier]}</Kbd.Root>
                           {/each}
                           <Kbd.Root>{shortcut.key}</Kbd.Root>
                        </Kbd.Group>
                        <span class="min-w-0">{shortcut.scripts.map((filename) => scripts.find((script) => script.filename === filename)?.name ?? filename).join(" → ")}</span>
                     </Item.Description>
                  </Item.Content>
                  <div class="flex w-full shrink-0 items-center justify-between gap-3 sm:w-auto sm:justify-end">
                     <div class="flex items-center gap-2">
                        <span class="text-xs text-muted-foreground">{shortcut.enabled ? "On" : "Off"}</span>
                        <Switch
                           checked={shortcut.enabled}
                           aria-label={`${shortcut.enabled ? "Pause" : "Enable"} ${shortcut.name}`}
                           onCheckedChange={(enabled: boolean) => setEnabled(shortcut.id, enabled)}
                        />
                     </div>
                     <ButtonGroup.Root>
                        
                        <Button
                           variant='secondary'
                           aria-label={`Edit ${shortcut.name}`}
                           title="Edit shortcut"
                           onclick={() => startEditing(shortcut)}
                        >
                           <Pencil data-icon="inline-start" /> Revise
                        </Button>
                        <Button
                           variant="destructive"
                           class="text-destructive hover:text-destructive"
                           aria-label={`Delete ${shortcut.name}`}
                           title="Delete shortcut"
                           onclick={() => deleteShortcut(shortcut.id)}
                        >
                           <Trash2 aria-hidden="true" />
                        </Button>
                     </ButtonGroup.Root>
                  </div>
               </Item.Root>
            {/each}
         {/if}
      </Card.Content>
   </Card.Root>

   <Collapsible.Root bind:open={editorOpen}>
      <Card.Root>
         <Card.Header>
            <Collapsible.Trigger>
               {#snippet child({ props })}
                  <Button
                     {...props}
                     variant="ghost"
                     class="group h-auto w-full items-start justify-between gap-4 rounded-md p-2.5 text-left"
                     aria-label={editorOpen ? "Collapse shortcut editor" : "Expand shortcut editor"}
                     title={editorOpen ? "Collapse shortcut editor" : "Expand shortcut editor"}
                  >
                     <div class="min-w-0">
                        <Card.Title class="flex items-center gap-2">
                           {#if editingId}
                              <Pencil class="size-4 text-primary" aria-hidden="true" />
                              Edit shortcut
                           {:else}
                              <Plus class="size-4 text-primary" aria-hidden="true" />
                              Create a shortcut
                           {/if}
                        </Card.Title>
                        <Card.Description>Choose a memorable key and assign one or more scripts.</Card.Description>
                     </div>
                     <ChevronDown
                        class="ml-auto size-4 shrink-0 transition-transform group-data-[state=open]:rotate-180"
                        aria-hidden="true"
                     />
                  </Button>
               {/snippet}
            </Collapsible.Trigger>
         </Card.Header>
         <Collapsible.Content class="space-y-6 px-(--card-spacing)">
            <div class="flex flex-wrap gap-5">
               <label class="flex min-w-0 flex-col gap-2">
                  <span class="text-sm font-medium">Name</span>
                  <Input
                     bind:value={shortcutName}
                     placeholder="e.g. Export for review"
                     maxlength={60}
                  />
               </label>
               <label class="flex min-w-0 flex-col gap-2">
                  <span class="text-sm font-medium">Modifier keys</span>
                  <div class="items-center gap-2">
                     <Kbd.Group class="h-9 min-w-0 justify-center rounded-md px-3">
                        {#each modifierOrder.filter((modifier) => shortcutModifiers.includes(modifier)) as modifier (modifier)}
                           <Kbd.Root>{modifierLabel[modifier]}</Kbd.Root>
                        {/each}
                        {#if shortcutKey}
                           <Kbd.Root>{shortcutKey}</Kbd.Root>
                        {:else if shortcutModifiers.length === 0}
                           <span class="text-xs text-muted-foreground">Choose modifiers</span>
                        {/if}
                     </Kbd.Group>
                  </div>
               </label>
               <label class="flex min-w-0 flex-col gap-2">
                  <span class="text-sm font-medium">Trigger key</span>
                  <DropdownMenu.Root>
                     <DropdownMenu.Trigger
                        class={cn(buttonVariants({ variant: "outline" }), "w-24 justify-between font-mono")}
                        aria-label="Shortcut trigger key"
                     >
                        <span>{shortcutKey || "Choose"}</span>
                        <ChevronDown class="size-4 text-muted-foreground" aria-hidden="true" />
                     </DropdownMenu.Trigger>
                     <DropdownMenu.Content class={cn(darkMode && "dark", "w-56 space-y-1")} align="start">
                        <DropdownMenu.Label class="px-2 text-xs text-muted-foreground">Letters</DropdownMenu.Label>
                        <DropdownMenu.Group class="grid grid-cols-6 gap-1">
                           {#each letterKeys as key (key)}
                              <DropdownMenu.Item
                                 class="justify-center px-1 font-mono"
                                 onSelect={() => (shortcutKey = key)}
                              >
                                 {key}
                              </DropdownMenu.Item>
                           {/each}
                        </DropdownMenu.Group>
                        <DropdownMenu.Label class="px-2 text-xs text-muted-foreground">Numbers</DropdownMenu.Label>
                        <DropdownMenu.Group class="grid grid-cols-5 gap-1">
                           {#each numberKeys as key (key)}
                              <DropdownMenu.Item
                                 class="justify-center px-1 font-mono"
                                 onSelect={() => (shortcutKey = key)}
                              >
                                 {key}
                              </DropdownMenu.Item>
                           {/each}
                        </DropdownMenu.Group>
                        <DropdownMenu.Label class="px-2 text-xs text-muted-foreground">Function keys</DropdownMenu.Label>
                        <DropdownMenu.Group class="grid grid-cols-4 gap-1">
                           {#each functionKeys as key (key)}
                              <DropdownMenu.Item
                                 class="justify-center px-1 font-mono"
                                 onSelect={() => (shortcutKey = key)}
                              >
                                 {key}
                              </DropdownMenu.Item>
                           {/each}
                        </DropdownMenu.Group>
                     </DropdownMenu.Content>
                  </DropdownMenu.Root>
               </label>
            </div>
   
            <div class="space-y-3">
               <div>
                  <p class="text-sm font-medium">Modifier combination</p>
                  <p class="mt-1 text-xs text-muted-foreground">Use a less common chord to avoid accidental triggers.</p>
               </div>
               <ButtonGroup.Root orientation="vertical" class="w-full">
                  {#each modifierPresets as preset}
                     {@const active = preset.modifiers.length === shortcutModifiers.length && preset.modifiers.every((modifier) => shortcutModifiers.includes(modifier))}
                     <Button
                        type="button"
                        variant={active ? "default" : "outline"}
                        class="h-auto min-h-14 w-full justify-between gap-4 px-3 py-2.5 text-left"
                        aria-pressed={active}
                        onclick={() => (shortcutModifiers = [...preset.modifiers])}
                     >
                        <span class="flex min-w-0 flex-col items-start gap-1">
                           <span class="flex flex-wrap items-center gap-2">
                              <span>{preset.label}</span>
                              {#if preset.recommended}
                                 <Badge variant="secondary" class="text-[0.65rem] bg-green-50 text-green-700 dark:bg-green-950 dark:text-green-300">Recommended</Badge>
                              {/if}
                           </span>
                           <span class="text-xs font-normal opacity-75">{preset.description}</span>
                        </span>
                        <Kbd.Group class="shrink-0">
                           {#each preset.modifiers as modifier (modifier)}
                              <Kbd.Root>{modifierLabel[modifier]}</Kbd.Root>
                           {/each}
                        </Kbd.Group>
                     </Button>
                  {/each}
               </ButtonGroup.Root>
            </div>
   
            <div class="space-y-3">
               <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
                  <div>
                     <p class="text-sm font-medium">Scripts to run</p>
                     <p class="mt-1 text-xs text-muted-foreground">Runs in the order selected.</p>
                  </div>
                  <div class="flex items-center gap-2">
                     <Badge variant="secondary">{selectedScripts.length} selected</Badge>
                     <InputGroup.Root class="w-full sm:max-w-64">
                        <InputGroup.Input
                           aria-label="Search scripts"
                           bind:value={scriptSearch}
                           placeholder="Search scripts..."
                        />
                        <InputGroup.Addon>
                           <Search aria-hidden="true" />
                        </InputGroup.Addon>
                     </InputGroup.Root>
                  </div>
               </div>
   
               {#if scriptsError}
                  <Item.Root variant="outline" size="sm">
                     <Item.Content>
                        <Item.Title>Scripts unavailable</Item.Title>
                        <Item.Description>{scriptsError}</Item.Description>
                     </Item.Content>
                  </Item.Root>
               {:else if !scriptsLoaded}
                  <Item.Root variant="outline" size="sm">
                     <Item.Content>
                        <Item.Title>Loading scripts…</Item.Title>
                     </Item.Content>
                  </Item.Root>
               {:else if visibleScripts.length === 0}
                  <Item.Root variant="outline" size="sm">
                     <Item.Content>
                        <Item.Title>{scripts.length ? "No matching scripts" : "No scripts available"}</Item.Title>
                        <Item.Description>
                           {scripts.length ? "Try another search." : "Check the Library tab and make sure scripts are installed."}
                        </Item.Description>
                     </Item.Content>
                  </Item.Root>
               {:else}
                  <div class="grid max-h-60 gap-2 overflow-y-auto rounded-lg border border-border p-2 sm:grid-cols-2">
                     {#each visibleScripts as script (script.filename)}
                        {@const selected = selectedScripts.includes(script.filename)}
                        <Button
                           type="button"
                           variant={selected ? "default" : "outline"}
                           class="h-auto min-h-10 justify-start gap-2.5 text-left"
                           aria-pressed={selected}
                           onclick={() => toggleScript(script.filename)}
                        >
                           {#if selected}
                              <Check class="size-4" aria-hidden="true" />
                           {:else}
                              <Plus class="size-4 text-muted-foreground" aria-hidden="true" />
                           {/if}
                           <span class="min-w-0 truncate">{script.name}</span>
                        </Button>
                     {/each}
                  </div>
               {/if}
            </div>
   
            <ButtonGroup.Root class="ml-auto">
               {#if editingId}
                  <Button variant="outline" onclick={resetEditor}>
                     <X aria-hidden="true" />
                     Cancel
                  </Button>
               {/if}
               <Button onclick={saveShortcut} disabled={!scriptsLoaded || Boolean(scriptsError)}>
                  {#if editingId}
                     <Check aria-hidden="true" />
                  {:else}
                     <Plus aria-hidden="true" />
                  {/if}
                  {editingId ? "Save changes" : "Add shortcut"}
               </Button>
            </ButtonGroup.Root>
         </Collapsible.Content>
      </Card.Root>
   </Collapsible.Root>

</div>

<script lang="ts">
   import { invoke } from "@tauri-apps/api/core";
   import { onMount } from "svelte";
   import { Badge } from "$lib/components/ui/badge/index.js";
   import { Button } from "$lib/components/ui/button";
   import * as Card from "$lib/components/ui/card/index.js";
   import { Input } from "$lib/components/ui/input/index.js";
   import * as Item from "$lib/components/ui/item/index.js";
   import * as Kbd from "$lib/components/ui/kbd/index.js";
   import { Toaster } from "$lib/components/ui/sonner/index.js";
   import { Switch } from "$lib/components/ui/switch/index.js";
   import { toast } from "svelte-sonner";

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

   const storageKey = "stellar-keyboard-shortcuts";
   const modifierOrder: Modifier[] = ["Meta", "Control", "Alt", "Shift"];
   const modifierLabel: Record<Modifier, string> = {
      Meta: "⌘",
      Control: "⌃",
      Alt: "⌥",
      Shift: "⇧"
   };
   const modifierPresets: { label: string; detail: string; modifiers: Modifier[] }[] = [
      { label: "Hyper", detail: "⌘ ⌃ ⌥ ⇧ · Recommended", modifiers: ["Meta", "Control", "Alt", "Shift"] },
      { label: "Control + Option + Shift", detail: "⌃ ⌥ ⇧", modifiers: ["Control", "Alt", "Shift"] },
      { label: "Command + Control + Option", detail: "⌘ ⌃ ⌥", modifiers: ["Meta", "Control", "Alt"] }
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
   }

   function startEditing(shortcut: Shortcut) {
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
         (target.isContentEditable || target.closest("input, textarea, select, [contenteditable='true']") !== null)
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
               failures.push(`${script?.name ?? filename}: ${String(error)}`);
            }
         }
      } finally {
         runningIds = runningIds.filter((id) => id !== shortcut.id);
      }

      if (failures.length > 0) {
         alert(`Could not launch every script in “${shortcut.name}”:\n${failures.join("\n")}`);
      }
   }

   function handleKeyInput(event: Event) {
      shortcutKey = (event.currentTarget as HTMLInputElement).value.toUpperCase().replace(/[^A-Z0-9]/g, "").slice(0, 3);
   }
</script>

<svelte:window onkeydown={handleShortcutKeydown} />
<Toaster />

<div class="mx-auto flex w-full max-w-5xl flex-col gap-4 py-4">
   <Card.Root>
      <Card.Header>
         <div class="flex flex-col gap-3 sm:flex-row sm:items-start sm:justify-between">
            <div>
               <Card.Title class="flex items-center gap-2">
                  <span aria-hidden="true">⌘</span>
                  Keyboard shortcuts
               </Card.Title>
               <Card.Description class="mt-1">
                  Run one or more InDesign scripts with a key combination.
               </Card.Description>
            </div>
            <Badge variant="outline">Works while Stellar is focused</Badge>
         </div>
      </Card.Header>
      <Card.Content class="space-y-3">
         <Item.Root variant="outline" size="sm">
            <Item.Content>
               <Item.Title>Choose combinations that stay out of the way</Item.Title>
               <Item.Description>
                  Hyper (⌘ + ⌃ + ⌥ + ⇧) is the safest choice. Avoid common system and app shortcuts such as ⌘C, ⌘Q, or ⌘Tab.
                  Shortcuts only trigger while the Stellar window is focused.
               </Item.Description>
            </Item.Content>
         </Item.Root>
      </Card.Content>
   </Card.Root>

   <Card.Root>
      <Card.Header>
         <Card.Title>{editingId ? "Edit shortcut" : "Create a shortcut"}</Card.Title>
         <Card.Description>Choose a memorable key and assign one or more scripts.</Card.Description>
      </Card.Header>
      <Card.Content class="space-y-5">
         <div class="grid gap-4 sm:grid-cols-2">
            <label class="space-y-2 text-sm font-medium">
               Shortcut name
               <Input bind:value={shortcutName} placeholder="e.g. Export for review" maxlength={60} />
            </label>
            <label class="space-y-2 text-sm font-medium">
               Trigger key
               <div class="flex items-center gap-2">
                  <Kbd.Group class="min-h-9 min-w-24 justify-center rounded-md border border-input bg-muted px-3">
                     {#each modifierOrder.filter((modifier) => shortcutModifiers.includes(modifier)) as modifier (modifier)}
                        <Kbd.Root>{modifierLabel[modifier]}</Kbd.Root>
                     {/each}
                     {#if shortcutKey}
                        <Kbd.Root>{shortcutKey}</Kbd.Root>
                     {:else if shortcutModifiers.length === 0}
                        <span class="text-xs text-muted-foreground">Choose modifiers</span>
                     {/if}
                  </Kbd.Group>
                  <Input
                     aria-label="Shortcut trigger key"
                     bind:value={shortcutKey}
                     oninput={handleKeyInput}
                     placeholder="A"
                     maxlength={3}
                     class="max-w-24 font-mono uppercase"
                  />
               </div>
            </label>
         </div>

         <div class="space-y-2">
            <p class="text-sm font-medium">Modifier combination</p>
            <div class="grid gap-2 sm:grid-cols-3">
               {#each modifierPresets as preset}
                  {@const active = preset.modifiers.length === shortcutModifiers.length && preset.modifiers.every((modifier) => shortcutModifiers.includes(modifier))}
                  <Button
                     type="button"
                     variant={active ? "default" : "outline"}
                     class="h-auto min-h-12 flex-col items-start py-2 text-left"
                     aria-pressed={active}
                     onclick={() => (shortcutModifiers = [...preset.modifiers])}
                  >
                     <span>{preset.label}</span>
                     <span class="text-xs opacity-75">{preset.detail}</span>
                  </Button>
               {/each}
            </div>
         </div>

         <div class="space-y-2">
            <div class="flex flex-col gap-2 sm:flex-row sm:items-center sm:justify-between">
               <div>
                  <p class="text-sm font-medium">Scripts to run</p>
                  <p class="text-xs text-muted-foreground">{selectedScripts.length} selected · runs in order shown</p>
               </div>
               <Input
                  aria-label="Search scripts"
                  bind:value={scriptSearch}
                  placeholder="Search scripts..."
                  class="sm:max-w-64"
               />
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
               <div class="grid max-h-56 gap-2 overflow-y-auto rounded-lg border border-border p-2 sm:grid-cols-2">
                  {#each visibleScripts as script (script.filename)}
                     {@const selected = selectedScripts.includes(script.filename)}
                     <Button
                        type="button"
                        variant={selected ? "default" : "outline"}
                        class="h-auto min-h-10 justify-start text-left"
                        aria-pressed={selected}
                        onclick={() => toggleScript(script.filename)}
                     >
                        <span class="min-w-0 truncate">{script.name}</span>
                     </Button>
                  {/each}
               </div>
            {/if}
         </div>

         <div class="flex flex-wrap justify-end gap-2">
            {#if editingId}
               <Button variant="outline" onclick={resetEditor}>Cancel</Button>
            {/if}
            <Button onclick={saveShortcut} disabled={!scriptsLoaded || Boolean(scriptsError)}>
               {editingId ? "Save changes" : "Add shortcut"}
            </Button>
         </div>
      </Card.Content>
   </Card.Root>

   <Card.Root>
      <Card.Header>
         <Card.Title>Configured shortcuts</Card.Title>
         <Card.Description>{shortcuts.length} shortcut{shortcuts.length === 1 ? "" : "s"} saved on this device.</Card.Description>
      </Card.Header>
      <Card.Content class="space-y-2">
         {#if shortcuts.length === 0}
            <Item.Root variant="outline" size="sm">
               <Item.Content>
                  <Item.Title>No shortcuts yet</Item.Title>
                  <Item.Description>Create one above to quickly run your favorite scripts.</Item.Description>
               </Item.Content>
            </Item.Root>
         {:else}
            {#each shortcuts as shortcut (shortcut.id)}
               <Item.Root variant="outline" size="sm" class="flex-wrap gap-3 sm:flex-nowrap">
                  <Item.Content class="min-w-0">
                     <div class="flex flex-wrap items-center gap-2">
                        <Item.Title>{shortcut.name}</Item.Title>
                        <Badge variant={shortcut.enabled ? "secondary" : "outline"}>{shortcut.enabled ? "Enabled" : "Paused"}</Badge>
                     </div>
                     <Item.Description class="mt-1 flex flex-wrap items-center gap-2">
                           <Kbd.Group>
                              {#each modifierOrder.filter((modifier) => shortcut.modifiers.includes(modifier)) as modifier (modifier)}
                                 <Kbd.Root>{modifierLabel[modifier]}</Kbd.Root>
                              {/each}
                              <Kbd.Root>{shortcut.key}</Kbd.Root>
                           </Kbd.Group>
                        <span>{shortcut.scripts.map((filename) => scripts.find((script) => script.filename === filename)?.name ?? filename).join(" → ")}</span>
                     </Item.Description>
                  </Item.Content>
                  <div class="flex items-center gap-1">
                     <Switch
                        checked={shortcut.enabled}
                        aria-label={`${shortcut.enabled ? "Pause" : "Enable"} ${shortcut.name}`}
                        onCheckedChange={(enabled: boolean) => setEnabled(shortcut.id, enabled)}
                     />
                     <Button
                        size="sm"
                        variant="outline"
                        disabled={!shortcut.enabled || runningIds.includes(shortcut.id)}
                        onclick={() => launchShortcut(shortcut)}
                     >
                        {runningIds.includes(shortcut.id) ? "Running…" : "Run"}
                     </Button>
                     <Button size="sm" variant="outline" onclick={() => startEditing(shortcut)}>Edit</Button>
                     <Button size="sm" variant="ghost" aria-label={`Delete ${shortcut.name}`} onclick={() => deleteShortcut(shortcut.id)}>Delete</Button>
                  </div>
               </Item.Root>
            {/each}
         {/if}
      </Card.Content>
   </Card.Root>
</div>

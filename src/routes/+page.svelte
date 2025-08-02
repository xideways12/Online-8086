<script>
  import { Button } from '$lib/components/ui/button';
  import CodeEditor from '$lib/components/CodeEditor.svelte';
  import RegistersPanel from '$lib/components/RegistersPanel.svelte';
</script>

<div class="flex h-screen bg-background text-foreground">
  <!-- Left Panel -->
  <div class="w-2/3 p-6 space-y-4">
    <h1 class="font-mono text-yellow-400 text-3xl">8086 Compiler</h1>
    <CodeEditor />
    <div class="flex gap-2">
      <Button class="bg-yellow-400 text-black hover:bg-yellow-500">Compile</Button>
      <Button variant="outline">Run</Button>
      <Button variant="outline">Next</Button>
      <Button variant="outline">Stop</Button>
    </div>
  </div>

  <!-- Right Panel -->
  <div class="w-1/3 p-4 bg-muted rounded-l-xl overflow-y-auto">
    <RegistersPanel />
  </div>
</div>

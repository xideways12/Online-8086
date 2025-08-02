<script>
  import { Card, CardContent } from '@/ui/card';

  const registers = [
    { name: 'AX', value: '0000' },
    { name: 'BX', value: '0000' },
    { name: 'CX', value: '0000' },
    { name: 'DX', value: '0000' }
  ];

  const flags = ['OF', 'DF', 'IF', 'TF', 'SF', 'ZF', 'AF', 'PF'];
</script>

<Card class="mb-4">
  <CardContent class="space-y-2">
    <h2 class="text-lg font-semibold">Registers</h2>
    <div class="grid grid-cols-2 gap-2">
      {#each registers as reg}
        <div class="flex justify-between font-mono text-sm">
          <span>{reg.name}</span>
          <span class="text-green-400">{reg.value}</span>
        </div>
      {/each}
    </div>

    <h2 class="mt-4 text-lg font-semibold">Flags</h2>
    <div class="grid grid-cols-8 text-xs text-green-400 gap-1">
      {#each flags as flag}
        <div class="text-center">{flag}</div>
      {/each}
    </div>
    <div class="grid grid-cols-8 text-xs text-green-400 gap-1">
      {#each flags as _}
        <div class="text-center">0</div>
      {/each}
    </div>
  </CardContent>
</Card>

<script>
  let code = `; Hello World program!
hello: DB "Hello World"
start:
  MOV AH, 0x13
  MOV CX, 11
  MOV BX, 0
  MOV ES, BX
  MOV BP, OFFSET hello
  MOV DL, 0
  int 0x10`;
</script>

<textarea
  bind:value={code}
  class="w-full h-80 bg-black text-green-400 font-mono p-4 rounded-md resize-none border"
/>

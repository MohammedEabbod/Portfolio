<script lang="ts">
  import { cn } from '../utils';

  interface Props {
    rows?: number;
    cols?: number;
    cellSize?: number;
    class?: string;
  }

  let {
    rows = 8,
    cols = 27,
    cellSize = 56,
    class: className
  }: Props = $props();

  let clickedCell = $state<{ row: number; col: number } | null>(null);
  let rippleKey = $state(0);
  let containerRef: HTMLDivElement | null = null;

  function handleCellClick(row: number, col: number) {
  clickedCell = { row, col };
  rippleKey += 1;

  // نرجع الحالة بعد ما يخلص الأنيميشن
  // غطّي أكبر مدة تتوقعها للأنيميشن (مثلاً 800ms)
  setTimeout(() => {
    clickedCell = null;
  }, 800);
}

</script>

<div
  bind:this={containerRef}
  class={cn(
    "absolute inset-0 h-full w-full",
        "[--cell-border-color:var(--color-neutral-300)] [--cell-fill-color:var(--color-neutral-100)] [--cell-shadow-color:var(--color-neutral-500)]",
        "dark:[--cell-border-color:var(--color-neutral-700)] dark:[--cell-fill-color:var(--color-neutral-900)] dark:[--cell-shadow-color:var(--color-neutral-800)]",
    className
  )}
>
  <div class="relative h-auto w-auto overflow-hidden">
    {@render DivGrid({
      rows,
      cols,
      cellSize,
      clickedCell,
      rippleKey,
      onCellClick: handleCellClick
    })}
  </div>
</div>

{#snippet DivGrid({
  rows,
  cols,
  cellSize,
  clickedCell,
  rippleKey,
  onCellClick
}: {
  rows: number;
  cols: number;
  cellSize: number;
  clickedCell: { row: number; col: number } | null;
  rippleKey: number;
  onCellClick: (row: number, col: number) => void;
})}
  {@const cells = Array.from({ length: rows * cols }, (_, idx) => idx)}

  {@const gridStyle = `
    display: grid;
    grid-template-columns: repeat(${cols}, ${cellSize}px);
    grid-template-rows: repeat(${rows}, ${cellSize}px);
    width: ${cols * cellSize}px;
    height: ${rows * cellSize}px;
    margin-inline: auto;
  `}

  <div
    class="relative z-3 mask-radial-from-20% mask-radial-at-top opacity-60"
    style={gridStyle}
  >
    {#each cells as idx (idx + rippleKey)}
      {@const rowIdx = Math.floor(idx / cols)}
      {@const colIdx = idx % cols}
      {@const distance = clickedCell
        ? Math.hypot(clickedCell.row - rowIdx, clickedCell.col - colIdx)
        : 0}
      {@const delay = clickedCell ? Math.max(0, distance * 55) : 0}
      {@const duration = 200 + distance * 80}
      {@const cellStyle = clickedCell
        ? `--delay: ${delay}ms; --duration: ${duration}ms; background-color: var(--cell-fill-color); border-color: var(--cell-border-color);`
        : 'background-color: var(--cell-fill-color); border-color: var(--cell-border-color);'}

      <button
  type="button"
  aria-label="ripple cell"
  tabindex="0"
  class={cn(
    'cell relative border-[0.5px] opacity-40 transition-opacity duration-150 will-change-transform hover:opacity-100 dark:shadow-[0px_0px_40px_1px_var(--cell-shadow-color)_inset]',
    clickedCell && 'animate-cell-ripple [animation-fill-mode:none]'
  )}
  style={cellStyle}
  onclick={() => onCellClick(rowIdx, colIdx)}
  onkeydown={(e) => {
    if (e.key === 'Enter') onCellClick(rowIdx, colIdx);
  }}
></button>


    {/each}
  </div>
{/snippet}

<script lang="ts">
  import type { ClassValue } from "svelte/elements";

  type IconProps = {
    class?: ClassValue;
    size?: string | number;
  };

  let { class: className, size }: IconProps = $props();
</script>

<svg
  fill="none"
  height="24"
  viewBox="0 0 24 24"
  width="24"
  xmlns="http://www.w3.org/2000/svg"
  class={className}
  style="width: {size}px; height: {size}px"
>
  <path fill="#7f52ff" d="M24 24H0V0h24L12 12Z" />
</svg>

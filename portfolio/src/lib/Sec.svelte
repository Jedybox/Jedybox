<script lang="ts">
    import type { Snippet } from "svelte";
    import type { ClassValue } from "svelte/elements";

    interface Props {
      children?: Snippet;
      class?: ClassValue;
      id?: string;
    }

    let { children, class: className, id }: Props = $props();
</script>

<section {id} class={["px-5 py-5 md:px-10 md:py-10 lg:px-20 lg:py-10 text-[#20241E] flex flex-col md:flex-row w-full", className]}>
    {@render children?.()}
</section>

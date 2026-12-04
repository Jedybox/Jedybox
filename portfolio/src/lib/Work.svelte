<script lang="ts">

    interface Props {
      urlImage: string;
      title: string;
      sub: string;
      description: string;
      bg: string;
      techStack: string[];
      projectLink: string;
    }

    let { urlImage, title, sub, description, bg, techStack, projectLink}: Props = $props();

</script>

<div class="flex flex-col md:flex-row lg:flex-col lg:flex-1 gap-2 mt-10">
    <div class={["max-h-80 overflow-hidden py-7 px-5 flex md:flex-4 flex-col items-center justify-center rounded-xl" , bg]}>
        <img src={urlImage} alt="project" class="max-h-64 max-w-full rounded-lg object-contain">
    </div>
    <div class="leading-normal flex md:flex-6 flex-col gap-2 md:justify-center lg:justify-start">
        <h1 class="font-medium text-2xl">{title}</h1>
        <h3 class="font-medium">{sub}</h3>
        <p class="font-normal text-[#64695F]">{description}</p>
        <div class="flex flex-wrap gap-2">
            {#each techStack as tech}
                <span class="whitespace-nowrap rounded-lg border border-[#BBC6B3] px-3 py-1 text-sm text-[#64695F]">{tech}</span>
            {/each}
        </div>
        <a href={projectLink} class="font-medium text-md mb-5 mt-2 cursor-pointer w-fit"  target="_blank" rel="noopener noreferrer">View project ↗</a>
    </div>
</div>

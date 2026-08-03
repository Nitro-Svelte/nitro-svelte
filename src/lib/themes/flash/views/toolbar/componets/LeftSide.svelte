<script lang="ts">
    import { CreateLinkEvent, GoToHotelView } from "$lib/api";
	import { getRoomSession } from "$lib/events";
	import Button from "$lib/components/common/Button.svelte";
	import Flex from "$lib/components/common/Flex.svelte";

	let isVisible = $state(false);
</script>

<Flex class="gap-0 justify-center items-center w-full">
    <Flex id="hotel-view" center class="h-7.5">
        {#if !getRoomSession()}
            <Button 
                id="home-button" 
                class="bg-(image:--toolbar-spritesheet) hover:-translate-0.5 w-8 h-7.5 bg-position-[-71px_-54px]" 
                onclick={() => CreateLinkEvent("navigator/goto/home")} />
        {:else}
            <Button 
            id="hotel-view-button" 
            class="bg-(image:--toolbar-spritesheet) hover:-translate-0.5 w-7 h-7 bg-position-[-77px_-26px]" 
            onclick={() => GoToHotelView()} />
        {/if}
    </Flex>
    <Button 
        id="rooms-button" 
        class="bg-(image:--toolbar-spritesheet) hover:-translate-0.5 w-11 h-7.5 bg-position-[-77px_-127px]" 
        onclick={() => CreateLinkEvent("navigator/toggle")}/>
    <Button 
        id="catalog-button" 
        class="bg-(image:--toolbar-spritesheet) hover:-translate-0.5 w-9.25 h-9.25 bg-position-[-2px_-38px]"
        onclick={() => CreateLinkEvent("catalog/toggle")}
    />
    <Button 
        id="inventory-button" 
        class="bg-(image:--toolbar-spritesheet) hover:-translate-0.5 w-11 h-10.25 bg-position-[-63px_-85px]" />
    <Button 
        id="camera-button" 
        class="bg-(image:--toolbar-spritesheet) hover:-translate-0.5 w-9.75 h-11.25 bg-position-[-38px_0px]" />
</Flex>
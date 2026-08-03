<script>
	import Flex from "$lib/components/common/Flex.svelte";
	import LeftSide from "./componets/LeftSide.svelte";

</script>

<Flex class="fixed bottom-0 left-0 right-0 h-0">
    <Flex class="absolute -left-2.5 -right-2.5 bottom-0 h-12.75 bg-[#53524F] border-t-px border-black/25 border-t box-border"></Flex>
    <Flex class="absolute bottom-0 left-0 h-12 bg-[#55534e]">
        <Flex class="absolute top-0 bg-[#2E2D2B] h-11.75 min-w-5">
            <LeftSide />
        </Flex>
    </Flex>
</Flex>
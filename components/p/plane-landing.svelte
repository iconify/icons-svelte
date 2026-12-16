<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/upcvlui1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="upcvlui1k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:plane-landing" {...props}></Icon>

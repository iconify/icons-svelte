<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jo8emyggg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jo8emyggg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-arrow-down-right-exit" {...props}></Icon>

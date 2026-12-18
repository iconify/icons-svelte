<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5r1n0bod.css';
import '../../css/r/r3r9__2ed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5r1n0bod"/><path class="r3r9__2ed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:refresh-solid" {...props}></Icon>

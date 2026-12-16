<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f8vns12sy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f8vns12sy wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:fence-gloss" {...props}></Icon>

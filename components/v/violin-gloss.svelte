<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y0oqgcbir.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y0oqgcbir"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:violin-gloss" {...props}></Icon>

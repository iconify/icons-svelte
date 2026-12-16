<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nkbe0hbjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nkbe0hbjr wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:clover-gloss" {...props}></Icon>

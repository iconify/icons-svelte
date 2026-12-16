<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oxqzgkb1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oxqzgkb1a wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cctv-gloss" {...props}></Icon>

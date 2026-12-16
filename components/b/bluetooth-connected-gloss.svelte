<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rviivlbwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rviivlbwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bluetooth-connected-gloss" {...props}></Icon>

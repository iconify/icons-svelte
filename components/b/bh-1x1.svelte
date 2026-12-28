<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/erzf03bmv.css';
import '../../css/f/fei28g8sw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="erzf03bmv"/><path class="fei28g8sw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bh-1x1" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/erzf03bmv.css';
import '../../css/y/yx319rbsk.css';
import '../../css/h/hcj7zv6_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="erzf03bmv"/><path class="yx319rbsk"/><path class="hcj7zv6_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bg-1x1" {...props}></Icon>

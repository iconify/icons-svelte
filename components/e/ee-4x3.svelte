<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sqt57y1th.css';
import '../../css/d/dpqcsob2f.css';
import '../../css/d/d20s0p7uf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="sqt57y1th"/><path class="dpqcsob2f"/><path class="d20s0p7uf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ee-4x3" {...props}></Icon>

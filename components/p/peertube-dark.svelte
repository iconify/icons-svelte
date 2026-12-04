<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n55op_hzc.css';
import '../../css/r/raxry2s-d.css';
import '../../css/k/kko2tbc9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="n55op_hzc"/><path class="raxry2s-d"/><path class="kko2tbc9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:peertube-dark" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/c438ceftc.css';
import '../../css/w/wveor6bwl.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/x/xb1v5rxjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="c438ceftc"/><path class="wveor6bwl"/><path class="sxs-rfblv"/><path class="xb1v5rxjh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pin-off" {...props}></Icon>

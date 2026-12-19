<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/f/fct4qllag.css';
import '../../css/w/wc-mkpb2s.css';
import '../../css/e/e30xllb_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="fct4qllag"/><path class="wc-mkpb2s"/><path class="e30xllb_d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-notif" {...props}></Icon>

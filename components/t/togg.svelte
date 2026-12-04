<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/kvj9ics9c.css';
import '../../css/w/wv6syfbxz.css';
import '../../css/m/mpnb1lbmh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":165,"height":40};
const content = `<g class="ft5dv1b6b"><path class="kvj9ics9c"/><path class="wv6syfbxz"/><path class="mpnb1lbmh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:togg" {...props}></Icon>

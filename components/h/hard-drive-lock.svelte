<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c9up3lbct.css';
import '../../css/o/orz7wpxlh.css';
import '../../css/i/iq7c02bsp.css';
import '../../css/y/yd5prybti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c9up3lbct"/><path class="orz7wpxlh"/><circle class="iq7c02bsp"/><path class="yd5prybti"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hard-drive-lock" {...props}></Icon>

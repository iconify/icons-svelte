<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d2doikbky.css';
import '../../css/g/gl_vod26d.css';
import '../../css/l/lmpu0ek_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="d2doikbky"/><rect class="gl_vod26d"/><path class="lmpu0ek_m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cable" {...props}></Icon>

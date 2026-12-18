<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f4ljskb1i.css';
import '../../css/y/yd5prybti.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f4ljskb1i"/><line x1="10.5" x2="13.5" y1="7.5" y2="7.5"/><path class="yd5prybti"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:file-cabinet-lock" {...props}></Icon>

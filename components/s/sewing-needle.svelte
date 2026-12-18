<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtclsvuqa.css';
import '../../css/u/ug-kk985y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="15.5" y1="20" y2="8.5"/><path class="rtclsvuqa"/><path class="ug-kk985y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sewing-needle" {...props}></Icon>

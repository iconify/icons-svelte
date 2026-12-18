<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sh259bcze.css';
import '../../css/o/oq071lbya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sh259bcze"/><line x1="15.5" x2="21" y1="12" y2="12"/><path class="oq071lbya"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:api-request" {...props}></Icon>

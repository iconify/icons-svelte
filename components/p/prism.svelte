<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iv0fmacwe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iv0fmacwe"/><line x1="2.75" x2="8.6" y1="13.75" y2="10.6"/><line x1="8.6" x2="15.75" y1="10.6" y2="11.25"/><line x1="15.75" x2="21.25" y1="11.25" y2="10"/><line x1="15.75" x2="21.25" y1="11.25" y2="13"/><line x1="15.75" x2="21.25" y1="11.25" y2="16"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:prism" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k6g1jgnze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k6g1jgnze"/><line x1="11" x2="11" y1="14.5" y2="16.75"/><line x1="9.25" x2="9.25" y1="2.75" y2="4.75"/><line x1="4.25" x2="5.75" y1="4.75" y2="6.25"/><line x1="14.25" x2="12.75" y1="4.75" y2="6.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-tap" {...props}></Icon>

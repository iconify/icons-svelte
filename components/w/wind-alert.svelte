<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/chym7pn-p.css';
import '../../css/c/cubv_ibhf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="chym7pn-p"/><line x1="3" x2="9.5" y1="17" y2="17"/><path class="cubv_ibhf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:wind-alert" {...props}></Icon>

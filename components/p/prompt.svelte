<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wjdxlc6cl.css';
import '../../css/q/qcyanw81p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wjdxlc6cl"/><line x1="6.5" x2="6.5" y1="9.75" y2="14.25"/><path class="qcyanw81p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:prompt" {...props}></Icon>

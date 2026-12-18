<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/do2q2nahy.css';
import '../../css/t/t2r0b55bv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="do2q2nahy"/><line x1="7" x2="14" y1="6.5" y2="6.5"/><path class="t2r0b55bv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:socks" {...props}></Icon>

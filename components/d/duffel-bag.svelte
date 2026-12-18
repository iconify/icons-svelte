<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uej5kdbtd.css';
import '../../css/t/timkjcc0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="uej5kdbtd"/><path class="timkjcc0e"/><line x1="7" x2="7" y1="9" y2="19.5"/><line x1="17" x2="17" y1="9" y2="19.5"/><line x1="9.5" x2="14.5" y1="12.5" y2="12.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:duffel-bag" {...props}></Icon>

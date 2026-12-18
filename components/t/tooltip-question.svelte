<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f7x5_1bej.css';
import '../../css/x/xf4greboa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f7x5_1bej"/><line x1="7" x2="17" y1="10.5" y2="10.5"/><path class="xf4greboa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tooltip-question" {...props}></Icon>

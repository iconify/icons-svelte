<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vrp8qrbvx.css';
import '../../css/e/etv4ftvjh.css';
import '../../css/x/xf4greboa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vrp8qrbvx"/><path class="etv4ftvjh"/><line x1="8" x2="16" y1="5.25" y2="9.75"/><path class="xf4greboa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:package-question" {...props}></Icon>

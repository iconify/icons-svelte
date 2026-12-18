<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qvn-e4ove.css';
import '../../css/y/y3ja3hbuv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qvn-e4ove"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><path class="y3ja3hbuv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hospital" {...props}></Icon>

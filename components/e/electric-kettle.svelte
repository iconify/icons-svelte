<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dhhuxjlau.css';
import '../../css/v/v6ua2k3mf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dhhuxjlau"/><path class="v6ua2k3mf"/><line x1="4.5" x2="17.5" y1="21" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:electric-kettle" {...props}></Icon>

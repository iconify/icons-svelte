<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w_nx4vmtn.css';
import '../../css/f/f3vs9u1xr.css';
import '../../css/h/hpr52o2fi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w_nx4vmtn"/><circle class="f3vs9u1xr"/><path class="hpr52o2fi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:teapot" {...props}></Icon>

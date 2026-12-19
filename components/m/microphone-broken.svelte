<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jwj8_sbfl.css';
import '../../css/p/p3dg9abrj.css';
import '../../css/d/d3kvunb7p.css';
import '../../css/j/jycn_fbwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jwj8_sbfl"/><path class="p3dg9abrj"/><path class="d3kvunb7p"/><path class="jycn_fbwy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microphone-broken" {...props}></Icon>

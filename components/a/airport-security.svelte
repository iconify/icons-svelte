<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o2u1dcxcm.css';
import '../../css/u/unmjjutjp.css';
import '../../css/v/vzeumxbqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o2u1dcxcm"/><circle class="unmjjutjp"/><path class="vzeumxbqr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:airport-security" {...props}></Icon>

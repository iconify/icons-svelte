<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_pzm8u1g.css';
import '../../css/h/h3v3urbru.css';
import '../../css/o/op3qa83om.css';
import '../../css/e/e3i9vqbgq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_pzm8u1g"/><path class="h3v3urbru"/><circle class="op3qa83om"/><circle class="e3i9vqbgq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:octopus" {...props}></Icon>

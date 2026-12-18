<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nl1o82bph.css';
import '../../css/j/j-97t6czk.css';
import '../../css/j/judicibpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="nl1o82bph"/><circle class="j-97t6czk"/><path class="judicibpg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:peer-to-peer" {...props}></Icon>

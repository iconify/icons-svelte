<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x76g5xb3a.css';
import '../../css/d/diidsp0xr.css';
import '../../css/g/gso7v-jci.css';
import '../../css/j/jslzt8cna.css';
import '../../css/d/dh4ssrb7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="x76g5xb3a"/><path class="diidsp0xr"/><rect class="gso7v-jci"/><circle class="jslzt8cna"/><circle class="dh4ssrb7s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:board-game" {...props}></Icon>

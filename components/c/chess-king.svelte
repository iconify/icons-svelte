<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rucivg-0u.css';
import '../../css/k/kwvav1b0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rucivg-0u"/><rect class="kwvav1b0n"/><line x1="8.25" x2="15.75" y1="14.25" y2="14.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chess-king" {...props}></Icon>

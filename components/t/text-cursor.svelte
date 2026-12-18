<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k7f82tvmd.css';
import '../../css/k/kkbjp66xy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k7f82tvmd"/><line x1="12" x2="12" y1="6" y2="18"/><path class="kkbjp66xy"/><line x1="10" x2="14" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:text-cursor" {...props}></Icon>

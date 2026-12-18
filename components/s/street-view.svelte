<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5g6cpb9d.css';
import '../../css/b/by-jsacqk.css';
import '../../css/w/w7d-w7bwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="b5g6cpb9d"/><path class="by-jsacqk"/><path class="w7d-w7bwc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:street-view" {...props}></Icon>

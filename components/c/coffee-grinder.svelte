<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vbylwrb-u.css';
import '../../css/v/vrbbmcbmw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="vbylwrb-u"/><path class="vrbbmcbmw"/><line x1="9.5" x2="14.5" y1="16.25" y2="16.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coffee-grinder" {...props}></Icon>

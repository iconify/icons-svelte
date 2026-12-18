<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/p/p6yjiy36t.css';
import '../../css/i/ijylvswcp.css';
import '../../css/y/yp5xnndwa.css';
import '../../css/m/mf45v8srg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="p6yjiy36t"/><path class="ijylvswcp"/><path class="yp5xnndwa"/><path class="mf45v8srg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:home-wifi" {...props}></Icon>

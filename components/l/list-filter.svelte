<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xf07dvr8m.css';
import '../../css/v/vslz5yb3q.css';
import '../../css/e/eob2zbc5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xf07dvr8m"/><path class="vslz5yb3q"/><path class="eob2zbc5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:list-filter" {...props}></Icon>

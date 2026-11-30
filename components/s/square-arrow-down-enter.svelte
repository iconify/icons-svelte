<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w6_tlja0w.css';
import '../../css/u/uu4q41bkv.css';
import '../../css/q/q8kbvlgcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w6_tlja0w"/><path class="uu4q41bkv"/><path class="q8kbvlgcv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-down-enter" {...props}></Icon>

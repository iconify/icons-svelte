<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k_4--s7-w.css';
import '../../css/x/xzjq7mboe.css';
import '../../css/h/h11php9eh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k_4--s7-w"/><path class="xzjq7mboe"/><path class="h11php9eh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bluetooth-2-bold" {...props}></Icon>

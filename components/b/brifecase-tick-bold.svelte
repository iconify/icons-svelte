<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h5y681grg.css';
import '../../css/k/k1-r6wpkh.css';
import '../../css/x/xhlexxb8m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h5y681grg"/><path class="k1-r6wpkh"/><path class="xhlexxb8m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:brifecase-tick-bold" {...props}></Icon>

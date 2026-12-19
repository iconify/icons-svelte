<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/u1j1robpz.css';
import '../../css/l/lfgv5wp5z.css';
import '../../css/z/zjc1hef7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u1j1robpz"/><path class="lfgv5wp5z"/><path class="zjc1hef7l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-minus-bulk" {...props}></Icon>

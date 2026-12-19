<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dkrlzubvx.css';
import '../../css/n/nvnbaebno.css';
import '../../css/i/i0-rlwbgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dkrlzubvx"/><path class="nvnbaebno"/><path class="i0-rlwbgs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-tick-2-bold" {...props}></Icon>

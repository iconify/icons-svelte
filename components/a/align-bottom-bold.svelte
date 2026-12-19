<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r5dg0z1le.css';
import '../../css/a/apu2jyivv.css';
import '../../css/i/i4m82hbrv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r5dg0z1le"/><path class="apu2jyivv"/><path class="i4m82hbrv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-bottom-bold" {...props}></Icon>

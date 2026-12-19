<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zi_rh1bfc.css';
import '../../css/m/m8uw2nc-d.css';
import '../../css/n/n63c5xb6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zi_rh1bfc"/><path class="m8uw2nc-d"/><path class="n63c5xb6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:usd-coin-usdc-bold" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qsxsffbce.css';
import '../../css/u/uc8w4lm9c.css';
import '../../css/i/id5dv5uxs.css';
import '../../css/u/uqlnxjbft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qsxsffbce"/><path class="uc8w4lm9c"/><path class="id5dv5uxs"/><path class="uqlnxjbft"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shopping-cart-bulk" {...props}></Icon>

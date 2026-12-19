<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qsxsffbce.css';
import '../../css/u/uc8w4lm9c.css';
import '../../css/z/z5i9lpbgy.css';
import '../../css/m/mo0lh8vwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qsxsffbce"/><path class="uc8w4lm9c"/><path class="z5i9lpbgy"/><path class="mo0lh8vwu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shopping-cart-bold" {...props}></Icon>

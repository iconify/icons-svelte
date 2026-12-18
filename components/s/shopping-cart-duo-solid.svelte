<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/m/m77kg4s0w.css';
import '../../css/r/rh-2zr2kf.css';
import '../../css/z/zb9zubt2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="m77kg4s0w"/><path class="rh-2zr2kf"/></g><path class="zb9zubt2z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shopping-cart-duo-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pahw_8b0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pahw_8b0j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shopping-cart-arrow-up" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zb9zubt2z.css';
import '../../css/m/m2dscqbnj.css';
import '../../css/c/ca0txygcm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zb9zubt2z"/><path class="m2dscqbnj"/><path class="ca0txygcm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shopping-cart-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kelg13_-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kelg13_-n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shopping-cart-plus" {...props}></Icon>

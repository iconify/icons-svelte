<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0v4m0teo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0v4m0teo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shopping-cart" {...props}></Icon>

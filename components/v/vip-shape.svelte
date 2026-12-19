<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fad94x1ph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fad94x1ph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:vip-shape" {...props}></Icon>

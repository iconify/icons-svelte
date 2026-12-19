<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rp-zw1bdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rp-zw1bdq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-up" {...props}></Icon>

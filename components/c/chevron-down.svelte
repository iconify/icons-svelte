<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l1y9wvb_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l1y9wvb_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-down" {...props}></Icon>

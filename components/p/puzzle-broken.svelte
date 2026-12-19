<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipxvpptzn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path pathLength="100" class="ipxvpptzn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:puzzle-broken" {...props}></Icon>

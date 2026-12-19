<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wndbt8bsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wndbt8bsp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:package-5" {...props}></Icon>

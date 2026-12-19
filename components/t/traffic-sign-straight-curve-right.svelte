<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nwf8-ab6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nwf8-ab6d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-straight-curve-right" {...props}></Icon>

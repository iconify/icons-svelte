<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w1yc4jbsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w1yc4jbsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:google-outline" {...props}></Icon>

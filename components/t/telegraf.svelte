<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkw_y58ro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="zkw_y58ro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:telegraf" {...props}></Icon>

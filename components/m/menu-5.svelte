<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m1fy79bcs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m1fy79bcs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-5" {...props}></Icon>

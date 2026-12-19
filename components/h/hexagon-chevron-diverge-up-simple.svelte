<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxk0rbf9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxk0rbf9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-chevron-diverge-up-simple" {...props}></Icon>

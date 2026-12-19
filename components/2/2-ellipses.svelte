<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fy19zpb-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fy19zpb-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-ellipses" {...props}></Icon>

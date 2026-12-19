<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/woiwz54wb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="woiwz54wb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil-straight-off" {...props}></Icon>

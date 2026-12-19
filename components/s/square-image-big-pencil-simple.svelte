<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ypvbbvb_y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ypvbbvb_y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-big-pencil-simple" {...props}></Icon>

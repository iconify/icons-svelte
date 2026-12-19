<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_rltbbix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x_rltbbix"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-off-2" {...props}></Icon>

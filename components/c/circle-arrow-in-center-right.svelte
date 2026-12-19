<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xo3t--9qf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xo3t--9qf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-center-right" {...props}></Icon>

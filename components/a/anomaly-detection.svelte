<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r8vxyfb4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r8vxyfb4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:anomaly-detection" {...props}></Icon>

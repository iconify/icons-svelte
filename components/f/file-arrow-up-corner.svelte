<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/su-1d3bvk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="su-1d3bvk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-up-corner" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xq8wyv8it.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xq8wyv8it"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-chart" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tpnt84ecp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tpnt84ecp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-dashed-circle" {...props}></Icon>

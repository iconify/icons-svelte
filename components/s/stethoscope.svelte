<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rhi2tjc1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rhi2tjc1m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stethoscope" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m52dd2byn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m52dd2byn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:leafy-green-solid" {...props}></Icon>

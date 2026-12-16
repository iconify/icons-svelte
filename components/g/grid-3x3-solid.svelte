<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fiikbsb0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fiikbsb0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:grid-3x3-solid" {...props}></Icon>

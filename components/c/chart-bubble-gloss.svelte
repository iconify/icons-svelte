<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tnelqf1cn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tnelqf1cn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-bubble-gloss" {...props}></Icon>

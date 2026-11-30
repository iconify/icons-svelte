<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g17034blh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g17034blh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bluetooth" {...props}></Icon>

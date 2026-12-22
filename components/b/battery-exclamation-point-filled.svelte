<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yotvht8xs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yotvht8xs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:battery-exclamation-point-filled" {...props}></Icon>

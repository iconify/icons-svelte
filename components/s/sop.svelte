<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wsf1aac4r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wsf1aac4r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sop" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xm5i32bca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xm5i32bca"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-text-bold" {...props}></Icon>

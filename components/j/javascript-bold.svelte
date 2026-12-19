<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zed78xcev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zed78xcev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:javascript-bold" {...props}></Icon>

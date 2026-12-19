<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn2tqfbwo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xn2tqfbwo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-smile" {...props}></Icon>

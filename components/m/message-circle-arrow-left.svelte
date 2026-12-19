<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y147et0vp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y147et0vp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-arrow-left" {...props}></Icon>

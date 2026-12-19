<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr6tj6bwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zr6tj6bwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-smile" {...props}></Icon>

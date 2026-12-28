<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y3ebahe-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y3ebahe-b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:grid-3x3-off" {...props}></Icon>

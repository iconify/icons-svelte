<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zyx5yn8mu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zyx5yn8mu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-video-pencil" {...props}></Icon>

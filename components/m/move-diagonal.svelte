<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bu6_g78kh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bu6_g78kh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:move-diagonal" {...props}></Icon>

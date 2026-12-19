<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dl2ttgben.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dl2ttgben"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-angle-more" {...props}></Icon>

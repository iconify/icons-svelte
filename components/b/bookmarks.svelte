<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-sqc7b1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-sqc7b1w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bookmarks" {...props}></Icon>

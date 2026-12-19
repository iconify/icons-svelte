<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l2zge5jhy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l2zge5jhy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:centerline-dashed-vert" {...props}></Icon>

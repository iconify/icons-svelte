<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fyp23ijqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fyp23ijqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-arrow-down" {...props}></Icon>

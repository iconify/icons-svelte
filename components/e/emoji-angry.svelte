<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j38m0-5ct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j38m0-5ct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-angry" {...props}></Icon>

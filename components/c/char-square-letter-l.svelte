<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yvaayoktz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yvaayoktz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-l" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j5h9w4b2e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j5h9w4b2e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:forbid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wne8336rl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wne8336rl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:carets-from-axis-dashed-vertical" {...props}></Icon>

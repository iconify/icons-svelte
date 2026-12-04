<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oxcbcnl3o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oxcbcnl3o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:mouse-pointer-2-off" {...props}></Icon>

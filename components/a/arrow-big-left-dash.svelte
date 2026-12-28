<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rn2g_yb0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rn2g_yb0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:arrow-big-left-dash" {...props}></Icon>

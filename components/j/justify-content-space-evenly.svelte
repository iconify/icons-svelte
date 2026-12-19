<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/db0wm_p_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="db0wm_p_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:justify-content-space-evenly" {...props}></Icon>

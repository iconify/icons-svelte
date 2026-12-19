<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xk_3w-b-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xk_3w-b-q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hourglass-low" {...props}></Icon>

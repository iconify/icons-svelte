<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qy9rsebbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qy9rsebbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bluetooth" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/co4q2txgx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="co4q2txgx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-vert-space-around" {...props}></Icon>

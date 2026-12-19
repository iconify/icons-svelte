<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_-24-blf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x_-24-blf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:send-right" {...props}></Icon>

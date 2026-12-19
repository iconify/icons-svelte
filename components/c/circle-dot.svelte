<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vvfqj9kyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vvfqj9kyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dot" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dq37elbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dq37elbht"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-down-0-9" {...props}></Icon>

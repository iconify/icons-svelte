<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yixa2ybqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yixa2ybqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:map-north-filled" {...props}></Icon>

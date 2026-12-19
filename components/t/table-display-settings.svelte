<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sh0w8cxnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sh0w8cxnh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-display-settings" {...props}></Icon>

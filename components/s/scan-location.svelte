<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xv9kduhzk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xv9kduhzk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-location" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sbck08blh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sbck08blh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-none-l" {...props}></Icon>

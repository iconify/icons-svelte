<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t139kfb7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t139kfb7z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-sim-1-filled" {...props}></Icon>

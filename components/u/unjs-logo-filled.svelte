<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sgjs8kbdt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sgjs8kbdt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:unjs-logo-filled" {...props}></Icon>

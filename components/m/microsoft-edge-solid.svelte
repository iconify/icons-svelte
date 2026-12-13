<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l0o0pn9oy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l0o0pn9oy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:microsoft-edge-solid" {...props}></Icon>

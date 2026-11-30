<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iw1a66hbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iw1a66hbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:solid-logo-filled" {...props}></Icon>

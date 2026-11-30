<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ecitqboxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ecitqboxa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:webrtc-logo-filled" {...props}></Icon>

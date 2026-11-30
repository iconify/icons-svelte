<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/twldcl8gl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="twldcl8gl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-pub-sub-logo-filled" {...props}></Icon>

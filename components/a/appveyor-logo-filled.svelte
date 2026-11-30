<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmy3racmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmy3racmo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appveyor-logo-filled" {...props}></Icon>

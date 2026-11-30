<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xdos4ubvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xdos4ubvp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:coderabbit-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rlygufbsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rlygufbsp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:alwaysdata-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mr9wm_bwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mr9wm_bwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hostinger-logo-filled" {...props}></Icon>

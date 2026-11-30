<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dy2pmvb6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dy2pmvb6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devto-logo-filled" {...props}></Icon>

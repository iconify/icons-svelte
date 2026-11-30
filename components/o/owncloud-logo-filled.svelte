<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lo8x5g_nw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lo8x5g_nw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:owncloud-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/clrcpnbzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="clrcpnbzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devuan-logo" {...props}></Icon>

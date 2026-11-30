<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x05_cim6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x05_cim6h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:inertia-logo-filled" {...props}></Icon>

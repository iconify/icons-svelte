<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/an8crhbox.css';
import '../../css/u/u0_w11f4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="an8crhbox"/><path class="u0_w11f4a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medicine-pill-capsule-contrast" {...props}></Icon>

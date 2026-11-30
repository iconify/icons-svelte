<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mnp0__sph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mnp0__sph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:linux-foundation-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/itc_svbdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="itc_svbdr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:artix-linux-logo" {...props}></Icon>

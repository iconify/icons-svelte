<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hye2tbc0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hye2tbc0j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fig-logo-filled" {...props}></Icon>

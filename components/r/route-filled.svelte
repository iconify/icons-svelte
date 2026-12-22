<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-9mw3zvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-9mw3zvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:route-filled" {...props}></Icon>

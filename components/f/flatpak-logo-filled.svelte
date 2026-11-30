<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/stp72s52i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="stp72s52i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flatpak-logo-filled" {...props}></Icon>

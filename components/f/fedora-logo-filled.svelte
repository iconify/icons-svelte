<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vooe4-s0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vooe4-s0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fedora-logo-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e-o5k_dxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e-o5k_dxe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:sparkle-off-solid" {...props}></Icon>

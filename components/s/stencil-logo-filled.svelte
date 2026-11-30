<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e_3s0sb3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e_3s0sb3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stencil-logo-filled" {...props}></Icon>

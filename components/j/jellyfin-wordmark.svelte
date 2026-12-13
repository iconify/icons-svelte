<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ufvs70pyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ufvs70pyi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:jellyfin-wordmark" {...props}></Icon>

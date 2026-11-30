<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-k79xsem.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-k79xsem"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:talos-logo" {...props}></Icon>

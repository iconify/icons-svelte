<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y0n4c8bvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y0n4c8bvu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:open-containers-initiative-logo-filled" {...props}></Icon>

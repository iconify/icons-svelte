<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e-dh55b4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e-dh55b4a primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:netflix-duotone" {...props}></Icon>

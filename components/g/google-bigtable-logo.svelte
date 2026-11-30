<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7pds5blt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m7pds5blt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-bigtable-logo" {...props}></Icon>

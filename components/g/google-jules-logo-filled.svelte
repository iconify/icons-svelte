<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iw5dbtj5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iw5dbtj5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-jules-logo-filled" {...props}></Icon>

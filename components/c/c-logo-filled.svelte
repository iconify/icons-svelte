<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vw3cm_mnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vw3cm_mnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:c-logo-filled" {...props}></Icon>

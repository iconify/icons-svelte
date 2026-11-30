<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/grdrbwsds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="grdrbwsds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stripe-logo-filled" {...props}></Icon>

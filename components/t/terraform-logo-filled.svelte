<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hv_elnbrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hv_elnbrx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:terraform-logo-filled" {...props}></Icon>

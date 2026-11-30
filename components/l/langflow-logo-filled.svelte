<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xr_kgv64v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xr_kgv64v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:langflow-logo-filled" {...props}></Icon>

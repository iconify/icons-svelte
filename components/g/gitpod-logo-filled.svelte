<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggahsln4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ggahsln4o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gitpod-logo-filled" {...props}></Icon>

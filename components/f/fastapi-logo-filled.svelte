<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhn3iac5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hhn3iac5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fastapi-logo-filled" {...props}></Icon>

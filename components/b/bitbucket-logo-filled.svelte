<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ttvupjb7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ttvupjb7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bitbucket-logo-filled" {...props}></Icon>

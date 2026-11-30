<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mofb0jb0r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mofb0jb0r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:twofas-logo-filled" {...props}></Icon>

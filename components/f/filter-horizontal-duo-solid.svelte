<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bzmi6_8sa.css';
import '../../css/s/szphw4sxc.css';
import '../../css/w/w0o7f6b0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bzmi6_8sa"/><path class="szphw4sxc"/><path class="w0o7f6b0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-horizontal-duo-solid" {...props}></Icon>

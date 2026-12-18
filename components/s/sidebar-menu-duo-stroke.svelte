<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilo800gct.css';
import '../../css/u/uh-p4sb4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilo800gct"/><path class="uh-p4sb4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sidebar-menu-duo-stroke" {...props}></Icon>

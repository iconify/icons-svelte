<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zwzzyab3c.css';
import '../../css/b/bc9y20byl.css';
import '../../css/p/p4w9xabzc.css';
import '../../css/k/ki0n9xumn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-deco zwzzyab3c"/><path class="bc9y20byl wm-k"/><path class="p4w9xabzc wm-k"/><path class="ki0n9xumn wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:signal-high" {...props}></Icon>

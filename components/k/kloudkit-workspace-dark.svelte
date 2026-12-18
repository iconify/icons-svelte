<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ep_iw_4kk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ep_iw_4kk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-workspace-dark" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kq855ixkf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kq855ixkf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nginx-logo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pxq6yyjcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pxq6yyjcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:autocannon-logo-filled" {...props}></Icon>

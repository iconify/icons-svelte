<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ugpafs-zt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ugpafs-zt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:signal-zero-solid" {...props}></Icon>

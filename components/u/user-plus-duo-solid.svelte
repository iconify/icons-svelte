<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwkpc8b0u.css';
import '../../css/s/s9dapvbap.css';
import '../../css/r/r1i0xrbtx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lwkpc8b0u"/><path class="s9dapvbap"/><path class="r1i0xrbtx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-plus-duo-solid" {...props}></Icon>

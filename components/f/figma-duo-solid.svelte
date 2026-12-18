<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p-tjw2yxe.css';
import '../../css/x/xpetx2bhi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p-tjw2yxe"/><path class="xpetx2bhi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:figma-duo-solid" {...props}></Icon>

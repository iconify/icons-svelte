<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dds1yxboi.css';
import '../../css/u/uiuvwbb-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dds1yxboi"/><path class="uiuvwbb-n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-duo-solid" {...props}></Icon>

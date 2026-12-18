<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkfgyab7i.css';
import '../../css/p/p742_mbmf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkfgyab7i"/><path class="p742_mbmf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-square-duo-stroke" {...props}></Icon>

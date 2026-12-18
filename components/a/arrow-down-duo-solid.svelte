<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lzy6ztb_v.css';
import '../../css/x/xy2-lfb7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lzy6ztb_v"/><path class="xy2-lfb7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-down-duo-solid" {...props}></Icon>

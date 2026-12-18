<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gwb30ibds.css';
import '../../css/l/lfyeutbtp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gwb30ibds"/><path class="lfyeutbtp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notification-bell-off-duo-stroke" {...props}></Icon>

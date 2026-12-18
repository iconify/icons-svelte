<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oz58uoblv.css';
import '../../css/b/bndqk3xiy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oz58uoblv"/><path class="bndqk3xiy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notification-bell-on-contrast" {...props}></Icon>

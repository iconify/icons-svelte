<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hn8eh6beh.css';
import '../../css/v/vk37neypm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hn8eh6beh"/><path class="vk37neypm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit-duo-solid" {...props}></Icon>

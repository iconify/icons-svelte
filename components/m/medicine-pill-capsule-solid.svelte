<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a41jhdbdk.css';
import '../../css/o/onv1dk3vk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="a41jhdbdk"/><path class="onv1dk3vk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medicine-pill-capsule-solid" {...props}></Icon>

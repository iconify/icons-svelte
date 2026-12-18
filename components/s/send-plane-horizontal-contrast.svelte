<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kdgcaj--q.css';
import '../../css/y/ybzgufb4c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kdgcaj--q"/><path class="ybzgufb4c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:send-plane-horizontal-contrast" {...props}></Icon>

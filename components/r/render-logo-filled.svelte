<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p32l5i89n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p32l5i89n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:render-logo-filled" {...props}></Icon>

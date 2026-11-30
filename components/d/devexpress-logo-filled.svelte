<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqy8sxb1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqy8sxb1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devexpress-logo-filled" {...props}></Icon>

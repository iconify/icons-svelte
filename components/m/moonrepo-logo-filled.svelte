<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cq1ipwbwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cq1ipwbwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:moonrepo-logo-filled" {...props}></Icon>

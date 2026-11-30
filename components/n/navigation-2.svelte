<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qrvo-w62e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qrvo-w62e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:navigation-2" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t3bwg_7fa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t3bwg_7fa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:k6-logo-filled" {...props}></Icon>

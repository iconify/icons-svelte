<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/elnxv6qkp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="elnxv6qkp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elasticsearch-logo-filled" {...props}></Icon>

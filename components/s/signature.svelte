<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/luu_edc8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="luu_edc8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:signature" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwa2wlbxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lwa2wlbxy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-up" {...props}></Icon>

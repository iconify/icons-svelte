<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mh_6rkbkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mh_6rkbkj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:replit-logo" {...props}></Icon>

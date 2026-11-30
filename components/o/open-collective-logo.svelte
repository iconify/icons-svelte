<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/upr39vbyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="upr39vbyt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:open-collective-logo" {...props}></Icon>

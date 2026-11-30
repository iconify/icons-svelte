<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hrk73lbvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hrk73lbvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hostinger-logo" {...props}></Icon>

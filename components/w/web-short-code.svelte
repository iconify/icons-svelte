<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/esb_gob2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="esb_gob2u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:web-short-code" {...props}></Icon>

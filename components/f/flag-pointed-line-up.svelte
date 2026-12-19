<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/by8_7-bxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="by8_7-bxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag-pointed-line-up" {...props}></Icon>

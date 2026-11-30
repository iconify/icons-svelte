<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/loka4fbws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="loka4fbws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:line-start-diamond-solid" {...props}></Icon>

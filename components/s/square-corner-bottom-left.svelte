<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l1t82hbwd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l1t82hbwd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-corner-bottom-left" {...props}></Icon>

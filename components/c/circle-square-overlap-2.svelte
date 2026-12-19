<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ot09ccfxx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ot09ccfxx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-square-overlap-2" {...props}></Icon>

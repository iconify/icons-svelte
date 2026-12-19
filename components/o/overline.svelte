<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pws3qpb-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pws3qpb-e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:overline" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ik9nmshcq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ik9nmshcq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:world-latitude-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pwi_-kb6q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pwi_-kb6q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-number-2-filled" {...props}></Icon>

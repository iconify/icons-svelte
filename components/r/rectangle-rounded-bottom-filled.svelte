<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q2jy1dszy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q2jy1dszy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rectangle-rounded-bottom-filled" {...props}></Icon>

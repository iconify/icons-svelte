<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qz_am9zak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qz_am9zak"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:horseshoe-filled" {...props}></Icon>

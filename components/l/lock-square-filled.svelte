<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kl0--fb2m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kl0--fb2m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:lock-square-filled" {...props}></Icon>

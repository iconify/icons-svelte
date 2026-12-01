<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3jxp6bfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3jxp6bfq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:user-pentagon-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g2w_85_9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g2w_85_9p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:outbound-filled" {...props}></Icon>

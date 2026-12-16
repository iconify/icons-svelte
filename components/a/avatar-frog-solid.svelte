<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1-wxrb2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1-wxrb2z wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:avatar-frog-solid" {...props}></Icon>

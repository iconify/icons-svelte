<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ibbw7ob-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ibbw7ob-n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-up-2-outline" {...props}></Icon>

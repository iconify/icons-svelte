<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkjbwd1qm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkjbwd1qm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-square-right-bold" {...props}></Icon>

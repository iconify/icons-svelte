<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_0s1_b_j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_0s1_b_j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-plus-corner" {...props}></Icon>

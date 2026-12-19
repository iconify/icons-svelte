<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oeytk7bbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oeytk7bbq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:edit-bold" {...props}></Icon>

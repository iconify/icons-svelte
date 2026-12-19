<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zwavbubyl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zwavbubyl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sort-bold" {...props}></Icon>

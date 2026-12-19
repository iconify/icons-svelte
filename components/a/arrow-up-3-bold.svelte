<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/el8pcqusv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="el8pcqusv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-up-3-bold" {...props}></Icon>

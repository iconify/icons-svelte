<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q7cccqb3o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q7cccqb3o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maximize-3-bold" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r3-gambso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r3-gambso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chevrons-to-axis-horizontal" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2oe8sb1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x2oe8sb1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chevrons-from-axis-dashed-vertical" {...props}></Icon>

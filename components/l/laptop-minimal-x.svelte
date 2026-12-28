<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o0q0_96ev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o0q0_96ev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:laptop-minimal-x" {...props}></Icon>

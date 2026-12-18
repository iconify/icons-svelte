<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxkxl0bpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cxkxl0bpb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bookmark" {...props}></Icon>

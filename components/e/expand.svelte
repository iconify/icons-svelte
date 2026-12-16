<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rcg7t7bpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rcg7t7bpb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:expand" {...props}></Icon>

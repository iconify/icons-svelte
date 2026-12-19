<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fveqk8jlu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fveqk8jlu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server" {...props}></Icon>

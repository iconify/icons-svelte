<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f485zcccc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f485zcccc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:trapezoid" {...props}></Icon>

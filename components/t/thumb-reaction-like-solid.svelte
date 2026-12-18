<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xe6tflb3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xe6tflb3h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-like-solid" {...props}></Icon>

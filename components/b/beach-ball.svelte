<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fvd9v8asp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fvd9v8asp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:beach-ball" {...props}></Icon>

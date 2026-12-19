<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y3j5rn1jl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y3j5rn1jl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-group" {...props}></Icon>

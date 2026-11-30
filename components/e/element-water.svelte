<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_jl9bbzm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n_jl9bbzm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:element-water" {...props}></Icon>

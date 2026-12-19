<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jl59e1bdw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jl59e1bdw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-plus-s" {...props}></Icon>

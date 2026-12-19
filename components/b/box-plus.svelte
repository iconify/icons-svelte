<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l1jl7ifas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l1jl7ifas"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-plus" {...props}></Icon>

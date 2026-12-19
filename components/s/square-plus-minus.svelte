<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6qrhxbkl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6qrhxbkl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-plus-minus" {...props}></Icon>

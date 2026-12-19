<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h-hc94bcz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h-hc94bcz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-plus-minus-2" {...props}></Icon>

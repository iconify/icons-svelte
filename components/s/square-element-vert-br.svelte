<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w2efydb6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w2efydb6d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-vert-br" {...props}></Icon>

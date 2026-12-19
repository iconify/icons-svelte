<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3v7wu5rb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3v7wu5rb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-block-align-horiz-center" {...props}></Icon>

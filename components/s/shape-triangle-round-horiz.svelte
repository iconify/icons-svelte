<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjo-o5brq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjo-o5brq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-triangle-round-horiz" {...props}></Icon>

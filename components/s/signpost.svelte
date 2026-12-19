<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jnd1wbdqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jnd1wbdqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:signpost" {...props}></Icon>

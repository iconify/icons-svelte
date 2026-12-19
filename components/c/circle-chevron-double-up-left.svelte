<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jh7267qvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jh7267qvq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-double-up-left" {...props}></Icon>

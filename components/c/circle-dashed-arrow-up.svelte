<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jvssska7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jvssska7q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-arrow-up" {...props}></Icon>

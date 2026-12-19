<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a7u1q3b6g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a7u1q3b6g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-star-4-round" {...props}></Icon>

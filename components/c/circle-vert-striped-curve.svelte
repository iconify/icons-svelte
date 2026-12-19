<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e78s7ebkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e78s7ebkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-vert-striped-curve" {...props}></Icon>

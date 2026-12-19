<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qpc1wt8po.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qpc1wt8po"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-star" {...props}></Icon>

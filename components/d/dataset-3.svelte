<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rh_729bgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rh_729bgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dataset-3" {...props}></Icon>

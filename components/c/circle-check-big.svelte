<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j940ol91w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j940ol91w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-check-big" {...props}></Icon>

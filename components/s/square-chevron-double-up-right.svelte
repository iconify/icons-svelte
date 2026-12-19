<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/syw-ptbyf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="syw-ptbyf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-double-up-right" {...props}></Icon>

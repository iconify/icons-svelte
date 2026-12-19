<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v5ii58bgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v5ii58bgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-line-down" {...props}></Icon>

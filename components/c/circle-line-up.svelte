<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/weqx4mbea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="weqx4mbea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-line-up" {...props}></Icon>

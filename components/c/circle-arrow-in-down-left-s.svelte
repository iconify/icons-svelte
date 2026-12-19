<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yu4cjh6hf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yu4cjh6hf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-down-left-s" {...props}></Icon>
